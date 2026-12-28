# JobRadar

Production-grade, end-to-end job aggregator, ResumeFit matcher, and real-time job-alert platform. JobRadar ingests and normalizes postings from direct ATS feeds (Greenhouse, Lever, Ashby), remote job boards (Remotive), curated GitHub job repositories, and inbound email alerts—backed by a strict zero-hallucination evidence contract, direct ATS apply-link promotion, and multi-tier deduplication.

- **Live Web App (Vercel):** https://job-radar-sepia-three.vercel.app/
- **Repository:** https://github.com/Atharva-Dongre-AD/JobRadar
- **Email Alert Connect:** https://job-radar-sepia-three.vercel.app/alerts/connect
- **ResumeFit AI:** https://job-radar-sepia-three.vercel.app/resumes
- **Admin Console:** https://job-radar-sepia-three.vercel.app/admin
- **Frontend Health Probe:** https://job-radar-sepia-three.vercel.app/api/healthz
- **Reference API Server (Render):** https://jobradar-api-wuoa.onrender.com/healthz (`/readyz`, `/api/v1/jobs`)

> **Repository Packaging Note:** This repository currently stores the monorepo source inside [`JobRadar-main.zip`](./JobRadar-main.zip). Before connecting this repo to Vercel, Render, or GitHub Actions for automated builds, extract `JobRadar-main.zip` into the repository root so `apps/`, `packages/`, `workers/`, `render.yaml`, and `.github/` are at the top level.

---

## Hosting Architecture

```text
  Browser / Users
         │
         ▼
  Vercel (apps/web — Next.js 15)
  https://job-radar-sepia-three.vercel.app/
         │  NEXT_PUBLIC_API_URL
         ▼
  Render (apps/api — Fastify 5)
  /healthz · /readyz · /api/v1/*
         │
         ├──► Managed PostgreSQL 17 (e.g. Neon)  [DATABASE_URL]
         ├──► Redis 7 (optional)                 [REDIS_URL -> in-memory fallback in prod]
         └──► GitHub Actions (30m cron)          [.github/workflows/refresh-jobs.yml]
```

### Monorepo Layout

| Path | Package / Role | Hosting Target |
| :--- | :--- | :--- |
| `apps/web` | Next.js 15 App Router UI (`@jobradar/web`) | **Vercel** |
| `apps/api` | Fastify 5 REST API & background scheduler (`@jobradar/api`) | **Render** (`render.yaml`) |
| `packages/db` | PostgreSQL 17 pool, SQL migrations (`0001`–`0005`), dedupe, seeders (`@jobradar/db`) | Shared by API & Workers |
| `packages/shared` | Canonical Zod schemas, types, hashers, career/language utils (`@jobradar/shared`) | Built before `web` & `api` |
| `workers/ingestion` | ATS adapters, GitHub repo orchestrator, normalizer (`@jobradar/workers-ingestion`) | GitHub Actions / API boot |
| `fixtures/` | Verified ATS & SimplifyJobs seed payloads used on initial DB bootstrap | Bundled with repo |
| `render.yaml` | Render Web Service blueprint for `apps/api` | Render IaC |
| `.github/workflows/` | `ci.yml` (lint, typecheck, unit/integration tests) & `refresh-jobs.yml` (30m live sync) | GitHub Actions |

---

## Production Hosting Guide

### Prerequisites

