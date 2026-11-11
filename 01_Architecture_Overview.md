## 1. Executive Summary

### 1.1 Problem Domain & Context
In Thailand, government procurement for public sector organizations such as the Bangkok Metropolitan Administration (BMA) is governed by strict, legally binding regulations overseen by the Comptroller General’s Department (CGD / กรมบัญชีกลาง). Procurement opportunities are published through Terms of Reference (TOR / ขอบเขตของงาน) documents. These documents typically take the form of unstructured, dense, multi-page Thai PDFs, often packaged inside nested ZIP archives alongside scanned annexes, price determination sheets (บก.06), and draft notices.

Tech agencies and IT contractors face critical friction points:
1. **High Sunk Cost of Manual Evaluation:** Evaluating a single TOR requires senior technical and legal personnel to read 50–100+ pages of legalistic Thai text to identify mandatory qualifications (e.g., minimum registered capital, past single-contract performance thresholds, ISO/CMMI certifications, and e-GP registrations). A misjudgment results in disqualification after spending weeks preparing an elaborate bid proposal.
2. **Dynamic Procurement Lifecycle:** Public tenders progress through fluid stages—from procurement plans (P0) and draft TOR public hearings (B0) to formal invitations (D0), amendments (D2), median price certifications (15), cancellations (D1), and awards (W0). Deadlines are stated only in specific notices and are frequently updated or cancelled.
3. **Fragmented Discovery:** The official e-GP portal relies on legacy search interfaces with time-constrained batch RSS feeds that operate only outside standard business hours.

### 1.2 System Purpose
**TOR-Match** is an enterprise-grade procurement intelligence and automated compliance matching platform. It ingests government procurement notices directly from official e-GP feeds, parses and normalizes unstructured multilingual documents using multimodal large language models (LLMs), executes pure-functional qualification matching against structured company profiles, tracks bidder workflows via a Kanban workspace, and dispatches real-time and scheduled notifications (in-app and SMTP email digests).

### 1.3 High-Level Business Goals
- **Eliminate Disqualification Risk:** Provide tech contractors with an instant, deterministic, transparent verification of eligibility (Pass / Fail / Insufficient Data / Manual Review) before bidding resources are committed.
- **Automated Lifecycle Intelligence:** Automatically track project progressions, deadline shifts, and amendment notices across the procurement lifecycle.
- **Zero-Waste Ingestion:** Filter out non-software government purchases (e.g., medical supplies, construction, fleet maintenance) using a cost-free pre-filter rule engine before activating multimodal AI extractions.
- **Bilingual Accessibility:** Provide seamless parity between Thai administrative terminology and international English representations across search, filtering, and data models.

---

## 2. Goals & Non-Goals

### 2.1 Goals
- **Automated Feed Ingestion & Normalization:** Ingest CGD e-GP RSS announcements across all nine procurement document stages during the designated operating window (17:01–08:29 ICT), normalizing Buddhist Era (BE) dates to CE ISO-8601 strings and Thai numerals (๐–๙) to Arabic digits.
- **Multimodal AI Extraction with Guardrails:** Decompress ZIP archives, rank and isolate authoritative tender documents, and extract structured criteria via Google Gemini with deterministic JSON Schema enforcement, zero temperature, and strict token limits.
- **Staging & Governance Separation:** Isolate unverified AI extractions in a distinct staging repository (`TorDraft`), requiring confidence threshold verification or manual administrative sign-off before public catalog promotion (`Tor`).
- **Dynamic Real-Time Qualification:** Evaluate company eligibility on every request against current live profiles and Bangkok-calendar certificate expirations, strictly avoiding stale precomputed match flags.
- **Bidder Self-Check with Cryptographic Staleness Detection:** Allow contractors to self-declare qualitative/manual criteria with SHA-1 fingerprinting that automatically invalidates self-check approvals whenever administrative or feed updates alter criteria text or thresholds.
- **Workflow & Notification Engine:** Support a drag-and-drop Kanban workspace with checklists, combined with an event-driven alert system (new matches, deal-breaker amendments, budget alerts, and 7d/3d/24h deadline countdowns) and scheduled digests with distributed idempotency locks.

