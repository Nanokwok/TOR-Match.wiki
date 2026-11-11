## 1. Storage Strategy & Technical Rationale

TOR-Match utilizes **MongoDB Atlas** managed by the **Mongoose ODM** as its primary persistence engine. The data consists of nested, bilingual TOR documents and qualification schemas that changed during development.

### 1.1 Why MongoDB Fits the Workload Over Relational SQL
1. **Bilingual Nested Data Structures:** The main user-facing attributes (`title`, `department`, `localOffice`, `summary`, `deliverables`, `requirement`, `torCriteria`) hold `{ en, th }` pairs through `localizedTextSchema` / `localizedListSchema`, and the keyword search matches both languages.
2. **Polymorphic Qualification Criteria:** Qualification clauses range across financial thresholds, multi-certificate unions/intersections, vendor statuses, and subjective manual statements. Each requirement embeds a `criteria` object whose shape depends on its `type`; it is stored as `Mixed` and validated against `qualificationCriteriaSchema` (Zod) on write.
3. **Staging vs. Live Separation:** Drafts (`TorDraft`) and published TORs (`Tor`) share one field definition (`torContentFields`), and drafts add review metadata (`aiConfidence`, `reviewStatus`, `lockedFields`, `sourceJobId`, `publishedTorId`, ...). They are separate collections, so a query on `tors` cannot return an unreviewed draft.
4. **Unique-Index Locks:** `DigestRun` uses a compound unique index as a simple once-per-period lock (a duplicate insert fails with E11000), so no separate lock service is needed for digests.

---

## 2. Entity Relationship (ER) Diagram

The following diagram illustrates the primary collections, embedded subdocuments, and relational foreign key references across the system.

```mermaid
erDiagram
    User ||--o| Company : "owns"
    User ||--o{ WorkspaceCard : "tracks"
    User ||--o{ Notification : "receives"
    User ||--o| NotificationSettings : "configures"
    User ||--o{ DigestRun : "locks scheduled email"

    Company ||--o{ QualificationSelfCheck : "submits"

    Tor ||--o{ WorkspaceCard : "pinned to"
    Tor ||--o{ QualificationSelfCheck : "evaluated against"
    Tor ||--o{ Notification : "referenced in"
    TorDraft ||--o| Tor : "promotes to"

    ScrapeJob ||--o{ TorDraft : "generates"

    User {
        ObjectId id PK
        string email UK
        string googleId
        string name
        string role
        ObjectId companyId FK
    }

    Company {
        ObjectId id PK
        ObjectId ownerId FK
        string companyNameThai
        string taxId
        string companySize
        string egpStatus
    }

    Tor {
        ObjectId id PK
        string announcementNo UK
        number budgetBaht
        string status
        string projectScale
        boolean softwareRelated
    }

    TorDraft {
        ObjectId id PK
        string announcementNo UK
        string reviewStatus
        number aiConfidence
        ObjectId sourceJobId FK
        ObjectId publishedTorId FK
    }

    WorkspaceCard {
        ObjectId id PK
        ObjectId ownerId FK
        ObjectId torId FK
        string column
        string priority
    }

    QualificationSelfCheck {
        ObjectId id PK
        ObjectId companyId FK
        ObjectId torId FK
    }

    Notification {
        ObjectId id PK
        ObjectId userId FK
        ObjectId torId FK
        string dedupeKey
        string category
        boolean isRead
    }

    NotificationSettings {
        ObjectId id PK
        ObjectId userId FK
        boolean emailEnabled
        boolean inAppEnabled
    }

    DigestRun {
        ObjectId id PK
        ObjectId userId FK
        string kind
        string periodKey
    }

    ScrapeJob {
        ObjectId id PK
        ObjectId draftId FK
        string stage
        string status
    }

    SystemSettings {
        ObjectId id PK
        string singletonKey UK
        boolean autoApproveEnabled
        number autoApproveThreshold
    }
```

---

## 3. Schema Details & Performance Indexing

