## 1. Overview

### 1.1 The problem

Thai public-sector bodies such as the Bangkok Metropolitan Administration announce what they want to buy through the CGD's e-GP system. The requirements, including who is allowed to bid, are in the TOR (ขอบเขตของงาน), a long Thai PDF, often inside a ZIP.

The trouble is that there are a lot of announcements and they are spread across e-GP and the agencies' own websites. A project is also announced several times as it moves along (draft tender, invitation, changes, cancellation, winner), and only a small part of everything published is software work. A contractor has to hunt for the announcements, open the documents, read pages of Thai to find the requirements, and check whether their company qualifies (registered capital, past contracts, ISO certificates and so on). That takes a lot of time, and much of it turns out to be irrelevant.

TOR-Match takes over that hunting, reading and checking: it collects the announcements of each project, extracts the requirements, compares them with the company's profile and sends notifications.

### 1.2 What the system does
- Reads the CGD e-GP RSS feed and keeps a history of the announcements for each project.
- Sends the announcement PDFs to Google Gemini and stores the extracted TOR as a draft.
- Lets an admin review drafts, or publishes them automatically when the model's confidence is high enough.
- Checks each tender's qualification requirements against a company profile.
- Gives bidders a Kanban workspace to track tenders.
- Sends in-app and email notifications (new matches, deadlines, daily/weekly digests).
- Publishes a privacy policy and PDPA notices, with the procedure for a deletion or access request (`/privacy`).

> **Status.** The backend works and has tests for many parts. Three places on the frontend still read mock data: the **dashboard**, the **team members** on a Kanban card, and the **admin subscriptions** page. Everything else, the admin overview included, reads the API. The system has not been checked against real bid results.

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
| Security | `helmet`, `express-rate-limit` | Response headers, and per-IP limits on `/api` and on login. See page 10 |
| Security tooling | Semgrep, OWASP ZAP, gitleaks, `npm audit` | Run in CI, except ZAP which we run by hand |
| Frontend | Next.js 16 (App Router), React 19 | Server Actions act as a backend-for-frontend |
| UI | Tailwind CSS 4, Base UI, shadcn, `@dnd-kit` | Kanban drag and drop |
| Email | Nodemailer | Optional; skipped when `SMTP_HOST` is empty |

We first tried Claude on Vertex AI but switched to Gemini because Vertex gives Claude a zero quota unless the account has a corporate domain and a sales contact.

---

## 3. Architecture

### 3.1 The big picture

TOR-Match is made of three runtime pieces that share one MongoDB database: the Next.js web app, an Express API, and an ingestion command that we run separately.

Users only see the web app. Its pages call the API from the server side (Server Actions and Server Components): Next.js reads the login cookie and attaches the JWT as a Bearer token, so the token stays in an HttpOnly cookie. The API reads and writes MongoDB, talks to Google for sign-in, and sends email through an SMTP server.

The ingestion command is the odd one out. It is not part of the API server. We run it by hand or from a scheduler, and it reads the e-GP feed, calls Gemini and writes straight to MongoDB. The API never calls Gemini.

```mermaid
flowchart LR
    User["Bidder / Admin"] --> Web["Next.js frontend<br/>(Server Actions as BFF)"]
    Web -- "REST + Bearer JWT" --> API["Express API<br/>(Backend Service & Ingest Cron/Worker)"]
    
    API --> DB[("MongoDB Atlas")]
    API -- "Google sign-in" --> Google["Google OAuth"]
    API -- "emails" --> SMTP["SMTP server"]
    
    %% Backend handles ingestion directly
    API -- "Fetch feeds" --> RSS["CGD e-GP RSS feed"]
    API -- "Analyze & Extract" --> Gemini["Gemini on Vertex AI"]
```

### 3.2 Inside the API

The API has the usual layout: a middleware chain, then routes (with the auth middleware), then controllers, then Mongoose models.

Everything under `/api` passes through three things before a route sees it: Helmet sets the response headers, a rate limiter counts the request against the caller's IP, and a guard refuses any body or query whose keys look like MongoDB operators. Doing that once, ahead of the routes, means a controller that forgets to validate something still cannot be handed `{ "$ne": null }`. Page 10 has the details.

Two more things are worth knowing.

- **Qualification matching is a plain function.** Controllers call it every time they return a TOR, instead of reading a stored result, so a profile change shows up straight away.
- **Everything that publishes a TOR goes through one publish service**, which also raises the match notifications. That way the admin's publish button and auto-approve notify in the same way. The digest and deadline-reminder schedulers run inside the API process and reuse the same notification and email code.

