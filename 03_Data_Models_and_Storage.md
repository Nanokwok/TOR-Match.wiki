## 1. Storage Strategy & Technical Rationale

TOR-Match utilizes **MongoDB Atlas** managed by the **Mongoose ODM** as its primary persistence engine. The data workload is characterized by deeply nested, semi-structured, bilingual government documents, evolving qualification schemas, and distributed state tracking.

### 1.1 Why MongoDB Fits the Workload Over Relational SQL
1. **Bilingual Nested Data Structures:** Every user-facing domain attribute (`title`, `department`, `summary`, `deliverables`, `requirement`, `torCriteria`) contains dual localized representations (`{ en: string, th: string }`). In an RDBMS, this would require complex joined translation tables or rigid JSONB columns that complicate indexing and query readability. In MongoDB, subdocument schemas (`localizedTextSchema`, `localizedListSchema`) allow direct inline modeling and seamless text-matching across both languages simultaneously.
2. **Polymorphic Qualification Criteria:** Qualification clauses range across financial thresholds, multi-certificate unions/intersections, vendor statuses, and subjective manual statements. Storing polymorphic validation structures (`RegisteredCapitalCriteria`, `PastContractCriteria`, `CertificationCriteria`) within a single collection is native to MongoDB's BSON document model without the need for complex Single Table Inheritance (STI) or awkward multi-table joins.
3. **Staging vs. Live Separation Without Structural Drift:** Staging drafts (`TorDraft`) and published announcements (`Tor`) share identical content fields (`torContentFields`), while drafts append audit metadata (`aiConfidence`, `reviewStatus`, `lockedFields`, `sourceJobId`). MongoDB allows sharing identical schema definitions programmatically while preserving complete collection isolation.
4. **Atomic Document-Level Distributed Locks:** Features like `DigestRun` leverage MongoDB's compound unique indexes to achieve zero-overhead distributed idempotency locking without needing external Redis instances.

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
        string dedupeKey UK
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
| `department.en` / `.th` | `String` | `required: true` | Publishing government agency. Index on `department.en: 1` powers browse filters. |
| `budgetBaht` | `Number` | `required: true` | Total procurement allocation in THB. Evaluated in project scale classification. |
| `status` | `String` | Enum, `index: true`, default: `"open"` | Procurement status (`draft`, `open`, `closing-soon`, `closed`, `awarded`, `cancelled`, etc.). |
| `softwareRelated` | `Boolean` | `index: true`, default: `false` | Pre-screening classification flag indicating IT relevance. Filterable on the browse catalog. |
| `techTags` | `[String]` | `index: true`, default: `[]` | Technology keywords extracted from TOR text (e.g. `React`, `Oracle`, `CCTV`). |
| `qualificationRequirements` | `[Subdoc]` | Default: `[]` | Array of qualification requirements containing `key`, localized `requirement`, `torCriteria`, and validated `criteria` JSON objects. |
| `lockedFields` *(TorDraft only)* | `[String]` | Default: `[]` | Array of field paths manually edited by an administrator in `/admin/tor-review`. Prevents subsequent scraper re-extractions from overwriting human corrections. |
| `medianPriceSource` *(TorDraft only)* | `String` | Default: `""` | Identifies the authoritative origin of the median price (e.g. `"15"` from form บก.06). Prevents tender prose estimates from overruling official figures. |
| `aiConfidence` *(TorDraft only)* | `Number` | Min: `0`, Max: `100`, default: `0` | Model self-reported extraction confidence score evaluated against `autoApproveThreshold`. |

**Indexes:**
- `{ announcementNo: 1 }` (Unique on both collections)
- `{ "department.en": 1 }` (Tor)
- `{ status: 1 }` (Tor)
- `{ softwareRelated: 1 }` (Tor)
- `{ techTags: 1 }` (Tor)
- `{ reviewStatus: 1 }` (TorDraft)

### 3.2 `QualificationSelfCheck` Collection
Maintains bidder self-declarations for manual requirements or profile gaps.

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `companyId` | `ObjectId` | `required: true, ref: "Company"` | Owning company profile. |
| `torId` | `ObjectId` | `required: true, ref: "Tor"` | Evaluated TOR project. |
| `entries.requirementId` | `String` | `required: true` | Distinct clause identifier within the TOR. |
| `entries.answer` | `Boolean` | `required: true` | Bidder declaration (`true` = compliant, `false` = non-compliant). |
| `entries.criteriaFingerprint` | `String` | `required: true` | 16-character SHA-1 hash of `(key, criteria, thaiText)`. Tested on every read to detect criteria mutations. |