### 3.1 `Tor` & `TorDraft` Collections
The shared fields (`torContentFields`) represent the core procurement intelligence. `TorDraft` extends this definition with review and lifecycle tracking fields.

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `announcementNo` | `String` | `required: true, unique: true` | Official government project identifier (เลขที่โครงการ). Acts as the natural business key across feeds and seed data. |
| `department.en` / `.th` | `String` | `required: true` | Publishing government agency. The `department.en` index (Tor only) supports the browse department filter. |
| `budgetBaht` | `Number` | `required: true` | Total budget in THB; used by the budget filter, sorting and the high-budget alert. (`projectScale` is a separate field extracted by the model.) |
| `status` | `String` | Enum, `index: true`, default: `"open"` | One of `draft`, `open`, `closing-soon`, `closed`, `awarded`, `cancelled`, `changed`, `winner-cancelled`, `winner-revised`. Set from the announcement type rather than by the model (the extraction schema has no status), and moved along when a deadline passes (`deadline-status.service.ts`); an admin can also edit it in the review form. |
| `softwareRelated` | `Boolean` | `index: true`, default: `false` | Result of the title heuristic (`software-filter.ts`), stored as a label. Filterable on the browse catalog (`softwareOnly`). |
| `techTags` | `[String]` | `index: true`, default: `[]` | Technology keywords extracted from TOR text (e.g. `React`, `Oracle`, `CCTV`). |
| `announcements` | `[Subdoc]` | Default: `[]` | History of announcements published for the project: `announceType` (P0, 15, B0, D0, D1, D2, W0, W1, W2), label, `url`, `publishedDate`, `title`, `seenAt`. The published copy keeps the last 20. |
| `financials` | `Subdoc` | `required: true` | `totalBudgetBaht`, `medianPriceBaht`, `method`, and payment `milestones`. |
| `localOffice`, `deadline`, `announcementDate`, `durationDays`, `method`, `sourceUrl`, `source`, `listTags` | various | see `tor-fields.schema.ts` | `deadline` and `announcementDate` are stored as strings (ISO-8601 with `+07:00` as requested from the model). |
| `qualificationRequirements` | `[Subdoc]` | Default: `[]` | Array of `{ id, key, requirement, torCriteria, autoCheckable, criteria }`; `criteria` is validated against `qualificationCriteriaSchema`. |
| `lockedFields` *(TorDraft only)* | `[String]` | Default: `[]` | Field names that a re-extraction must not overwrite (`tor-merge.ts` deletes them from the update). **Nothing currently writes to this array**, including the admin review save (`PUT /api/tor-drafts/:id`), so in practice it stays empty. |
| `medianPriceSource` *(TorDraft only)* | `String` | Default: `""` | Which announcement the stored median price came from (`"15"` = the official ราคากลาง notice, which later extractions may not overrule — see `tor-merge.ts`). Also `medianPriceApprovedDate`. |
| `pdfUrl`, `invitationUrl`, `detailUrl`, `publishedTorId`, `publishedAt`, `sourceJobId` *(TorDraft only)* | various | defaults empty/null | Document links read by the extraction, the website page for the project (when found), and the link to the published `Tor`. |
| `aiConfidence` *(TorDraft only)* | `Number` | Min: `0`, Max: `100`, default: `0` | The model's self-reported confidence, compared with `autoApproveThreshold` after each extraction. A triage signal, not a measured accuracy. |

**Indexes:**
- `{ announcementNo: 1 }` (unique, both collections)
- `{ status: 1 }`, `{ softwareRelated: 1 }`, `{ techTags: 1 }` (declared in the shared field definition, so present on both collections)
- `{ "department.en": 1 }` (Tor only)
- `{ reviewStatus: 1 }` (TorDraft only)

### 3.2 `QualificationSelfCheck` Collection
Maintains bidder self-declarations for manual requirements or profile gaps.

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `companyId` | `ObjectId` | `required: true, ref: "Company"` | Owning company profile. |
| `torId` | `ObjectId` | `required: true, ref: "Tor"` | Evaluated TOR project. |
| `entries.requirementId` | `String` | `required: true` | Distinct clause identifier within the TOR. |
| `entries.answer` | `Boolean` | `required: true` | Bidder declaration (`true` = compliant, `false` = non-compliant). |
| `entries.key` | `String` | enum of `QUALIFICATION_KEYS`, default `"manual"` | Copied from the requirement so an answer stays readable after a re-scrape. |
| `entries.criteriaFingerprint` | `String` | `required: true` | First 16 hex characters of SHA-1 over `key::stableStringify(criteria)::thaiClause.trim()`. Computed by the server (never accepted from the client) and compared on every read; a mismatch marks the answer stale and it is ignored. |
| `entries.note`, `entries.answeredAt` | `String`, `Date` | note defaults `""` | Optional note (max 2000 chars on write) and answer time. |

**Compound Index:**
- `{ companyId: 1, torId: 1 }` (`unique: true`) — Guarantees exactly one self-check document per company per announcement.

### 3.3 `DigestRun` (Once-per-Period Lock)
Used to avoid sending the same digest twice when the scheduler ticks repeatedly or more than one API instance is running (the row is created before sending, and a duplicate-key error means the slot was already claimed).

| Field Name | Type | Constraints | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `userId` | `ObjectId` | `required: true, ref: "User"` | Recipient user account. |
| `kind` | `String` | Enum: `["daily", "weekly"]` | Digest frequency type. |
| `periodKey` | `String` | Format: `daily:YYYY-MM-DD` or `weekly:YYYY-MM-DD` | The delivery slot for that kind (date taken in Bangkok time by `digest-schedule.ts`). |

**Compound Index:**
- `{ userId: 1, kind: 1, periodKey: 1 }` (`unique: true`) — `digest.service.ts` creates the row before sending; a duplicate-key error means another tick already claimed that slot. If sending fails, the row is deleted again so a later tick can retry.