- **Node.js** `>= 20.0.0` (CI runs Node 22; `refresh-jobs.yml` uses Node 20)
- **pnpm** `>= 10.0.0` (`packageManager: pnpm@10.4.1`)
- A managed **PostgreSQL 17** database (e.g., [Neon](https://neon.tech/), Supabase, or Render Postgres)
- *(Optional)* A managed **Redis 7** instance (e.g., Upstash). When `REDIS_URL` is omitted in `NODE_ENV=production`, `apps/api` automatically falls back to an in-memory rate-limit store and reports `in-memory-fallback` on `/readyz`.

---

### Step 1: Extract the Monorepo (If Deploying from `JobRadar-main.zip`)

If your branch currently contains `JobRadar-main.zip` instead of the top-level workspace folders, extract it into the repository root and commit the files:

```bash
git clone https://github.com/Atharva-Dongre-AD/JobRadar.git
cd JobRadar
unzip JobRadar-main.zip
# Move contents from JobRadar-main/ to repo root if extracted into a subfolder, then remove the zip
```

Verify that `package.json`, `pnpm-workspace.yaml`, `render.yaml`, `apps/`, `packages/`, and `workers/` sit at the repository root.

---

### Step 2: Provision PostgreSQL 17

1. Create a PostgreSQL 17 database (for example on Neon) and copy the connection string:
   ```text
   postgresql://<user>:<password>@<host>/<db>?sslmode=require
   ```
   > `packages/db` automatically enables TLS (`ssl: { rejectUnauthorized: false }`) for non-local database hosts unless `sslmode=disable` is present.
2. **Automatic First-Boot Setup:** On startup, `apps/api` runs `bootstrapDatabaseIfNeeded()`, which automatically:
   - Applies migrations `0001`–`0005` if required tables/columns are missing.
   - Seeds the verified companies, canonical skills taxonomy, and GitHub sources.
   - Loads initial fixture jobs when `jobs` is empty.
   - *(Set `AUTO_BOOTSTRAP_DB=false` to disable automatic bootstrap in managed environments.)*
3. **Manual Migration & Seed (Optional):**
   ```bash
   DATABASE_URL="postgresql://..." pnpm --filter @jobradar/db migrate
   DATABASE_URL="postgresql://..." pnpm --filter @jobradar/db seed
   DATABASE_URL="postgresql://..." pnpm --filter @jobradar/db seed:jobs
   ```

---

### Step 3: Deploy the Backend API on Render (`apps/api`)

This repository includes a [`render.yaml`](./render.yaml) blueprint configured for `apps/api`.

1. In Render, create a **New Web Service** (or **Blueprint**) pointing to `https://github.com/Atharva-Dongre-AD/JobRadar`.
2. Verify the service configuration matches `render.yaml`:
   - **Runtime:** `Node`
   - **Build Command:**
     ```bash
     pnpm install --prod=false --frozen-lockfile && pnpm --filter @jobradar/shared build && pnpm --filter @jobradar/db build && pnpm --filter @jobradar/workers-ingestion build && pnpm --filter @jobradar/api build
     ```
   - **Start Command:**
     ```bash
     pnpm --filter @jobradar/api start
     ```
   - **Health Check Path:** `/healthz`
3. Configure the **Render Environment Variables**:

| Variable | Required | Value / Notes |
| :--- | :--- | :--- |
| `NODE_ENV` | Yes | `production` |
| `PORT` | Yes | `3001` |
| `DATABASE_URL` | Yes | Managed PostgreSQL 17 connection string |
| `APP_URL` | Yes | `https://job-radar-sepia-three.vercel.app` (used for CORS & links) |
| `JWT_SECRET` | Yes | 32+ char random secret (auto-generated by `render.yaml`) |
| `SESSION_SECRET` | Yes | 32+ char random secret (auto-generated by `render.yaml`) |
| `TOKEN_ENCRYPTION_KEY` | Yes | 32-byte hex key (`openssl rand -hex 32`) |
| `REDIS_URL` | No | Redis connection URL; omit to use built-in in-memory fallback |
| `ADMIN_API_KEY` | Recommended | Secret header (`x-admin-key`) for `/api/v1/admin/*` routes |
| `GITHUB_TOKEN` | Recommended | Read-only PAT for higher GitHub API rate limits during sync |
| `ENABLE_BACKGROUND_SYNC` | No | Defaults to enabled; set `false` if relying solely on GitHub Actions |
| `SYNC_INTERVAL_MINUTES` | No | Background sync cadence in minutes (default `30`, minimum `5`) |
| `AUTO_BOOTSTRAP_DB` | No | Set `false` to skip startup migration/seed checks |
| `LLM_PROVIDER` / `LLM_API_KEY` / `LLM_MODEL` | No | Optional LLM extraction (`openai` / `anthropic` / `google`); budget-capped via `LLM_DAILY_BUDGET_USD` |

> **CORS Note:** `apps/api` allows `APP_URL`, `*.vercel.app`, `*.onrender.com`, `*.railway.app`, and `http://localhost:*` with credentials enabled.

---

### Step 4: Deploy the Frontend on Vercel (`apps/web`)

The live site at **https://job-radar-sepia-three.vercel.app/** serves the Next.js 15 frontend from `apps/web`.

1. In Vercel, import `https://github.com/Atharva-Dongre-AD/JobRadar`.
2. Configure **Project Settings → Build & Development**:
   - **Framework Preset:** `Next.js`
   - **Root Directory:** `apps/web`
   - **Include source files outside of the Root Directory in the Build Step:** **Enabled** (required because `apps/web` depends on workspace package `@jobradar/shared`)
   - **Install Command:**
     ```bash
     cd ../.. && pnpm install --frozen-lockfile
     ```
   - **Build Command:**
     ```bash
     cd ../.. && pnpm --filter @jobradar/shared build && pnpm --filter @jobradar/web build
     ```
     *(Alternatively, from the repo root without changing Root Directory, run `pnpm turbo run build --filter=@jobradar/web`.)*
3. Configure **Vercel Environment Variables**:

| Variable | Environment | Value |
| :--- | :--- | :--- |
| `NEXT_PUBLIC_API_URL` | Production / Preview | Your Render API URL (e.g., `https://jobradar-api-wuoa.onrender.com`, no trailing slash) |

4. Deploy and verify:
   - `https://job-radar-sepia-three.vercel.app/` loads the job feed.
   - `https://job-radar-sepia-three.vercel.app/api/healthz` returns `{"status":"ok","service":"web",...}`.

---

### Step 5: Enable Scheduled Live Job Ingestion (GitHub Actions)

`.github/workflows/refresh-jobs.yml` runs every **30 minutes** (`*/30 * * * *`) and supports manual runs via `workflow_dispatch`.

1. In GitHub, open **Settings → Secrets and variables → Actions**.
2. Add a repository secret named **`DATABASE_URL`** pointing to your production PostgreSQL 17 database.
3. On schedule (or manual trigger), the workflow runs:
   ```bash
   pnpm --filter @jobradar/db migrate
   pnpm --filter @jobradar/db seed
   pnpm --filter @jobradar/workers-ingestion ingest:live
   ```
   This fetches fresh jobs from Greenhouse, Lever, Ashby, Remotive, and integrated GitHub job repositories, normalizes/deduplicates them, and updates the live database.

---

## Local Development & Verification

### 1. Start Local Infrastructure

```bash
pnpm install
cp .env.example .env
docker compose up -d
```

Starts PostgreSQL 17 (`5432`), Redis 7 (`6379`), and Mailpit SMTP/Webmail (`1025` / `8025`). Add `--profile storage` to also start MinIO (`9000` / `9001`).

### 2. Migrate, Seed, and Run

```bash
pnpm --filter @jobradar/db migrate
pnpm --filter @jobradar/db seed
pnpm --filter @jobradar/db seed:jobs
pnpm dev
```

- **Web UI:** http://localhost:3000
- **API Server:** http://localhost:3001
- **Mailpit Inbox:** http://localhost:8025

### 3. Build, Typecheck & Test

```bash
pnpm build
pnpm typecheck
pnpm lint
pnpm test
```

---

## Production Verification & Troubleshooting

| Check | Endpoint / Command | Expected Result |
| :--- | :--- | :--- |
| Frontend liveness | `GET https://job-radar-sepia-three.vercel.app/api/healthz` | `200 OK` with `"status": "ok"` |
| API liveness | `GET <API_URL>/healthz` | `200 OK` with `"status": "ok"` |
| API readiness | `GET <API_URL>/readyz` | `200 OK` (`postgres: ok`, `redis: ok` or `in-memory-fallback`) |
| Jobs feed | `GET <API_URL>/api/v1/jobs` | `200 OK` JSON job list |

- **Render cold starts on Free plan:** Render free web services spin down after inactivity; the first API request after idle may take ~30–50 seconds.
- **CORS errors in browser:** Confirm `APP_URL` on Render matches `https://job-radar-sepia-three.vercel.app` (without a trailing slash) and `NEXT_PUBLIC_API_URL` on Vercel matches the Render HTTPS origin.
- **Empty job list on first deploy:** Check Render logs for `[bootstrap]` messages or run `pnpm --filter @jobradar/workers-ingestion ingest:live` manually against `DATABASE_URL`.
- **Workspace build errors on Vercel:** Ensure `@jobradar/shared` is built before `@jobradar/web` because `@jobradar/shared` exports compiled files from `./dist/*.js`.

---

## Security Headers & Privacy

- `apps/web` enforces `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy` in `apps/web/next.config.mjs`.
- `apps/api` registers `@fastify/helmet`, sliding-window rate limiting (`60/min` anonymous, `300/min` authenticated, `5/min` auth endpoints), and AES encryption at rest (`TOKEN_ENCRYPTION_KEY`) for stored credentials and ResumeFit uploads.
- Never commit `.env` files or expose `DATABASE_URL`, `JWT_SECRET`, `SESSION_SECRET`, `TOKEN_ENCRYPTION_KEY`, or `ADMIN_API_KEY`.
