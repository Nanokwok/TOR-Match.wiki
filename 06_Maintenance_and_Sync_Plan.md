## 1. Project Team Structure & Ownership

As an undergraduate software engineering course project, documentation maintenance and architectural governance are shared among the project team members according to their technical domains:

### 1.1 Team Members & Primary Ownership Domains

_The areas below are as stated by the team; they are not derived from the repository. Commit history is mixed: for example `qualification.service.ts` has one commit from each of the three members, and `workspace.service.ts` several from two of them._

1. **Thitirat Somsupangsri (`Thitirat`)**
   - **Primary Domain:** Document Flow Architecture & Pipeline Routing (Designed the classification workflow: categorizing incoming procurement document types and determining processing/extraction paths).
   - **Associated Subsystems:** Pure functional qualification matching engine (`qualification.service.ts`), notification and email digest delivery services (`digest.service.ts`, `match-notification.service.ts`), and in-memory database test harness.

2. **Pattadon Udompaipeuk (`BossPattadon`)**
   - **Primary Domain:** Data Ingestion Pipeline, Scraper Architecture & AI Model Integration (Implemented the Comptroller General's Department e-GP RSS feed crawler, streaming archive unpacker, Google Gemini Vertex AI multimodal extraction, announcement lifecycle backfill utilities, and scheduled PowerShell cron runners).
   - **Associated Subsystems:** `egp-rss.ts`, `tor-documents.ts`, `extract.ts`, `announcement-lifecycle.service.ts`, `software-filter.ts`, and CLI maintenance commands.

3. **Atikarn Kruaykriangkrai (`AtikarnKr`, `NanoKwok`)**
   - **Primary Domain:** Fullstack Web Architecture, Frontend BFF & Workspace User Experience (Architected the Next.js App Router BFF, Kanban drag-and-drop workspace, TOR detail views and stepper components, administrative configuration console, and client-side preference/state persistence).
   - **Associated Subsystems:** `frontend/src/app/*`, `workspace.service.ts`, `@dnd-kit` Kanban integration, `SystemSettings.model.ts`, `admin-settings.controller.ts`, and API client utilities.

---

### 1.2 RACI Matrix

| Documentation Section | Primary Owner | Peer Reviewer |
| :--- | :--- | :--- |
| **01 Architecture Overview** | Atikarn Kruaykriangkrai | Thitirat & Pattadon |
| **02 Critical Flows & Sequences** | Pattadon & Thitirat | Atikarn Kruaykriangkrai |
| **03 Data Models & Storage** | Pattadon Udompaipeuk | Thitirat & Atikarn |
| **04 API Contracts & Interfaces** | Atikarn Kruaykriangkrai | Thitirat Somsupangsri |
| **05 Architectural Decision Records** | _Not assigned in the original RACI_ | _Not assigned_ |
| **06 Maintenance & Sync Plan** | Thitirat Somsupangsri | Atikarn & Pattadon |

---

## 2. Consistency Checks: What Exists Today

### 2.1 CI (`.github/workflows/ci.yml`)

CI runs on pushes to `main` and on pull requests, with three jobs:

```mermaid
flowchart LR
    A[Push to main / pull request] --> F[Frontend job]
    A --> B[Backend job]
    A --> S[Secret scan job]
    F --> F1[npm ci -> next typegen -> tsc --noEmit -> lint -> next build]
    B --> B1[npm ci -> tsc --noEmit -> lint -> tsc build]
    S --> S1[Fail if a .env file is tracked -> gitleaks over full history]
```

**CI does not run `npm test`.** The backend and frontend test suites exist and are run by developers locally; no workflow step executes them, so a failing test does not fail the pipeline. Whether `main` is protected so that failing checks or missing approvals block merging is a GitHub repository setting that this documentation does not verify.

### 2.2 Tests (run locally)

| Command | What it runs |
| :--- | :--- |
| `npm test` (repo root) | `npm test` in every workspace that defines it |
| `npm test --workspace backend` | `tsx --import ./tests/setup-env.mjs --test tests/*.test.ts` (29 test files covering qualification, taxonomy, extraction schema, announcement planning, filters, digests, notifications, auth and more) |
| `npm test --workspace frontend` | `tsx --test tests/*.test.ts` (browse filters, deadline logic, admin session) |

Tests that need MongoDB (`auth-api.db.test.ts`, `digest.db.test.ts`) use `mongodb-memory-server` through `backend/tests/helpers/memory-db.ts`.

Some tests act as drift checks between code and schemas:
1. `backend/tests/qualification-taxonomy.test.ts` checks that every `QUALIFICATION_KEYS` entry has a taxonomy entry with both locales, that every criteria type is a key and every key a criteria type, and that every profile field named in the taxonomy is a real path on the `Company` model.
2. `backend/tests/extract-schema.test.ts` renders `extractionSchema` with `z.toJSONSchema` and checks that the result is an object schema with the main fields (it does not call Gemini), and that the certification ids the model may emit match `CERTIFICATION_IDS`.
3. `backend/tests/qualification-keys.test.ts` checks that Thai requirement wording is classified to the right key (for example, net worth is not read as registered capital).

### 2.3 Documentation drift

Nothing checks this wiki against the code automatically; it is maintained by hand. The pull-request template (`.github/pull_request_template.md`) asks for build and lint to pass, no committed `.env`, and schema changes mirrored between `backend/src/models` and `frontend/src/types`. It does not ask for a wiki update, so an update to this wiki should be requested explicitly when a PR changes an endpoint, a model, or the ingestion flow.

---

## 3. Team Review & Cadence

| Cadence | Activity | Primary Objective | Participants |
| :--- | :--- | :--- | :--- |
| **Per PR (Continuous)** | Peer Review | Check code, API contracts, and schema consistency before merging into `main`. The team's intention is at least one peer approval (`CONTRIBUTING.md` describes the branch and PR conventions); this is not enforced by anything in the repository files. | Thitirat, Pattadon, Atikarn |
| **Weekly / As Needed** | Team Sync | Quick check-in to track progress, unblock technical issues, and align tasks across subsystems. | Thitirat, Pattadon, Atikarn |
| **Course Milestones** | Project Demo & Submission | Deliver working features and present progress according to the course grading criteria. | Team & Course Instructor |