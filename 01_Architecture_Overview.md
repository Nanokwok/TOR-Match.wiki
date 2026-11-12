## 1. Overview

### 1.1 The problem
Public-sector procurement in Thailand (for example the Bangkok Metropolitan Administration) is announced through the CGD e-GP system. A tender's requirements are in a TOR (ขอบเขตของงาน), usually a long Thai PDF, often inside a ZIP with other attachments. A contractor has to read it to find out whether their company qualifies (registered capital, past contracts, ISO certificates and so on).

TOR-Match tries to make that easier. This is our understanding of the problem; we have not measured how much time it saves.

### 1.2 What the system does
- Reads the CGD e-GP RSS feed and keeps a history of the announcements for each project.
- Sends the announcement PDFs to Google Gemini and stores the extracted TOR as a draft.
- Lets an admin review drafts, or publishes them automatically when the model's confidence is high enough.
- Checks each tender's qualification requirements against a company profile.
- Gives bidders a Kanban workspace to track tenders.
- Sends in-app and email notifications (new matches, deadlines, daily/weekly digests).

> **Status.** The backend is working and has tests for many parts. Some frontend pages (admin overview, dashboard, admin settings defaults) still use mock data. The system has not been checked against real bid results.

### 1.3 Non-goals
- It does not submit bids to e-GP. It is an analysis and tracking tool.
- It does not guarantee a bid will be accepted. The qualification check only covers what a company profile can answer.
- It has no OCR pipeline of its own. Gemini reads the PDFs directly.

---

## 2. Tech stack

| Part | Technology | Notes |
| :--- | :--- | :--- |
| Repo | npm workspaces | `frontend` and `backend` in one repo with one lockfile |
| Backend | Node.js, Express 4, TypeScript, Zod | CI runs on Node 22 |
| Database | MongoDB Atlas, Mongoose 8 | Good fit for the nested `{ en, th }` documents |
| AI | `@google/genai` (Gemini on Vertex AI) | Reads PDFs directly, so no OCR step. Model name comes from `EXTRACTION_MODEL` |
| Files / feed | `fflate`, `fast-xml-parser` | ZIP unpacking in memory, RSS parsing |
| Auth | JWT, `bcryptjs`, `google-auth-library` | Email/password and Google sign-in |
| Frontend | Next.js 16 (App Router), React 19 | Server Actions act as a backend-for-frontend |
| UI | Tailwind CSS 4, Base UI, shadcn, `@dnd-kit` | Kanban drag and drop |
| Email | Nodemailer | Optional; skipped when `SMTP_HOST` is empty |

We first tried Claude on Vertex AI but switched to Gemini because Vertex gives Claude a zero quota unless the account has a corporate domain and a sales contact.

---

## 3. Architecture

```mermaid
flowchart LR
    User["Bidder / Admin"] --> Web["Next.js frontend<br/>(Server Actions as BFF)"]
    Web -- "REST + Bearer JWT" --> API["Express API"]
    API --> DB[("MongoDB Atlas")]
    API -- "Google sign-in" --> Google["Google OAuth"]
    API -- "emails" --> SMTP["SMTP server"]
    CLI["npm run ingest<br/>(separate command)"] --> RSS["CGD e-GP RSS feed"]
    CLI --> Gemini["Gemini on Vertex AI"]
    CLI --> DB
```

```mermaid
flowchart TB
    Routes["Routes + auth middleware"] --> Ctrl["Controllers<br/>(auth, tors, companies, workspace,<br/>notifications, drafts, admin)"]
    Ctrl --> Qual["Qualification engine<br/>(pure function)"]
    Ctrl --> Pub["Publish service"]
    Ctrl --> DB[("MongoDB")]
    Pub --> Notif["Match notification service"]
    Sched["Schedulers<br/>(digest every 15 min, deadlines hourly)"] --> Notif
    Notif --> DB
    Notif --> Mail["Email service (SMTP)"]
```

