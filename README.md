# JobRadar

**One clean place for verified tech jobs, direct company apply links, and honest resume matching.**

JobRadar automatically gathers job openings from company hiring systems, curated GitHub job lists, remote job boards, and even your own job-alert emails—then cleans them up, removes duplicates, and sends you straight to the official application page.

- **Live Web App:** https://job-radar-sepia-three.vercel.app/
- **ResumeFit AI:** https://job-radar-sepia-three.vercel.app/resumes
- **Email Alert Connect:** https://job-radar-sepia-three.vercel.app/alerts/connect
- **Admin Console:** https://job-radar-sepia-three.vercel.app/admin
- **API Status:** https://jobradar-api-wuoa.onrender.com/healthz

---

## What Is JobRadar?

Searching for a job usually means checking dozens of websites, scrolling through massive GitHub lists, and opening endless email alerts—only to find the same job posted five times or hidden behind broken redirect links.

**JobRadar solves this by doing the heavy lifting for you:**

1. **Collects jobs from trusted sources** — Pulls openings directly from company hiring platforms (Greenhouse, Lever, Ashby), remote boards (Remotive), popular community GitHub job lists, and connected email alerts.
2. **Cleans and organizes every listing** — Standardizes job titles, locations, skills, and salary info into one consistent, easy-to-read feed.
3. **Matches your resume** — With **ResumeFit AI**, you can upload your resume to see how well you fit a role and which skills match or are missing.
4. **Keeps you notified** — Set up alerts and get matched with new openings as soon as they appear.

---

## How Is It Different From Other Job Boards?

Most job boards copy-paste listings from everywhere, clutter pages with ads, and send you through tracking links or outdated reposts. JobRadar is built differently:

- **Direct Company Links (No Middleman):** Instead of bouncing you through third-party aggregators or tracking redirects, JobRadar automatically upgrades links to point straight to the company's official application page.
- **Zero-Hallucination Facts (No Guessing):** Many AI tools guess missing details like salary or experience level. JobRadar follows a strict **evidence rule**—it only displays salary, seniority, and skills if they are explicitly written in the original job post. If it's not in the post, it stays blank.
- **No Duplicate Spam:** If the same role appears on a company's career page, a GitHub repo, and an email alert, JobRadar detects the overlap and merges it into a single clean listing.
- **Messy Email Alert Cleanup:** Connect or forward job-alert emails from LinkedIn, Indeed, or Naukri. JobRadar strips out tracking links, checks for spoofed emails, and turns them into clean job entries.
- **Always Fresh (30-Minute Sync):** Automated background workers check for new postings every 30 minutes so you see openings early instead of applying to closed roles.
- **Honest Resume Matching:** ResumeFit AI evaluates your actual resume against real job requirements without fabricating skills or experience.

---

## Architecture

JobRadar is organized as a modern full-stack TypeScript system where each part has a clear responsibility:

```text
  Users (Browser)
         │
         ▼
  Web App (Vercel — Next.js 15)
  Browse jobs, check ResumeFit AI, manage alerts
         │
         ▼
  API Server (Render — Fastify 5)
  Serves jobs, runs resume matching, enforces security & rate limits
         │
         ├──► Database (PostgreSQL 17)
         │    Stores verified jobs, companies, skills & user alerts
         │
         └──► Background Workers (GitHub Actions — every 30 mins)
              Fetches new jobs from ATS feeds, Remotive & GitHub lists,
              cleans data, and removes duplicates
```

### How the Pieces Work Together

| Component | Location | What It Does |
| :--- | :--- | :--- |
| **Web App** | `apps/web` | The visual interface built with Next.js 15 where users search jobs, upload resumes for ResumeFit AI, and configure alerts. |
| **API Server** | `apps/api` | The Fastify 5 backend that handles job queries, resume analysis, alert matching, and user privacy/security. |
| **Ingestion Workers** | `workers/ingestion` | Automated fetchers that pull fresh jobs every 30 minutes from Greenhouse, Lever, Ashby, Remotive, and GitHub job repos, then normalize and deduplicate them. |
| **Database Layer** | `packages/db` | Manages the PostgreSQL 17 database, migrations, deduplication logic, and curated company/skill lists. |
| **Shared Core** | `packages/shared` | Holds common data schemas, validation rules, and helper utilities shared across the web app, API, and workers. |

---

## Security & Privacy

- **Encrypted Sensitive Data:** Stored credentials and uploaded ResumeFit documents are encrypted at rest.
- **Rate Limiting & Abuse Protection:** Built-in request limits protect the API from spam and automated scraping.
- **Strict Browser Security:** The web app enforces standard security headers (`X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy`).
