# Sejm Info

A web platform for following bills through the Polish parliament (Sejm): where each bill is in the legislative process, what it is about and how the votes went, built on the official Sejm open-data API.

Early prototype, December 2025. The idea grew into [Pryzmat](https://pryzmat.net).

## What it does

- **Bill tracker.** Lists legislative processes from the current term with filters, statistics and a card per bill; each bill has a detail page and a timeline of its stages (canvas and Gantt views).
- **Votes.** A page per vote with the result and a parliament hemicycle view by club.
- **Readable summaries.** Bill documents (Sejm prints, PDF) are downloaded and turned into short plain-language summaries.
- **Tagging.** Each bill gets topic categories (finance, health, education, and so on) and an urgency level.
- **Watchlist.** Signed-in users can follow bills (Supabase Auth).
- **Analyses.** A separate service computes stage durations, voting patterns, references to other acts, and simple statistics on which kinds of bills pass.

## How it works

```mermaid
flowchart LR
    SEJM["api.sejm.gov.pl"] --> SYNC["sync service (Node, TypeScript)<br/>every 6 h"]
    SYNC --> DB[("Supabase / Postgres")]
    SYNC --> ENR["enrichment<br/>PDF text, categories, urgency,<br/>timeline, AI summary"]
    ENR --> DB
    DB --> WEB["sejm-web (Next.js)"]
    DB --> ML["ml-service (FastAPI)<br/>analysis endpoints"]
    ML --> WEB
```

- **sejm-sync-service** pulls clubs, MPs, committees, prints, legislative processes and votes from the public Sejm API (with retries) on a 6-hour cron and upserts them into Supabase.
- **Enrichment** extracts text from the bill PDFs, classifies bills by keyword rules, detects urgency, builds a stage timeline and asks an LLM for a short summary.
- **sejm-ml-service** is a FastAPI app with `/analyze/*` endpoints (law references, process dynamics, voting patterns, success factors) built with pandas over the synced data.
- **sejm-web** is a Next.js App Router app with Supabase SSR auth, API routes for the front end, and shadcn/ui (Radix) components.
- **Deployment:** Docker Compose for the three services; a GitHub Actions workflow and an Ansible playbook ship it to a single VPS behind nginx.

## Tech stack

- **Web:** Next.js 16, React 19, TypeScript, Tailwind CSS 4, Radix UI / shadcn, Supabase SSR
- **Sync:** Node.js, TypeScript, node-cron, pdf-parse, OpenAI SDK
- **Analysis:** Python, FastAPI, pandas, NumPy
- **Data and infra:** Supabase (Postgres, Auth), Docker Compose, Ansible, GitHub Actions, nginx

## Run it locally

You need a Supabase project (run the SQL in `sejm-web/scripts/` to create the tables) and, for summaries, an OpenAI API key. Copy the example env files and fill them in:

```bash
cp sejm-web/env.example sejm-web/.env.local
cp sejm-sync-service/.env.example sejm-sync-service/.env
cp sejm-ml-service/.env.example sejm-ml-service/.env
```

Sync service (first full sync runs on start):

```bash
cd sejm-sync-service
npm install
npm run dev
```

Web app (http://localhost:3000):

```bash
cd sejm-web
npm install
npm run dev
```

Analysis service (optional):

```bash
cd sejm-ml-service
pip install -r requirements.txt
uvicorn src.main:app --port 8000
```

Or everything at once with `docker compose up --build` and a root `.env` with the Supabase and OpenAI variables.

## Project structure

```
sejm-web/            Next.js app: pages (bills, votes, watchlist, profile, auth), API routes, UI components
sejm-sync-service/   Sejm API client, sync jobs, enrichment (PDF, classifier, timeline, summaries)
sejm-ml-service/     FastAPI analysis endpoints
ansible/             VPS deployment playbook and templates
```

## Status

Prototype, superseded by [Pryzmat](https://pryzmat.net). Not maintained.

---

More of my work: [madejski.ai](https://madejski.ai)
