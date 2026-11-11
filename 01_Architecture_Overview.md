## 1. Executive Summary

### 1.1 Problem Domain & Context
_This section is the team's understanding of the problem, not something the code or any measurement verifies._

In Thailand, public-sector procurement (for example by the Bangkok Metropolitan Administration, BMA) is overseen by the Comptroller General’s Department (CGD / กรมบัญชีกลาง). Procurement requirements are published in Terms of Reference (TOR / ขอบเขตของงาน) documents, which in the data this project handled are Thai PDFs, often inside ZIP archives together with other attachments.

The problems the project set out to address:
1. **Reading TORs by hand is slow.** Finding the mandatory qualifications (for example minimum registered capital, a past single-contract value, ISO/CMMI certificates, e-GP registration) means reading long Thai documents. The team's concern is that a missed requirement could waste bid-preparation effort; the project has not measured how often this happens or how much time the tool saves.
2. **Projects change over time.** A project moves through announcements: plan (P0), draft tender (B0), invitation (D0), changes (D2), median price (15), cancellation (D1) and winner (W0), among others. The deadline appears in the invitation, and later announcements can change or cancel it.
3. **Discovery is inconvenient.** The CGD feed used here is only served 17:01–08:29 ICT and returns at most 20 items per day per query (see `egp-rss.ts`).

### 1.2 System Purpose
**TOR-Match** is a procurement-matching web app built as a capstone project. It ingests procurement announcements from the CGD e-GP RSS feed, extracts structured data from the announcement PDFs with a multimodal LLM (Gemini), matches the extracted qualification requirements against company profiles with a deterministic function, offers a Kanban workspace for tracking tenders, and sends in-app and SMTP email notifications (instant alerts, deadline reminders, daily/weekly digests).

> **Status note.** The backend (ingestion, extraction, matching, notifications, admin review) is implemented, with unit tests for many parts (29 test files; the extraction call to Gemini itself is not covered, only its schema). Parts of the frontend (admin overview, admin settings defaults, the dashboard aggregates) still read mock data from `frontend/src/server/db/mock/*`. The system has not been validated against real bid outcomes.

### 1.3 High-Level Business Goals
- **Reduce Disqualification Risk:** Give contractors an automated check (Passed / Failed / Insufficient Data / Manual Review) of the qualification criteria that a company profile can answer, so obvious mismatches are caught early. It is an aid, not a guarantee: requirements the profile cannot answer stay with the bidder, and the tender committee decides eligibility.
- **Lifecycle Tracking:** Record project status changes (draft, open, changed, cancelled, awarded, ...) and keep the history of announcements per project.
- **Fewer Wasted AI Calls:** By default only announcements whose title looks software-related are downloaded and sent to the model, using a free title heuristic (`--all` overrides it). The heuristic can misclassify, so the result is stored as a `softwareRelated` label.
- **Bilingual Data:** User-facing text is stored as `{ en, th }` pairs, and search and filters cover both languages.

---

## 2. Goals & Non-Goals

### 2.1 Goals
- **Feed Ingestion & Normalization:** Read the CGD e-GP RSS feed for the nine announcement types (P0, 15, B0, D0, D1, D2, W0, W1, W2). The feed is only served 17:01–08:29 ICT, so ingestion is meant to be run in that window. Thai numerals (๐–๙) in model output are converted to Arabic digits (`toArabicDigitsDeep`); dates are requested from the model as `YYYY-MM-DDTHH:mm:ss+07:00` strings.
- **Multimodal AI Extraction:** Unpack ZIP archives, rank the PDFs inside, and extract structured fields with Google Gemini (Vertex AI) using a Zod-generated JSON Schema, `temperature: 0`, and `maxOutputTokens: 65535`. Output is validated against the schema before it is stored.
- **Staging Before Publishing:** Extractions are written to `TorDraft` first. After each extraction, `tor-extraction.service.ts` marks the draft `auto-approved` when auto-approve is enabled and its `aiConfidence` (self-reported by the model) meets the admin-set threshold (otherwise `need-review`; a draft an admin has already `approved` keeps that status), and publishes it to `Tor` if it also has an invitation announcement (D0/D2). A high-scoring draft without an invitation stays `auto-approved` unpublished until a later extraction or `npm run publish:approved` publishes it. An admin can also publish any draft by hand.
- **Per-Request Qualification:** Eligibility is computed on every request from the current company profile; no match flag is stored. Certificate expiry is compared against the current date in Bangkok time.
- **Self-Check With Staleness Detection:** A bidder can answer requirements that the system cannot verify. Each answer is stored with a SHA-1-based fingerprint (used as a change detector, not for security) of the requirement; if the requirement's key, criteria or Thai text changes, the old answer is ignored and shown as stale. Self-check answers change what the bidder sees but never change `eligible`.
- **Workspace & Notifications:** A drag-and-drop Kanban workspace with checklists, plus notifications for new matches, high budget, deal-breakers, and 7-day/3-day/24-hour deadline reminders, and daily/weekly digest emails guarded by a unique `DigestRun` record per user, kind and period.

