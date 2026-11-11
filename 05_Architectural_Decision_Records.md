## ADR-001: Adoption of the Official CGD e-GP RSS Feed over Web Scraping

- **Status:** Accepted (Supersedes legacy Playwright scraper)
- **Date:** 2026-09-30 (date of the commit that added the RSS ingestion)
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
The initial prototype attempted to collect procurement documents by running headless Playwright browsers against the Bangkok Metropolitan Administration portal (`egp2.bangkok.go.th`). 

Besides operational friction (layout changes, timeouts, the weight of running a headless browser), the team was concerned about scraping a government portal:
1. **Unclear permission:** Automated scraping of the BMA portal had no explicit permission, and a comment in `egp-rss.ts` says the feed, unlike scraping `egp2.bangkok.go.th`, "needs no robots.txt exception". (The project did not obtain a legal opinion; this is the team's judgement.)
2. **Brittleness:** The team found the browser-driven crawler fragile (the original ADR cites session checks and rate limits; this was not measured).
3. **An official channel exists:** According to the code comments in `egp-rss.ts`, the CGD publishes the e-GP RSS feed (manual "คู่มือการเชื่อมโยงประกาศจัดซื้อจัดจ้างจากระบบ e-GP ... ในรูปแบบ RSS", December 2024) for agencies to mirror announcements, and it links directly to the announcement documents.

### Decision
Remove the Playwright scraper (it is no longer a dependency in `backend/package.json`; a stale comment about it remains in `.github/workflows/ci.yml`) and ingest announcements from the CGD e-GP RSS feed, parsed with `fast-xml-parser` and fetched with plain HTTP requests. The feed is only served 17:01–08:29 ICT, so runs are meant to happen in that window.

### Alternatives Considered & Rejected
- **Keep the Playwright scraper (and scale it, for example with proxies):** Rejected: working around a portal's access controls was not something the team wanted to do, and a browser per run is heavy. No measurements are recorded in this repository.
- **Commercial scraping APIs:** Rejected for cost and the same uncertainty about permission; not evaluated in detail.

### Consequences & Trade-offs
- **Positive:** Uses the channel the CGD publishes for this purpose; no browser is needed; the feed provides direct document URLs. (Earlier drafts of this page quoted memory and speed improvements; those were not measured in this repository and have been removed.)
- **Negative / Constraints:** The feed is only served 17:01–08:29 ICT and returns at most 20 items per day per query, so ingestion walks day by day (`--days`). The feed's `<link>` is often a document rather than a web page, so the code still makes plain HTTP lookups to the BMA site (`bma-detail-link.ts`, `bma-project-status.ts`, `BMA_BASE_URL`) to find a project's web page and refresh its status. The scheduling script `ingest-cron.ps1` is Windows PowerShell/Task Scheduler only; there is no scheduler for ingestion inside the API server.

---

## ADR-002: Dynamic Pure-Functional Qualification Evaluation vs. Precomputed Stored Match Status

- **Status:** Accepted
- **Date:** 2026-09-09
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
Matching could be done in the browser, or stored as a flag when a TOR is ingested. Both have problems:
1. A stored flag is stale after the contractor updates their capital or adds a certificate, until something recalculates it.
2. Certificates expire with time, which a stored flag does not notice.
3. Client-side evaluation would put the matching rules in the browser bundle and could not support server-side filters such as `eligibleOnly`.

### Decision
Implement qualification evaluation as one pure backend function (`matchCompanyToTor` in `qualification.service.ts`). Call it on every request across the list, detail and qualification endpoints, passing `now`; certificate expiry is compared by calendar date in Asia/Bangkok (UTC+7). The frontend displays the backend's result and does not compute eligibility itself (it only has the criteria-editor configuration for the admin screen).

### Alternatives Considered & Rejected
- **Precomputed flags updated by a batch job:** Rejected because flags would lag behind profile changes until the next batch.
- **Client-side calculation (for example a shared package):** Rejected because it would ship the rules to the browser and block server-side filtering on `GET /api/tors?eligibleOnly=true`.

### Consequences & Trade-offs
- **Positive:** Results reflect the current profile on every request; expiry is judged against the current Bangkok date. The function is pure and takes `now`, so it is easy to unit test (`tests/qualification.test.ts`, `certificate-expiry.test.ts`).
- **Negative / Constraints:** `GET /api/tors` loads every TOR matching the database filter, evaluates each in Node, applies the remaining filters and sorting in memory, and only then paginates, so cost grows with the catalogue size. Saved self-checks for the whole result are fetched with a single `$in` query. The result describes the criteria that could be checked; it is not a guarantee that a bid will be accepted.

---

## ADR-003: Staging Architecture: Isolated `tordrafts` Collection with Auto-Approval Thresholds

- **Status:** Accepted
- **Date:** 2026-09-10
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
Writing model output straight into the public catalog risks showing wrong data (hallucinated values, missing deadlines, wrong qualifications). Requiring a human to approve every announcement would be slow.

### Decision
Architect a two-tier database staging separation:
1. Ingested announcements land exclusively in the `tordrafts` staging collection.
2. Every draft receives an `aiConfidence` score (0–100) from the extraction model.
3. An administrative configuration (`SystemSettings.autoApproveThreshold`, default 90%) dictates promotion:
   - After every extraction, `tor-extraction.service.ts` sets `reviewStatus: "auto-approved"` when auto-approve is enabled and `aiConfidence >= threshold` (an admin-`approved` draft keeps its status). If `publishBlocker()` also passes (title and department present, and an invitation announcement `D0` or `D2` recorded), it calls `publishDraft()` to copy the draft into `tors`. (A post-save hook in `TorDraft.model.ts` implements the same rule for drafts created with `save()`; the ingestion uses `findOneAndUpdate` upserts, which do not run it.)
   - Otherwise the draft stays `need-review` for an admin to review and publish at `/admin/tor-review`. An auto-approved draft that is blocked (no invitation yet) stays unpublished until a later extraction publishes it or `npm run publish:approved` is run.
   - The threshold is editable by an admin (range 50–100, default 90).
4. Field locking (`lockedFields`): the merge step (`tor-merge.ts`) skips fields listed in `lockedFields`. **This is only half implemented:** nothing currently adds fields to `lockedFields` when an admin edits a draft, so admin edits are not yet protected from re-extraction.

### Alternatives Considered & Rejected
- **Single `tors` collection with a draft flag:** Rejected because a query that forgets the filter could expose an unreviewed draft. With separate collections that mistake is not possible for `tors` queries.

### Consequences & Trade-offs
- **Positive:** High-confidence drafts are published without waiting for a person; others are held for review. Re-ingesting a project rewrites the draft. If an admin has approved and published it, later extractions leave the published content alone; status and link updates still reach the published TOR by their own path.
- **Negative / Constraints:** `aiConfidence` is the model's own estimate and has not been calibrated against reviewer decisions, so a high score does not prove correctness. The content is stored twice (draft and published). Field locking is incomplete (above).

---

## ADR-004: Multimodal LLM Extraction with Google Gemini instead of Anthropic Claude on Vertex AI

- **Status:** Accepted (Supersedes Anthropic Claude on Vertex AI)
- **Date:** 2026-10-01 (approximate; from commit history)
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
The extraction subsystem originally targeted Anthropic Claude models on Google Cloud Vertex AI. However, this deployment encountered prohibitive **Enterprise Gating & Quota Restrictions**:
1. **Zero quota for Claude on Vertex AI:** Per the comment in `extract.ts`, Vertex serves Anthropic models at a zero quota that Google only lifts for accounts with a corporate domain and an assigned sales representative.
2. **Barrier for a student project:** The team had no such account, so Claude could not be used through self-service.
3. **Gemini is available directly:** Google's own models need no such approval and accept PDFs as inline input.

### Decision
Use Google Gemini through `@google/genai` on Vertex AI with Application Default Credentials. The model name is read from `EXTRACTION_MODEL` (the diagrams in this wiki assume Gemini 2.5 Flash). Constrain output with `temperature: 0`, `maxOutputTokens: 65535` (main pass) and a Zod-generated JSON Schema (`responseJsonSchema`), and validate the parsed result with Zod before storing it. `temperature: 0` reduces variation but does not make output identical between runs.

### Alternatives Considered & Rejected
- **Anthropic Claude via Vertex AI:** Not usable because of the quota barrier above.
- **Tesseract OCR plus a local open model:** Ruled out on expected effort and hardware cost; it was not benchmarked in this repository.
- **OpenAI models:** Not chosen, mainly because the project already used Google Cloud credentials; not evaluated further.

### Consequences & Trade-offs
- **Positive:** Works on a standard GCP account; PDFs (including scanned ones) are read natively, so there is no OCR step in the pipeline.
- **Negative / Constraints:** Input PDFs are limited to 15MB in total per request (20MB per file in `extract.ts`), so very large tender documents are skipped. The model sometimes returns Thai numerals (converted by `toArabicDigitsDeep`) and, per a comment in `extract.ts`, occasionally answers in prose despite the JSON constraint, which raises an error quoting the start of the answer. `env.ts` and `.env.example` still default `EXTRACTION_MODEL` to `claude-opus-5`; it has to be changed to a Gemini model.

---

## ADR-005: SHA-1 Criteria Fingerprinting to Detect Changed Requirements in Self-Checks

- **Status:** Accepted
- **Date:** 2026-10-01 (approximate; from commit history)
- **Deciders:** University Capstone Project Team

### Context & Problem Statement
Certain qualification requirements cannot be answered by structured company profile data (e.g., subjective clauses like "Never declared bankrupt" or "Experience in municipal flood sensor networks"). The platform provides a "Self-Check" feature allowing contractors to check "Yes/No". 

However, an announcement can be re-issued with altered criteria under the same project ID (e.g., raising a past contract requirement from 5M THB to 10M THB). If a contractor previously answered "Yes" to the 5M requirement, blindly carrying that "Yes" forward to the 10M requirement would record a compliance statement the bidder never made.

### Decision
Generate a deterministic SHA-1 hash (`criteriaFingerprint`) for every requirement:
`SHA-1(key + "::" + stableStringify(criteria) + "::" + torCriteriaTh.trim()).slice(0, 16)`
The server computes it (never the client) and stores it with the bidder's answer in `QualificationSelfCheck`. During evaluation the stored fingerprint is compared with the current one. If they differ, the answer is ignored, the row reports `selfCheckStale: true`, and its status falls back to what the system can determine on its own (`manual-review` for a manual requirement). SHA-1 is used here only to detect change, not for security.

### Alternatives Considered & Rejected
- **Sequential Integer Versioning (`version: 1, 2`):** Rejected because tracking explicit version counters across autonomous scrapers, seed imports, and manual admin edits requires complex transactional state machines.
- **Keying Fingerprint on English Translation:** Rejected because the English translation is generated by the LLM and varies slightly across re-extractions (e.g., "Must not be bankrupt" vs. "Shall not be bankrupt"), causing artificial staleness without any actual change to the legal requirement.

### Consequences & Trade-offs
- **Positive:** An answer only counts while the requirement's key, criteria and Thai text are unchanged, and there is no version counter to maintain.
- **Negative / Constraints:** Bidders must re-confirm when the requirement changes. Any change to the Thai text, even a re-extraction that words it differently, also marks the answer stale. The 16-character truncation could in principle collide, which is negligible at this scale. Self-check answers never affect `eligible`; they only change what the bidder sees and `readyToBid`.
