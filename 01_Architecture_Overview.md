## 1. Overview

### 1.1 The problem

In Thailand, public-sector bodies such as the Bangkok Metropolitan Administration (BMA) buy work through the CGD's e-GP system. What a bidder has to deliver, and who is allowed to bid, is written in the TOR (ขอบเขตของงาน): usually a long Thai PDF, often inside a ZIP together with other attachments. Before spending time on a bid, a contractor has to read it and check whether their company qualifies: registered capital, past contracts, ISO certificates and so on.

The hard part is that a project does not come as one document. It is announced several times as it moves along: a plan (P0), the median price (15), a draft tender (B0), the invitation to bid (D0), changes (D2), a cancellation (D1) or the winner (W0). Each announcement holds different things. The qualifications are in the B0 tender document, while the closing date is only in the D0 invitation, which just refers back to the tender for the requirements. The feed we read only links to the files, not to a page for the project, so these pieces are separate files that someone has to find and put together. The feed is also only served between 17:01 and 08:29 ICT and returns at most 20 items per day per query, which makes it awkward to check by hand.

So a contractor has to find all the announcements of a project, open the right documents, pull out the requirements, compare them with their own company, and keep watching for changes, a cancellation or an approaching deadline. Missing one requirement could mean wasted effort on a bid.

TOR-Match tries to take over that work. It collects the announcements of each project in one place, extracts the requirements from the documents, compares them with the company's profile, and notifies the bidder when something changes. This is our own reading of the problem; we have not measured how often requirements get missed or how much time the tool saves.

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

### 3.1 The big picture

TOR-Match is made of three runtime pieces that share one MongoDB database: the Next.js web app, an Express API, and an ingestion command that we run separately.

Users only see the web app. Its pages call the API from the server side (Server Actions and Server Components): Next.js reads the login cookie and attaches the JWT as a Bearer token, so the token stays in an HttpOnly cookie. The API reads and writes MongoDB, talks to Google for sign-in, and sends email through an SMTP server.

The ingestion command is the odd one out. It is not part of the API server. We run it by hand or from a scheduler, and it reads the e-GP feed, calls Gemini and writes straight to MongoDB. The API never calls Gemini.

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

### 3.2 Inside the API

The API has the usual layout: routes (with the auth middleware), then controllers, then Mongoose models. Two things are worth knowing.

- **Qualification matching is a plain function.** Controllers call it every time they return a TOR, instead of reading a stored result, so a profile change shows up straight away.
- **Everything that publishes a TOR goes through one publish service**, which also raises the match notifications. That way the admin's publish button and auto-approve notify in the same way. The digest and deadline-reminder schedulers run inside the API process and reuse the same notification and email code.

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
| `scraper/extract.ts` | Calls Gemini with the PDF and a JSON Schema (`temperature: 0`), validates the result with Zod, fixes Thai digits and qualification keys. A final check rejects documents totalling more than 20MB, but it never triggers in practice because `tor-documents.ts` has already trimmed the set to 15MB. |
| `services/qualification.service.ts` | `matchCompanyToTor`, a pure function run on every request. `eligible` only uses automated criteria; self-check answers never change it. |
| `services/tor-publish.service.ts` | Copies a draft into `tors` and raises match notifications. |
| `services/match-notification`, `deadline-reminder`, `digest` | Notifications. Deadline reminders (hourly) and digests (every 15 minutes) run inside the API process. |
| `frontend/src/actions`, `server/services` | Server-side code that calls the API with the user's token. |