```mermaid
flowchart TD
    A["Read RSS feed<br/>(only served 17:01-08:29 ICT)"] --> B["Group announcements by project"]
    B --> C{"Title looks like software?<br/>(skipped by default if not)"}
    C -- no --> X["Skip"]
    C -- yes --> D{"New announcement type"}
    D -- "Cancel / award<br/>D1, W0, W1, W2" --> E["Update status only"]
    D -- "Tender / invitation<br/>B0, D0, D2" --> F["Download and unpack ZIP / PDF"]
    F --> G["Gemini extracts the TOR<br/>(plus deadline and median price)"]
    G --> H["Validate and clean up"]
    H --> I["Save as TorDraft"]
    I --> J{"Auto-approve on and<br/>confidence over threshold?"}
    J -- no --> K["need-review: admin publishes"]
    J -- yes --> L{"Has D0 or D2?"}
    L -- yes --> M["Publish to tors and notify"]
    L -- no --> N["Wait, auto-approved but unpublished"]
```

_The diagrams are simplified. Ingestion is a separate command (`npm run ingest`) that reuses the backend code; it is not part of the API server._

---

## 4. Main components

| Component | What it does |
| :--- | :--- |
| `scraper/egp-rss.ts` | Fetches and parses the RSS feed. The feed is only served 17:01–08:29 ICT and returns at most 20 items per day, so we query one day at a time. `npm run ingest` and `walk:feed` print a warning when run outside the window but carry on anyway. |
| `scraper/announcement-plan.ts` | Decides what to do for each project. A project is only created from a B0 tender document. Cancel/award notices (D1, W0, W1, W2) only update the status, with no download and no model call. |
| `scraper/software-filter.ts` | Free title check for software-looking projects. By default only those are ingested (`--all` turns this off). It can be wrong. |
| `scraper/tor-documents.ts` | Downloads documents, unpacks ZIPs, ranks the PDFs (`doc_*` before `annoudoc_*`). Up to 15MB of PDFs are sent per request. |
| `scraper/extract.ts` | Calls Gemini with the PDF and a JSON Schema (`temperature: 0`), validates the result with Zod, fixes Thai digits and qualification keys. A final check rejects documents totalling more than 20MB, but it never triggers in practice because `tor-documents.ts` has already trimmed the set to 15MB. |
| `services/qualification.service.ts` | `matchCompanyToTor`, a pure function run on every request. `eligible` only uses automated criteria; self-check answers never change it. |
| `services/tor-publish.service.ts` | Copies a draft into `tors` and raises match notifications. |
| `services/match-notification`, `deadline-reminder`, `digest` | Notifications. Deadline reminders (hourly) and digests (every 15 minutes) run inside the API process. |
| `frontend/src/actions`, `server/services` | Server-side code that calls the API with the user's token. |

---

## 5. Running it

- **API:** `backend/src/index.ts` connects to MongoDB, serves `/api`, and starts the reminder and digest schedulers (turn off with `DEADLINE_REMINDERS_ENABLED=false` / `DIGESTS_ENABLED=false`).
- **Ingestion:** `npm run ingest` by hand or from a scheduler. `backend/scripts/ingest-cron.ps1` is a Windows Task Scheduler wrapper. It passes no flags.
- **Admin pages:** use a separate session cookie (`tm_admin_session`, 30 minutes of inactivity) next to the normal login. The backend still checks `role: "admin"`.
- **Config:** see `backend/.env.example` and `frontend/.env.example`.

---

## 6. Known limitations

- `EXTRACTION_MODEL` defaults to `claude-opus-5` in `env.ts` and `.env.example`. It must be set to a Gemini model before extraction works.
- Field locking is not finished. `tor-merge.ts` skips fields in `TorDraft.lockedFields`, but nothing adds fields to it when an admin edits a draft.
- Several admin settings (`scraperEnabled`, `maintenanceMode`, ...) are stored but nothing in the backend reads them. Only the auto-approve settings and `supportEmail` have an effect.
- Notification de-duplication checks `dedupeKey` before inserting; the index is not unique.
- Parts of the frontend still use mock data.
- `aiConfidence` is the model's own score, not a measured accuracy.
