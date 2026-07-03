# Job Scout MVP

An automated job search pipeline: collects job listings from three sources, scores each one with AI against a configurable candidate profile, removes duplicates between runs, filters by freshness, and saves the result to Obsidian.

This is a practical project in AI engineering and workflow automation, built from scratch with iterative debugging of real bugs — not a tutorial, but a working production tool repackaged into a generic template for publishing.

**This is a skeleton, not a ready-to-use solution.** The candidate profile, include/exclude keywords, and search queries are all moved into a single `Config` node at the start of the graph — fill it with your own data before running. The original production data (author's profile, specific roles, API keys) is not included in this public version.

## Why

Changing career direction often means watching the job market across several overlapping profiles at the same time. Doing this manually across multiple platforms every day does not scale. The pipeline automates collection, filtering, and prioritization, leaving the human only the final decision — apply or skip.

## Architecture

![Pipeline graph in n8n](docs/architecture.png)

**Data sources:**
| Source | Access type | Publication date |
|---|---|---|
| Remotive API | REST JSON | `publication_date` (ISO) |
| SerpAPI (Google Jobs) | REST JSON | `detected_extensions.posted_at` (relative string, parsed manually) |
| web3.career | HTML scraping `<head>` | not available — date filter is not applied to this source |

**Normalization:** each source is processed by its own Code node (`Normalize + Date Filter (SerpAPI)` / `Normalize + Date Filter (Remotive)` / `Normalize (No Date, Web3)`), which brings the response into one common schema (`title`, `company`, `url`, `location`, `description`, `source`). Source detection is based on the structural signature of the response, not on the node's position in the graph, because the raw API wrappers come in different formats.

**Filtering (before AI scoring, cheap step):** `Dedup + Keyword Filter` node, reading history from `Seen Jobs — Read File` / `Seen Jobs — Parse URLs`.
1. Deduplication — compares `url` against history (`seen_jobs.md`), also catching duplicates within the same run
2. Keyword filter — include-list for target roles, exclude-list (Senior/Lead/Head/Intern/ML Engineer/Data Engineer, etc.)
3. Freshness filter — jobs older than 7 days are dropped (Remotive, SerpAPI); web3.career is not filtered because it has no reliable date field

**AI scoring** (`Build Scoring Batch` → `Build Gemini Payload` → `Message a Model (Gemini)` → `Parse Gemini Response`, Gemini 2.5 Flash): every job that passes the filters gets scored across 5 dimensions (0–16 points total):

| Dimension | Weight | What it measures |
|---|---|---|
| Domain Fit | 0–3 | Finance / Web3 / Risk |
| Analytics Fit | 0–3 | BI / Data / Product Analytics |
| Stack Fit | 0–4 | SQL / Python / Power BI / Tableau / dbt / Dune |
| Impact Fit | 0–3 | Automation / Optimization / Metrics |
| Growth Fit | 0–3 | Career growth / Web3 / portfolio |

Tiers: 13–16 Strong · 9–12 Moderate · 5–8 Weak · 0–4 No Match. `apply: true` when score ≥ 9 — used as a flag for further prioritization.

**Output:** `Generate Report (Markdown)` node builds the report `Job-Search-{date}.md` with a summary table and a detailed breakdown for each job → `Report — Write to Vault`. In parallel, `Prepare Seen Jobs Update` → `Seen Jobs — Write Updated File` updates the deduplication registry.

## Tech stack

- **n8n** (self-hosted, Community Edition) — workflow orchestration
- **Remotive API, SerpAPI, web3.career** — job data sources
- **Google Gemini 2.5 Flash** — AI scoring (free tier, batch mode)
- **Obsidian** — output storage (markdown)
- Normalization, deduplication, and filtering logic — JavaScript (n8n Code nodes)

## Known issues and fixes along the way

A big part of this project is not just the final architecture, but the process of debugging real production automation bugs.

**Bug 1 — deduplication was not working.**
Symptom: the pipeline returned the same jobs every day.
Root cause: the final report-generation node was not connected to any write node — the registry file (`seen_jobs.md`) was never actually updated on disk, so the dedup filter kept comparing new jobs against an empty or stale history.
Fix: closed the loop between the report generator and the write node; added a separate branch that, after AI scoring, appends the new `url`s to `seen_jobs.md` (merging old and new lists without duplicates).

**Bug 2 — outdated jobs were not filtered out.**
Root cause: none of the three sources parsed the publication date, even though two of them (Remotive, SerpAPI) actually return this information in the API response.
Fix: added parsing for `publication_date` (Remotive, ISO format) and `detected_extensions.posted_at` (SerpAPI, relative string like "3 days ago", converted into an actual date) with a 7-day cutoff. For web3.career (HTML scraping, no date available in `<head>`), the filter is intentionally not applied — letting a job through is a safer default than losing a valid one due to missing data.

## What's next

- Switching AI scoring from Gemini to Claude (API) — postponed: pay-as-you-go API pricing was judged too costly for this volume of work while Gemini's free tier still covers it
- On-demand résumé and cover letter generation for a specific job (PDF/DOCX), triggered manually per selected position — using a master résumé as the base for adaptation

## Repository structure

```
job_scout_mvp/
├── README.md                          — this file
├── workflows/
│   └── job_scout_mvp_template.json    — n8n workflow export (import via "Import from File")
├── docs/
│   ├── architecture.png               — screenshot of the graph in n8n
│   └── architecture-decisions.md      — log of key architecture decisions
└── .env.example                       — what to configure before running
```

## Quick start

1. Import `workflows/job_scout_mvp_template.json` into n8n (⋯ → Import from File)
2. Open the **Config (fill in your data)** node and fill in:
   - `vault_path` — path to your Obsidian vault
   - `candidate_profile` — your profile (skills, target roles, location, exclusions) used in the AI scoring prompt
   - `include_keywords` / `exclude_keywords` — filter based on job title
   - `search_queries` — search queries for each source (Remotive/SerpAPI/web3.career)
3. Connect credentials: SerpAPI key (in the Google Jobs HTTP Request nodes), Google Gemini API (via n8n Credentials UI)
4. Activate the Schedule Trigger
