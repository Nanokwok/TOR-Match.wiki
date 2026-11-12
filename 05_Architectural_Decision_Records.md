Short notes on the main design decisions. Dates are roughly when the change was committed.

## ADR-001: Use the e-GP RSS feed instead of scraping (2026-09-30)

**Context.** The first version used Playwright to scrape the BMA portal (`egp2.bangkok.go.th`). It was fragile and heavy to run, and we had no clear permission to scrape. A comment in `egp-rss.ts` says the CGD publishes the RSS feed for mirroring announcements and that, unlike scraping, it needs no robots.txt exception. We did not get a legal opinion; this is our own judgement.

**Decision.** Remove the Playwright scraper and read the CGD RSS feed with plain HTTP requests and `fast-xml-parser`.

**Trade-offs.**
- The feed is only served 17:01–08:29 ICT and returns at most 20 items per day per query, so ingestion walks day by day (`--days`).
- Some links in the feed are documents, not web pages, so we still make small HTTP lookups to the BMA site to find a project's web page and refresh its status (`bma-detail-link.ts`, `bma-project-status.ts`).
- `ingest-cron.ps1` only works with Windows Task Scheduler. There is no ingestion scheduler in the API server.

## ADR-002: Compute qualification on every request (2026-09-09)

**Context.** A stored "match" flag goes stale when a company updates its profile or a certificate expires. Doing the matching in the browser would put the rules in the bundle and block server-side filters like `eligibleOnly`.

**Decision.** One pure function, `matchCompanyToTor`, called on every list, detail and qualification request. Certificate expiry is compared by calendar date in Bangkok.

**Trade-offs.** Results always reflect the current profile and the function is easy to unit test. But `GET /api/tors` loads all TORs that match the database filter, evaluates each one in Node, filters and sorts in memory, and only then paginates, so it will get slower as the catalogue grows.

## ADR-003: Drafts are separate from published TORs (2026-09-10)

**Context.** Model output should not go straight into the public catalog, but approving every announcement by hand would be slow.

**Decision.**
- Extractions go to `tordrafts` first, each with an `aiConfidence` score from the model.
- After each extraction, if auto-approve is on and the score reaches `autoApproveThreshold` (default 90, range 50–100), the draft becomes `auto-approved` and is published to `tors` once it has an invitation (D0 or D2). Otherwise it stays `need-review` for an admin.
- `lockedFields` was meant to protect an admin's edits from later extractions. The merge step respects it, but nothing fills it in yet, so this part is unfinished.

**Trade-offs.** A high score does not prove the data is right, because the model scores itself and we have not compared it with reviewer decisions. The content is stored twice (draft and published).

## ADR-004: Gemini instead of Claude on Vertex AI (2026-10-01)

**Context.** We first used Claude on Vertex AI, but Vertex gives Anthropic models a zero quota unless the account has a corporate domain and a sales contact (see the comment in `extract.ts`). We did not have that.

**Decision.** Use Gemini through `@google/genai` on Vertex AI. It reads PDFs directly, so there is no OCR step. Output is constrained with a Zod-generated JSON Schema and `temperature: 0`, and checked with Zod afterwards.

**Trade-offs.**
- PDFs sent per request are limited to 15MB in total, so very large tender documents are skipped.
- Gemini sometimes writes Thai digits (we convert them) and now and then answers in prose instead of JSON, which raises an error.
- `EXTRACTION_MODEL` still defaults to `claude-opus-5` in `env.ts` and `.env.example`. It needs to be set to a Gemini model.

We did not benchmark a Tesseract + local model setup or OpenAI models.

## ADR-005: Fingerprint each requirement for self-check answers (2026-10-01)

**Context.** Some requirements can't be checked from a company profile ("not bankrupt", "experience in ..."), so bidders answer Yes/No themselves. An announcement can be re-issued with a different threshold, for example 5M raised to 10M, and an old "Yes" should not carry over.

**Decision.** Store a fingerprint with every answer: `SHA-1(key + "::" + stableStringify(criteria) + "::" + thaiClause.trim())`, first 16 hex characters. The server computes it. If it no longer matches the current requirement, the answer is ignored and the row shows `selfCheckStale: true`. SHA-1 is only used to notice changes.

**Trade-offs.** Any change to the Thai text makes an answer stale, even if only the wording changed. We use the Thai text because the English is re-translated on every extraction. Self-check answers never affect `eligible`.