### 3.4 `WorkspaceCard` Collection
Persists each user's Kanban board (one card per tracked TOR).

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `ownerId` | `ObjectId` | `required: true, ref: "User", index: true` | User owning the workspace board. |
| `torId` | `ObjectId` | `required: true, ref: "Tor"` | Bookmarked or tracked procurement project. |
| `column` | `String` | Enum: `["bookmark", "todo", "in-progress", "done"]`, default: `"bookmark"` | Active Kanban column lane. |
| `priority` | `String` | Enum: `["HIGH", "MEDIUM", "LOW"]`, default: `"MEDIUM"` | User-assigned tracking urgency. |
| `assigneeIds` | `[ObjectId]` | Default: `[]` | User ids assigned to the card. Settable through `PATCH /api/workspace/cards/:id` (not validated against real users) and counted in the digest email; the frontend board's team members still come from mock data. |
| `checklist` | `[Subdoc]` | Default: `[]` | Embedded array of `{ _id: true, label: string, completed: boolean }`. |

**Compound Index:**
- `{ ownerId: 1, torId: 1 }` (`unique: true`) — Precludes duplicate cards for the same project in a user's workspace.

### 3.5 `ScrapeJob` Collection
Log of extraction runs, created by `services/tor-extraction.service.ts`. No screen in this repository reads it yet.

> **Known issue:** the failure path calls `job.set({ status: "failure", message })`, but the schema field is `errorMessage`, so with Mongoose's strict mode the message is not stored.

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `documentSource` | `String` | `required: true` | Announcement number or source file identifier. |
| `sourceUrl` | `String` | Default: `""` | Target announcement URL. |
| `stage` | `String` | Enum: `["scrape", "ocr", "parse", "index"]`, default: `"scrape"` | Phase label. `"ocr"` is never produced (Gemini reads PDFs directly); it is kept so the UI's stage map stays valid. |
| `status` | `String` | Enum: `["running", "success", "failure", "skipped"]`, default: `"running"`, index: true | Current outcome of the extraction attempt. |
| `pages` | `Number` | Default: `0` | Set to the number of documents (PDFs) sent to the model, not the number of pages. |
| `attempts` | `Number` | Default: `1` | Declared in the schema; the extraction service does not update it. |
| `errorMessage` | `String` | Default: `""` | Intended for the failure message, but never written (see the known issue above). |
| `draftId` | `ObjectId` | `ref: "TorDraft"`, default: `null` | Declared in the schema; the extraction service does not set it (the link from a draft to its job is `TorDraft.sourceJobId`). |
| `finishedAt` | `Date` | Default: `null` | Declared in the schema; not set by the extraction service. |

---

## 4. Data Lifecycle, Migrations & Integrity Strategy

### 4.1 Schema Evolution Without a Migration Tool
There is no migration framework. New fields are added with Mongoose defaults, and one-off CLI scripts (`backend/src/scraper/run-*.ts`, exposed as `npm run` scripts) bring existing documents forward. Most accept `--dry-run`:

| Script | Purpose |
| :--- | :--- |
| `npm run ingest` | Read the e-GP RSS feed and create/update drafts (`--days`, `--offset`, `--dry-run`, `--all`, `--force`, `--types`). |
| `npm run walk:feed` | Probe how far back the feed serves, one day at a time. |
| `npm run publish:approved` | Publish auto-approved drafts that never reached `tors`. |
| `npm run reextract` | Re-run extraction on documents already on file. |
| `npm run backfill:announcements` | Build the `announcements` history for drafts stored before it existed from `pdfUrl`/`invitationUrl`; legacy BMA-scraper links are reported (`--prune-legacy` deletes them). |
| `npm run backfill:keys` | Give stored qualification rows a shared `key` and a machine-checkable `criteria` where it can be recovered from the stored Thai text. |
| `npm run backfill:links` | Resolve each stored TOR's website page (`detailUrl`). |
| `npm run backfill:software` | Set the `softwareRelated` label on stored projects with the title heuristic. |
| `npm run normalize:digits` | Convert Thai numerals in stored documents to Arabic digits. |
| `npm run refresh:status` | Ask the BMA site what became of projects already stored. |
| `npm run age:status` | Close TORs whose deadline has passed (the ingest also runs this at the end). |
| `npm run prune`, `npm run unpublish:pending` | Remove invitation-only projects; take back TORs published before their invitation existed. |
| `npm run report:announcements` | Read-only count of stored announcements by type. |
| `npm run notify:digests`, `npm run notify:deadlines`, `npm run email:test` | Run digests or deadline reminders by hand, or send a test email. |

### 4.2 Seed Data & Admin Bootstrap
- **`npm run seed`** (`seed-tors.ts`) upserts the fixture TORs from `tors.seed.json` by `announcementNo`. It does not delete anything by default; `--fresh` explicitly deletes all TORs first.
- **`npm run seed:admin`** (`seed/ensure-admin.ts`, logic in `services/ensure-admin.ts`) creates or updates an admin user from `ADMIN_EMAIL`, `ADMIN_PASSWORD` and optional `ADMIN_NAME` (bcrypt-hashed), or promotes an existing user with `-- --promote <email>`. Re-running it with the same values changes nothing.