```mermaid
flowchart TB
    MW["Helmet, rate limit,<br/>operator guard"] --> Routes["Routes + auth middleware"]
    Routes --> Ctrl["Controllers<br/>(auth, tors, companies, workspace,<br/>notifications, drafts, admin)"]
    Ctrl --> Qual["Qualification engine<br/>(pure function)"]
    Ctrl --> Pub["Publish service"]
    Ctrl --> Cache["TOR list cache<br/>(TOR_CACHE_TTL_MS)"]
    Ctrl --> DB[("MongoDB")]
    Cache --> DB
    Pub --> Notif["Match notification service"]
    Sched["Schedulers<br/>(digest every 15 min, deadlines hourly)"] --> Notif
    Notif --> DB
    Notif --> Mail["Email service (SMTP)"]
```

### 3.3 How an announcement is processed

This is the hardest part to follow from the code, so here is the path one announcement takes. The feed gives us announcements, not projects, so the first step is grouping them by project. After that the cheap checks come first and the paid Gemini call last: titles that don't look like software are skipped, and cancel/award notices only update the status. Tenders and invitations are downloaded, extracted, validated and saved as a draft, and then we decide whether it can be published straight away or needs an admin.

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

_The diagrams are simplified. For the details of each step see page 02 (flows) and page 08 (running the ingestion)._

---

## 4. Main components

| Component | What it does |
| :--- | :--- |
| `scraper/egp-rss.ts` | Fetches and parses the RSS feed. The feed is only served 17:01–08:29 ICT and returns at most 20 items per day, so we query one day at a time. `npm run ingest` and `walk:feed` print a warning when run outside the window but carry on anyway. |
| `scraper/announcement-plan.ts` | Decides what to do for each project. A project is only created from a B0 tender document. Cancel/award notices (D1, W0, W1, W2) only update the status, with no download and no model call. |
| `scraper/software-filter.ts` | Free title check for software-looking projects. By default only those are ingested (`--all` turns this off). It can be wrong. |
| `scraper/tor-documents.ts` | Downloads documents, unpacks ZIPs, ranks the PDFs (`doc_*` before `annoudoc_*`). Up to 15MB of PDFs are sent per request. |
| `scraper/url-guard.ts` | Decides whether a link from the feed may be fetched at all: http(s) only, a host on `SCRAPER_ALLOWED_HOSTS`, and no private or link-local address. Re-checked on every redirect. |
| `scraper/retry.ts` | Retries a failed download or model call before giving up on an announcement. |
| `scraper/extract.ts` | Calls Gemini with the PDF and a JSON Schema (`temperature: 0`), validates the result with Zod, fixes Thai digits and qualification keys. A final check rejects documents totalling more than 20MB, but it never triggers in practice because `tor-documents.ts` has already trimmed the set to 15MB. |
| `services/qualification.service.ts` | `matchCompanyToTor`, a pure function run on every request. `eligible` only uses automated criteria; self-check answers never change it. |
| `services/tor-extraction.service.ts` | One announcement end to end: download, extract, merge, save the draft. Records progress on a `ScrapeJob` as it goes. |
| `services/tor-merge.ts` | Field-level precedence when a later announcement updates a project: only a tender document may change the qualifications, only an invitation may set the deadline, and an admin's `lockedFields` are never overwritten. |
| `services/announcement-lifecycle.service.ts` | Applies a cancel or award notice: status only, no download and no model call. Keeps the last 20 announcement links. |
| `services/tor-publish.service.ts` | Copies a draft into `tors` and raises match notifications. |
| `services/tor-cache.service.ts` | Keeps the published TOR list in memory for `TOR_CACHE_TTL_MS` so a browse request does not reload the whole collection. Cleared whenever a TOR is written. |
| `services/pwned-password.service.ts` | Checks a new password against Have I Been Pwned over the k-anonymity range API. See page 10. |
| `services/password-reset.service.ts`, `password-change.service.ts` | The reset-by-email and change-password flows, including revoking the other sessions afterwards. |
| `services/profile-notification.service.ts` | Alerts raised by a change to the company profile rather than by a new TOR. |
| `middleware/` | `auth` (JWT, idle timeout, absolute session age, `tokenVersion`), `rate-limit`, `reject-operators`, `error`. |
| `utils/security-logger.ts` | One place every security event goes through, so the format and the redaction rules are the same everywhere. |
| `services/match-notification`, `deadline-reminder`, `digest` | Notifications. Deadline reminders (hourly) and digests (every 15 minutes) run inside the API process. |
| `frontend/src/actions`, `server/services` | Server-side code that calls the API with the user's token. |