### 2.2 Non-Goals
- **Direct Bid Submission (e-GP Integration):** TOR-Match does not submit tenders, bids, or financial deposits to government portals. The platform serves as an analysis and workflow tool; actual bids must be submitted through official government portals.
- **Legal Guarantee of Bid Acceptance:** Qualification evaluations represent internal compliance checks against published criteria. The system does not guarantee that a government tender committee will award a contract.
- **Generic OCR Pipeline Hosting:** The system does not maintain custom Tesseract or standalone OCR worker pools. Scanned documents are handled natively via multimodal document ingestion in Gemini.
- **Arbitrary Document Authoring:** TOR-Match does not generate new procurement TORs or draft bidding documents; it extracts, monitors, and matches existing public announcements.

---

## 3. Tech Stack & Justification

| Layer | Technology | Exact Version (package.json) | Technical Rationale & Architectural Trade-off |
| :--- | :--- | :--- | :--- |
| **Monorepo Architecture** | npm Workspaces | Native npm 10+ | Root `package.json` workspaces (`frontend`, `backend`). Eliminates multi-repo drift between frontend contracts and backend DTOs while avoiding the tooling overhead of Nx or Turborepo. |
| **Backend Framework** | Node.js / Express | `express ^4.19.2`<br>`typescript ^5.5.3`<br>`tsx ^4.16.2` | Node.js provides lightweight asynchronous I/O ideal for handling concurrent HTTP requests, streaming document downloads, and scheduled cron jobs. TypeScript ensures strict type safety across domain logic. |
| **Database & ODM** | MongoDB Atlas / Mongoose | `mongoose ^8.5.0` | Selected for schema flexibility accommodating bilingual text structures (`{en, th}`), variable milestone schemas, polymorphic qualification criteria, and nested timeline arrays without heavy SQL relational joins. |
| **AI / Multimodal Extraction** | Google GenAI SDK (`@google/genai`) | `@google/genai ^2.24.0`<br>(Gemini 2.5 Flash / Flash Lite) | Replaced Anthropic Claude on Vertex AI due to enterprise quota gating. Anthropic models on Vertex AI have a default quota of zero and mandate corporate domain verification with sales-assisted approval. In contrast, Google Gemini is accessible out-of-the-box on standard GCP billing accounts without enterprise verification while offering native multimodal PDF document understanding without standalone OCR, sub-second latency, 64k token ceilings, and strict JSON Schema output enforcement. |
| **Archive & Stream Processing** | `fflate` & `fast-xml-parser` | `fflate ^0.8.3`<br>`fast-xml-parser ^5.11.2` | `fflate` enables memory-guarded, in-memory decompression of tender ZIP archives by scanning central directory headers before decompressing, skipping oversized scans. `fast-xml-parser` provides high-performance XML-to-JSON parsing of CGD RSS feeds. |
| **Authentication & Security** | JWT, `bcryptjs`, Google OAuth | `jsonwebtoken ^9.0.2`<br>`bcryptjs ^2.4.3`<br>`google-auth-library ^11.3.1` | Stateless JWT tokens stored in HTTP-only, secure, `SameSite=Lax` cookies prevent XSS exfiltration. Dual authentication support covers email/password and Google OAuth 2.0 with CSRF state verification. |
| **Frontend Framework** | Next.js (App Router) | `next 16.3.0`<br>`react 19.2.8`<br>`react-dom 19.2.8` | Employs Server Components and Server Actions as a Backend-For-Frontend (BFF). Next.js securely holds server cookies, proxies backend API calls with `cache: "no-store"`, and guarantees zero frontend bundle bloat for business logic. |
| **Styling & UI Components** | Tailwind CSS v4, Base UI, shadcn/ui | `tailwindcss ^4`<br>`@base-ui/react ^1.7.0`<br>`lucide-react ^1.31.0`<br>`motion ^13.0.0`<br>`@dnd-kit/core ^6.3.1` | Tokenized CSS variables for robust dark/light theming; Base UI primitives guarantee accessible dialogs and dropdowns; `@dnd-kit` powers drag-and-drop Kanban state management. |
| **Communications** | Nodemailer | `nodemailer ^10.0.15` | Direct SMTP transport for sending bilingual transactional notifications and scheduled digests with resilient error handling and HTML escaping. |

