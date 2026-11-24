## 1. Storage

We use MongoDB Atlas with Mongoose. The data is nested and bilingual (`{ en, th }`), and each qualification requirement has a `criteria` object whose shape depends on its type, so documents fit better than tables here.

Unreviewed drafts (`tordrafts`) and published TORs (`tors`) are separate collections, so a query on `tors` can never return a draft.

---

## 2. ER diagram

```mermaid
erDiagram
    User ||--o| Company : "owns"
    User ||--o{ WorkspaceCard : "tracks"
    User ||--o{ Notification : "receives"
    User ||--o| NotificationSettings : "configures"
    User ||--o{ DigestRun : "locks scheduled email"
    User ||--o{ PasswordResetToken : "requests"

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
        number tokenVersion
        ObjectId companyId FK
    }

    PasswordResetToken {
        ObjectId id PK
        ObjectId userId FK
        string tokenHash UK
        date expiresAt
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
        string sourceUrl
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

## 3. Collections

### 3.1 `Tor` and `TorDraft`
Both use the same fields (`torContentFields`). `TorDraft` adds review fields.

| Field | Notes |
| :--- | :--- |
| `announcementNo` | Project number, unique in both collections |
| `title`, `department`, `localOffice`, `summary` | `{ en, th }` pairs |
| `budgetBaht`, `financials` | Budget, median price, payment milestones |
| `status` | `draft`, `open`, `closing-soon`, `closed`, `awarded`, `cancelled`, `changed`, `winner-cancelled`, `winner-revised`. Set from the announcement type and moved along when a deadline passes (`deadline-status.service.ts`). |
| `deadline`, `announcementDate` | Stored as strings (`YYYY-MM-DDTHH:mm:ss+07:00`); can be empty |
| `sourceUrl` | Where "ดูหน้าต้นฉบับ" sends the user: the agency's own project page when `bma-detail-link.ts` found one, otherwise the invitation or the document link from the feed. Can be empty. |
| `softwareRelated` | Result of the title check, kept as a label |
| `techTags`, `listTags` | Keywords |
| `announcements` | History of announcement links (type, url, date). The published copy keeps the last 20. |
| `qualificationRequirements` | `{ id, key, requirement, torCriteria, autoCheckable, criteria }` |

Draft-only fields: `reviewStatus` (`need-review`, `auto-approved`, `approved`), `aiConfidence` (0-100, the model's own score), `pdfUrl`, `invitationUrl`, `detailUrl`, `medianPriceSource`, `sourceJobId`, `publishedTorId`, and `lockedFields` (not used yet).

### 3.2 `QualificationSelfCheck`
One document per company and TOR (unique index). `entries[]` holds `requirementId`, `key`, `answer`, `criteriaFingerprint`, `note`, `answeredAt`. The server computes the fingerprint; the client never sends it.

### 3.3 `DigestRun`
One row per user, kind (`daily`/`weekly`) and period (`daily:YYYY-MM-DD`). The unique index is used as a lock: the row is created before sending, and a duplicate-key error means the digest was already sent. If sending fails the row is deleted so it can be retried.

### 3.4 `WorkspaceCard`
One card per user and TOR (unique index). It has `column` (`bookmark`, `todo`, `in-progress`, `done`), `priority`, `assigneeIds` and a `checklist`.

### 3.5 Others
- `User`: email, optional password hash, `googleId`, `role`, and `tokenVersion` — bumped on logout and on a password change so every token issued before it stops being accepted (page 10).
- `Company`: profile used for matching (capital, certificates, past projects, size, e-GP status, ...).
- `Notification` / `NotificationSettings`: in-app alerts and per-user preferences.
- `SystemSettings`: one document with the auto-approve settings and other admin values.
- `ScrapeJob`: a log of extraction runs — stage, status, attempts, pages and the source URL. `tor-extraction.service.ts` writes one per announcement, and the admin overview reads them for the pipeline-health panel (success / failure / running counts and the latest runs).
- `PasswordResetToken`: a reset link that was emailed. Only a SHA-256 of the token is stored, so a copy of the database cannot be used to reset anyone's password. `expiresAt` is a TTL index, one hour after it was issued, and the service checks the time as well because the TTL sweep only runs about once a minute.

---

## 4. Scripts and seeding

There is no migration tool. When the schema changed we wrote small scripts in `backend/src/scraper/run-*.ts` (most have `--dry-run`). The main ones:

- `npm run ingest`, `walk:feed`, `reextract`, `publish:approved`
- `backfill:announcements`, `backfill:keys`, `backfill:links`, `backfill:software`, `normalize:digits`
- `refresh:status`, `age:status`, `prune`, `unpublish:pending`, `report:announcements`
- `notify:digests`, `notify:deadlines`, `email:test`

`npm run seed` loads the sample TORs by `announcementNo` without deleting anything (`--fresh` deletes all TORs first). `npm run seed:admin` creates or promotes an admin from `ADMIN_EMAIL` / `ADMIN_PASSWORD`, or `-- --promote <email>`.