### 2.2 Non-Goals
- **Direct Bid Submission (e-GP Integration):** TOR-Match does not submit tenders, bids, or financial deposits to government portals. The platform serves as an analysis and workflow tool; actual bids must be submitted through official government portals.
- **Legal Guarantee of Bid Acceptance:** Qualification evaluations represent internal compliance checks against published criteria. The system does not guarantee that a government tender committee will award a contract.
- **Generic OCR Pipeline Hosting:** The system does not maintain custom Tesseract or standalone OCR worker pools. Scanned documents are handled natively via multimodal document ingestion in Gemini.
- **Arbitrary Document Authoring:** TOR-Match does not generate new procurement TORs or draft bidding documents; it extracts, monitors, and matches existing public announcements.

---

## 3. Tech Stack & Justification

| Layer | Technology | Exact Version (package.json) | Technical Rationale & Architectural Trade-off |
| :--- | :--- | :--- | :--- |
| **Monorepo Architecture** | npm Workspaces | npm workspaces (root `package.json`) | Root `package.json` declares the `frontend` and `backend` workspaces with one lockfile, keeping both packages in one repository without extra tooling such as Nx or Turborepo. Frontend and backend types are still maintained separately (the models carry comments such as "Mirrors src/types/... on the frontend"). |
| **Backend Framework** | Node.js / Express | `express ^4.19.2`<br>`typescript ^5.5.3`<br>`tsx ^4.16.2`<br>`zod ^3.23.8` | Express API in TypeScript. CI runs on Node 22. Request validation uses Zod (v3 API; `extract.ts` imports the v4 subpath for `toJSONSchema`). |
| **Database & ODM** | MongoDB Atlas / Mongoose | `mongoose ^8.5.0` | Chosen for the nested bilingual (`{en, th}`) documents, polymorphic qualification criteria, and embedded arrays, which map directly onto documents. |
| **AI / Multimodal Extraction** | Google GenAI SDK (`@google/genai`) | `@google/genai ^2.24.0`<br>Model name read from `EXTRACTION_MODEL` | Gemini through Vertex AI (Application Default Credentials, `VERTEX_PROJECT_ID`). Gemini reads PDFs natively, so there is no separate OCR step. It replaced Claude on Vertex AI because, per the comment in `extract.ts`, Vertex serves Anthropic models at a zero quota that is only lifted for accounts with a corporate domain and a sales contact. **Known inconsistency:** `env.ts` and `backend/.env.example` still default `EXTRACTION_MODEL` to `claude-opus-5`; it must be set to a Gemini model (this wiki's diagrams assume Gemini 2.5 Flash) before running extraction. |
| **Archive & Stream Processing** | `fflate` & `fast-xml-parser` | `fflate ^0.8.3`<br>`fast-xml-parser ^5.11.2` | `fflate` decompresses tender ZIP archives in memory, checking each entry's declared size and skipping PDFs over the budget. `fast-xml-parser` parses the CGD RSS XML. |
| **Authentication & Security** | JWT, `bcryptjs`, Google OAuth | `jsonwebtoken ^9.0.2`<br>`bcryptjs ^2.4.3`<br>`google-auth-library ^11.3.1` | JWT (default 7 days) in an HttpOnly, `SameSite=Lax` cookie named `tm_token` (configurable via `AUTH_COOKIE_NAME`); `Secure` is set only when `NODE_ENV=production`. The backend also accepts `Authorization: Bearer`. Email/password and Google sign-in (authorization-code flow, with a `state` value checked by the frontend callback) are supported. In production the server refuses to start without `JWT_SECRET`. |
| **Frontend Framework** | Next.js (App Router) | `next 16.3.0`<br>`react 19.2.8`<br>`react-dom 19.2.8` | Server Components and Server Actions act as a backend-for-frontend: the Next server reads the auth cookie and calls the Express API with `Authorization: Bearer`, using `cache: "no-store"` (`lib/api-client.ts`). `proxy.ts` only checks that the auth cookie exists; the backend verifies the token. |
| **Styling & UI Components** | Tailwind CSS v4, Base UI, shadcn/ui | `tailwindcss ^4`<br>`@base-ui/react ^1.7.0`<br>`lucide-react ^1.31.0`<br>`motion ^13.0.0`<br>`@dnd-kit/core ^6.3.1` | CSS-variable theming (light/dark), Base UI primitives for dialogs and menus, and `@dnd-kit` for the Kanban drag-and-drop. |
| **Communications** | Nodemailer | `nodemailer ^10.0.15` | SMTP transport for notification emails and digests. Optional: with no `SMTP_HOST` the app runs and email is skipped with a warning. |

---

## 4. High-Level System Architecture

The following PlantUML component diagram illustrates user entry points, client architecture, backend services, persistence, and external government/AI dependencies.

![System Container Overview](Image/01-system-container-overview.svg)

![Backend and Domain Architecture](Image/01-backend-domain-architecture.svg)

![Ingestion and AI Pipeline](Image/01-ingestion-ai-pipeline.svg)

_The diagrams are simplified. The backend diagram omits the admin controllers (drafts, settings, admin companies), the `tordrafts`, `scrapejobs`, `notificationsettings` and `systemsettings` collections, and the in-process schedulers. The first diagram labels the feed read as coming from the API server; in practice it is done by the separate `npm run ingest` command, which reuses backend code. The model name in the diagrams is illustrative (see §3)._

---

## 5. Component Responsibilities & Bounded Contexts

| Module / Subsystem | Bounded Context | Primary Responsibilities | Notes / Invariants (as implemented) |
| :--- | :--- | :--- | :--- |
| **`backend/src/scraper/egp-rss.ts`** | External Integration / Ingestion | Fetches and parses the CGD e-GP RSS feed; defines the announcement-type (`P0`, `15`, `B0`, `D0`, `D1`, `D2`, `W0`, `W1`, `W2`) and method-id tables; exposes `isFeedOpen()` for the 17:01–08:29 ICT window; supports day-by-day queries. | The feed returns at most 20 items per day, so `countByDay`/`truncated` report when items were dropped and callers query one day at a time. `run-rss-ingest.ts` and `run-feed-walk.ts` both call `isFeedOpen()` and print a warning outside the window, then carry on; neither refuses to run. |
| **`backend/src/scraper/announcement-plan.ts`** | Ingestion / Planning | Decides one action per project per run: extract, record a status change, run the median-price pass, or just record links. | A project is only created from a B0 tender document. Cancellation/award outcomes (D1, W0, W1, W2) are recorded from the announcement type alone, with no download or model call. A median-price (`15`) model call is made only for a project already held. |
| **`backend/src/scraper/software-filter.ts`** | Domain / Filtering | Title-only heuristic that decides whether an announcement looks like software work (boilerplate stripped, non-IT subjects excluded). | Free to run (no network or model call). `run-rss-ingest.ts` stores the result as `softwareRelated` and by default ingests only software-looking projects; `--all` ingests everything. It is a heuristic and can be wrong in both directions. |
| **`backend/src/scraper/tor-documents.ts`** | Infrastructure / Stream I/O | Downloads documents; unpacks ZIP archives with `fflate`; ranks PDFs (`doc_*` before `annoudoc_*`). | Total PDF bytes sent per request are capped at 15MB (PDFs larger than that are skipped); downloads above 256MB are rejected. |
| **`backend/src/scraper/extract.ts`** | Infrastructure / AI Services | Calls Gemini through Vertex AI with the PDF as an inline part: a main extraction pass, plus small dedicated passes for the median price and the deadline. Uses `temperature: 0`, `maxOutputTokens: 65535` (main pass) and a Zod-generated JSON Schema. | Output is parsed, run through `toArabicDigitsDeep`, validated with Zod, and passed through qualification repair before it is stored. The model name comes from `EXTRACTION_MODEL` (see §3 for the inconsistent default). A final check rejects a request whose documents total more than 20MB. In practice it does not trigger, because `tor-documents.ts` has already trimmed the set to 15MB. |
| **`backend/src/services/qualification.service.ts`** | Domain / Compliance Engine | `matchCompanyToTor(company, tor, now, selfChecks)` evaluates each requirement and returns per-row status plus `eligible`, `readyToBid`, `status` and `requiresManualReview`. | A pure function: it takes `now` as a parameter and does no database access. Certificate expiry is compared against today's date in Bangkok (UTC+7). `eligible` is based only on automated criteria and never on self-check answers; `readyToBid` also counts the bidder's own confirmations. |
| **`backend/src/domain/qualification-taxonomy.ts`** | Domain / Taxonomy | Shared qualification vocabulary (`QUALIFICATION_KEYS`) and `criteriaFingerprint`. | The fingerprint covers the key, the stable-stringified criteria and the trimmed Thai clause text (not the English translation). |
| **`backend/src/services/tor-publish.service.ts`** | Domain / Workflow | Copies a draft's content into `tors` (allow-listed fields) and triggers match notifications. | Called by the admin publish endpoint, by `tor-extraction.service.ts` after an auto-approved extraction, by `run-publish-approved.ts`, and by a post-save hook in `TorDraft.model.ts` (which only fires for drafts created with `save()`/`create()`, not for the ingestion's `findOneAndUpdate` upserts). `publishBlocker()` requires a title and department and an invitation announcement (`D0` or `D2`). Besides these paths, `tors` is also written by the seed script and by status/link updates from `announcement-lifecycle.service.ts` and `npm run age:status`. |
| **`backend/src/services/match-notification.service.ts`** | Domain / Notifications | Works out which companies are newly eligible for a published TOR, raises high-budget (budget above ฿10M) and deal-breaker alerts, formats bilingual in-app notifications and emails. | Skips any notification whose `dedupeKey` already exists (a lookup before insert; the index on `dedupeKey` is not unique, so two concurrent runs could in principle both insert). |
| **`backend/src/services/deadline-reminder.service.ts`** | Domain / Scheduled Jobs | Sends 7-day, 3-day and 24-hour deadline reminders. | Runs hourly inside the API process (`startDeadlineReminderScheduler`), disabled with `DEADLINE_REMINDERS_ENABLED=false`; also runnable via `npm run notify:deadlines`. |
| **`backend/src/services/digest.service.ts`** | Domain / Scheduled Jobs | Builds and sends the daily and weekly digest emails at each user's chosen time. | Checked every 15 minutes inside the API process, disabled with `DIGESTS_ENABLED=false`; also runnable via `npm run notify:digests`. A unique index on `DigestRun (userId, kind, periodKey)` is used as the send lock. |
| **`backend/src/services/announcement-lifecycle.service.ts`, `tor-merge.ts`, `deadline-status.service.ts`** | Domain / Lifecycle | `announcement-lifecycle.service.ts` records newly seen announcement links and status changes (cancelled, awarded, ...) on the draft and, if published, on the live TOR, without a model call; `tor-merge.ts` decides which fields of a new extraction may overwrite stored values (it skips any field listed in the draft's `lockedFields`, but see the limitation below: nothing populates that list yet); `deadline-status.service.ts` moves a status along when its deadline has passed. | For example, an official median price from form `15` is not overwritten by a later extraction. |
| **`frontend/src/server/services/*`, `frontend/src/actions/*`** | Presentation / BFF | Server-side code that calls the Express API with the user's token and maps responses for the UI. | `lib/api-client.ts` uses `cache: "no-store"`. **Not everything is wired to the API yet:** `dashboard.service.ts`, the admin overview page and the admin settings defaults still read from `frontend/src/server/db/mock/*`. |

## 6. Runtime & Operations

| Concern | How it works today |
| :--- | :--- |
| **API server** | `backend/src/index.ts` connects to MongoDB, mounts everything under `/api`, and starts the deadline-reminder and digest schedulers unless disabled by env flags. `GET /api/health` returns `{ ok: true }`. |
| **Ingestion** | Run on demand or from a scheduler: `npm run ingest` (`run-rss-ingest.ts`, options such as `--days N`, `--offset N`, `--dry-run`, `--all`, `--force`, `--types`). The repository ships a Windows PowerShell wrapper, `backend/scripts/ingest-cron.ps1`, meant to be registered with Windows Task Scheduler (18:00 and 07:00). `ingest-cron.ps1` runs `run-rss-ingest.ts` with no flags, so it uses the script's default query (not `--days`); add flags there if a deeper walk is wanted. There is no ingestion scheduler inside the API process. |
| **Admin settings** | `SystemSettings` (singleton) holds `autoApproveEnabled`, `autoApproveThreshold` and other values editable via `/api/admin/settings`. Backend logic reads only the auto-approve fields (`TorDraft` post-save hook) and `supportEmail` (email sender, `email.service.ts`); `scraperEnabled`, `scraperIntervalMinutes`, `ocrWorkers`, `notifyOnOcrFailure`, `notifyOnNewSignup`, `maintenanceMode` and `adminSessionMinutes` are stored and returned but nothing in the backend reads them yet. |
| **Admin session** | Admin pages use a separate frontend session: an HMAC-signed `tm_admin_session` cookie (`SameSite=Strict`, path `/admin`, 30 minutes of inactivity) and a `tm_admin_api_token` cookie holding the backend JWT. The backend still enforces `role: "admin"` on every admin route. |
| **Backend env vars** | `MONGODB_URI` (required), `PORT` (4000), `CORS_ORIGIN`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `AUTH_COOKIE_NAME` (`tm_token`), `VERTEX_PROJECT_ID`, `VERTEX_REGION`, `EXTRACTION_MODEL`, `EGP_RSS_URL`, `EGP_DEPT_ID`, `SCRAPER_USER_AGENT`, `BMA_BASE_URL`, `SMTP_*`, `MAIL_FROM`, `APP_URL`, `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET`, `DIGESTS_ENABLED`, `DEADLINE_REMINDERS_ENABLED`, `ADMIN_EMAIL`/`ADMIN_PASSWORD`/`ADMIN_NAME` (only for `npm run seed:admin`). See `backend/.env.example`. |
| **Frontend env vars** | `NEXT_PUBLIC_API_URL`, `AUTH_COOKIE_NAME` (must match the backend), `ADMIN_SESSION_SECRET`. |

## 7. Known Limitations

- `EXTRACTION_MODEL` defaults to `claude-opus-5` in `env.ts` and `.env.example`, which does not match the Gemini-based extraction code.
- Several admin settings are not consumed by any backend logic (see §6).
- Parts of the frontend still use mock data (see §5).
- Notification de-duplication relies on a lookup before insert, not on a unique index.
- `ScrapeJob` records are written by the extraction service, but no admin screen in this repository reads them.
- **Field locking is only half built:** `tor-merge.ts` skips fields named in `TorDraft.lockedFields`, but no code (including `PUT /api/tor-drafts/:id`) adds fields to that list, so an admin's edits can still be overwritten by a later extraction of the same project.
- `aiConfidence` is the model's own score and is a triage signal, not a measured accuracy.
