# Architecture Decisions Log

Records of key decisions made during development, with reasoning.

---

## 1. Merge mode: Append, not Combine by Position

**Context:** combining three job streams (Remotive, SerpAPI, web3.career) into one list.

**Decision:** `Merge` node in **Append** mode (not "Combine by Position").

**Reason:** the sources return different numbers of items on each run. "Combine by Position" matches items by index across the inputs — with a different item count this produces incorrect or incomplete results. Append simply concatenates all inputs into one list, which is exactly what's needed for collecting jobs from independent sources.

---

## 2. Source detection by structural signature, not by node position

**Context:** normalizing raw responses from three APIs/scrapers into one common schema.

**Decision:** each source is processed by its own Code node right after its HTTP Request, detecting the format based on characteristic fields in the response (`jobs` for Remotive, `jobs_results` for SerpAPI, HTML structure for web3.career).

**Reason:** a node's position in the n8n graph does not guarantee that the expected source's data actually arrives there — easy to break during a refactor. A structural signature is stable even if node order changes.

---

## 3. Deduplication: comparing by URL, history stored in an external markdown file

**Context:** need to avoid processing the same job twice across runs (daily trigger).

**Decision:** deduplication key is the job's `url`. History of seen URLs is stored in a separate `seen_jobs.md` file in the Obsidian vault, read at the start of each run and appended to at the end.

**Alternatives considered and rejected:**
- Hash of `company + title + location` — unnecessary, `url` is stable enough for Remotive and SerpAPI
- n8n Data table / external DB (Postgres/SQLite) — too much infrastructure for this volume (tens of records a day); a plain text file in the existing vault is simpler and doesn't need a new service

**Limitation:** for web3.career, the URL sometimes cannot be extracted from the HTML (`N/A`) — those jobs don't participate in URL-based deduplication. A known tradeoff, not critical at the current volume.

---

## 4. Bug: broken write chain (root cause of deduplication failure)

**Symptom:** the same jobs were shown every day, even though the dedup filter logic in the code was correct.

**Root cause:** the node generating the final report was not connected to any write node — the report was built in memory and then discarded. As a result, the `seen_jobs.md` registry was never updated either: the filter compared new jobs against the same (empty or stale) list every day.

**Lesson:** in n8n, a graph that looks "finished" (a node with correct code, no execution errors) doesn't guarantee the result is actually saved — a broken connection at the end of the chain doesn't throw an error, it just silently drops the data.

**Fix:** added an explicit connection `[report generator] → [Read/Write Files, write]`; added a parallel branch `[after scoring] → [collect new URLs + merge with old ones] → [rewrite seen_jobs.md]`.

---

## 5. Freshness filter: 7 days, source-specific parsing

**Context:** need to exclude jobs older than a week.

**Decision:**
- Remotive: `publication_date` — ISO 8601 timestamp, direct date comparison
- SerpAPI: `detected_extensions.posted_at` — relative string ("3 days ago", "9 hours ago"), parsed with a regex and converted into an absolute date
- web3.career: filter not applied — the source doesn't provide a date in the extractable meta tags

**Fallback logic:** if the date field is missing for a specific job (happens with partial SerpAPI failures), the job is allowed through the filter instead of being dropped. Reasoning: a false-positive pass of a stale job costs less than a false-negative loss of a relevant fresh one.

---

## 6. AI model choice for scoring: Gemini, not Claude API

**Context:** need batch scoring of jobs (tens per day) against a 5-dimension weighted scheme.

**Decision:** Gemini 2.5 Flash, free tier.

**Alternative considered:** Claude API (Haiku 4.5, roughly $1/$5 per 1M tokens input/output) — technically more than capable for this classification task, estimated cost around $4/month at the current volume.

**Reason for not using Claude API:** a Claude Pro/Max subscription does not give access to the Anthropic Messages API — that's a separate product with separate billing (confirmed by official Anthropic documentation). Switching would mean paying pay-as-you-go on top of an already active subscription. Given that Gemini's free tier still works, the extra cost was judged not worth it for this volume. This decision can be revisited if the Gemini quota becomes a real limitation.

---

## 7. On-demand, not batch, résumé/cover letter generation (planned)

**Context:** need to adapt the résumé and generate a cover letter for a specific job.

**Decision (architectural, not yet implemented):** a separate workflow, triggered manually for a selected job — not built into the daily batch pipeline.

**Reason:** batch-generating a PDF/DOCX for every one of the tens of daily jobs is a waste of tokens and doesn't add real value (a candidate applies to a handful of positions, not to everything found). An on-demand run for a specific, already-selected job matches the actual usage pattern.