**Compound Index:**
- `{ companyId: 1, torId: 1 }` (`unique: true`) — Guarantees exactly one self-check document per company per announcement.

### 3.3 `DigestRun` (Distributed Idempotency Lock)
Prevents duplicate email transmissions when multiple workers or scheduled tasks run.

| Field Name | Type | Constraints | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `userId` | `ObjectId` | `required: true, ref: "User"` | Recipient user account. |
| `kind` | `String` | Enum: `["daily", "weekly"]` | Digest frequency type. |
| `periodKey` | `String` | Format: `YYYY-MM-DD` | Unique date slice representing the scheduled delivery slot. |

**Compound Index:**
- `{ userId: 1, kind: 1, periodKey: 1 }` (`unique: true`) — Distributed atomic locking token; duplicates throw MongoDB E11000 error.

### 3.4 `WorkspaceCard` Collection
Persists personal and collaborative Kanban board states.

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `ownerId` | `ObjectId` | `required: true, ref: "User", index: true` | User owning the workspace board. |
| `torId` | `ObjectId` | `required: true, ref: "Tor"` | Bookmarked or tracked procurement project. |
| `column` | `String` | Enum: `["bookmark", "todo", "in-progress", "done"]`, default: `"bookmark"` | Active Kanban column lane. |
| `priority` | `String` | Enum: `["HIGH", "MEDIUM", "LOW"]`, default: `"MEDIUM"` | User-assigned tracking urgency. |
| `checklist` | `[Subdoc]` | Default: `[]` | Embedded array of `{ _id: true, label: string, completed: boolean }`. |

**Compound Index:**
- `{ ownerId: 1, torId: 1 }` (`unique: true`) — Precludes duplicate cards for the same project in a user's workspace.

### 3.5 `ScrapeJob` Collection
Audit logging collection tracking extraction runs for admin observability.

| Field Name | Type | Constraints & Defaults | Description & Domain Role |
| :--- | :--- | :--- | :--- |
| `documentSource` | `String` | `required: true` | Announcement number or source file identifier. |
| `sourceUrl` | `String` | Default: `""` | Target announcement URL. |
| `stage` | `String` | Enum: `["scrape", "ocr", "parse", "index"]`, default: `"scrape"` | Active execution phase of the ingestion job. |
| `status` | `String` | Enum: `["running", "success", "failure", "skipped"]`, default: `"running"`, index: true | Current outcome of the extraction attempt. |
| `pages` | `Number` | Default: `0` | Number of document pages processed. |
| `attempts` | `Number` | Default: `1` | Retry count for network or extraction attempts. |
| `errorMessage` | `String` | Default: `""` | Error traceback or failure description if failed. |
| `draftId` | `ObjectId` | `ref: "TorDraft"`, default: `null` | Associated draft created or updated by this job. |
| `finishedAt` | `Date` | Default: `null` | Completion timestamp. |

---

## 4. Data Lifecycle, Migrations & Integrity Strategy

### 4.1 Schema Evolution Without Relational Downtime
The platform avoids heavyweight schema migration tooling in favor of **defensive code-level schema evolution** coupled with dedicated, idempotent backfill CLI scripts:
- **Defaulted Field Accessors:** When new schema fields are introduced (e.g., `softwareRelated`, `qualificationRequirements.key`), Mongoose models provide fallback defaults.
- **Backfill CLI Scripts:** As business logic evolved, targeted administrative scripts were created to backfill existing documents:
  - `npm run backfill:announcements` — Migrates legacy single-document TORs into the multi-announcement link history array (`announcements`).
  - `npm run backfill:keys` — Maps free-text qualification criteria to the unified `QUALIFICATION_KEYS` taxonomy.
  - `npm run backfill:software` — Applies the software heuristic filter retroactively across historical procurement projects.
  - `npm run normalize:digits` — Converts legacy documents containing Thai numerals (๐–๙) into standard Arabic digits (0–9).

### 4.2 Seed Data Management & Production Safety
- **Seed Script (`seed-tors.ts`):** Populates representative development and testing datasets from `tors.seed.json`.
- **Identity Preservation:** Seeding matches documents by `announcementNo` and performs updates without using destructive drops, preventing foreign key breakage across user workspace cards and saved self-checks.
- **Admin Seeding (`ensure-admin.ts`):** Automatically initializes administrative credentials from environment configuration (`ADMIN_EMAIL`, `ADMIN_PASSWORD`) using idempotent `findOneAndUpdate` with bcrypt hashing.