---

## 4. High-Level System Architecture

The following PlantUML component diagram illustrates user entry points, client architecture, backend services, persistence, and external government/AI dependencies.

![System Container Overview](Image/01-system-container-overview.svg)

![Backend and Domain Architecture](Image/01-backend-domain-architecture.svg)

![Ingestion and AI Pipeline](Image/01-ingestion-ai-pipeline.svg)

---

## 5. Component Responsibilities & Bounded Contexts

| Module / Subsystem | Bounded Context | Primary Responsibilities | Architectural Invariants |
| :--- | :--- | :--- | :--- |
| **`backend/src/scraper/egp-rss.ts`** | External Integration / Ingestion | Polls CGD e-GP RSS feed; parses XML; translates CGD codes (`P0`, `15`, `B0`, `D0`, `W0`, etc.); manages daytime/nighttime ingestion operating windows. | Must never crash outside the 17:01–08:29 ICT window; respects upstream 20-item daily limits via day-walking pagination. |
| **`backend/src/scraper/software-filter.ts`** | Domain / Filtering | Zero-cost heuristic rule engine that evaluates announcement titles to determine software relevance. Strips boilerplate procurement terms and filters medical/civil works. | Runs prior to document downloads; returns boolean flag without incurring network or LLM compute costs. |
| **`backend/src/scraper/tor-documents.ts`** | Infrastructure / Stream I/O | Downloads binary assets; unpacks ZIP archives via `fflate` streaming; filters oversized blueprints (>15MB); ranks authoritative tender files (`doc_*` > `annoudoc_*`). | Total memory buffer capped at 15MB per extraction request; enforces strict memory guards on archives up to 256MB. |
| **`backend/src/scraper/extract.ts`** | Infrastructure / AI Services | Communicates with Google Gemini via Vertex AI. Enforces zero temperature, 65,535 token limits, native PDF multimodal parsing, and strict Zod JSON Schema compliance. | Re-runs Thai digit conversion (`toArabicDigitsDeep`) on raw JSON output; validates all AI payloads before database writes. |
| **`backend/src/services/qualification.service.ts`** | Domain / Compliance Engine | Pure functional matching engine. Evaluates company profile fields against qualification criteria; manages real-time status resolution (`passed`, `failed`, `insufficient-data`, `manual-review`). | Completely stateless and pure; accepts `now` parameter for deterministic testing; evaluates certificate validity against Asia/Bangkok midnight boundaries. |
| **`backend/src/domain/qualification-taxonomy.ts`** | Domain / Taxonomy | Defines standardized qualification vocabulary (`registered-capital`, `past-contract`, `certification`, `egp-registered`, etc.) and computes SHA-1 `criteriaFingerprint`. | Dependency-free; keys fingerprint strictly on Thai clause text to prevent churn from English re-translations. |
| **`backend/src/services/tor-publish.service.ts`** | Domain / Workflow | Coordinates promotion of vetted drafts from `tordrafts` into `tors`. Asserts presence of invitation announcements (`D0`) and triggers downstream notifications. | Published collection `tors` is never written directly by untrusted AI scrapers; requires explicit admin publish or automated threshold clearance. |
| **`backend/src/services/match-notification.service.ts`** | Domain / Notifications | Computes newly eligible companies for published TORs; detects deal-breakers, high-budget alerts, and deadline reminders; formats bilingual emails and in-app logs. | Enforces `dedupeKey` uniqueness on notifications to guarantee no duplicate alerts across scraper re-runs. |
| **`backend/src/services/digest.service.ts`** | Domain / Scheduled Jobs | Builds and sends daily and weekly procurement summaries based on user schedule preferences. | Uses `DigestRun` atomic upsert locks to prevent duplicate sends across concurrent workers or cron retries. |
| **`frontend/src/server/services/*`** | Presentation / BFF | Server-side services consuming backend REST endpoints; injects `Authorization: Bearer` headers from Next.js server cookie store; maps data models. | Always uses `cache: "no-store"` to ensure real-time consistency; never exposes backend database credentials or internal secrets to browser clients. |
