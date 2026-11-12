## 1. Conventions

- **Base URL:** `/api` (the frontend uses `NEXT_PUBLIC_API_URL`, for example `http://localhost:4000/api`; the backend port defaults to 4000).
- **Format:** JSON.
- **Auth:** a JWT sent either in the HttpOnly cookie (`tm_token` by default, set by `AUTH_COOKIE_NAME`) or as `Authorization: Bearer <token>`. The cookie is checked first.
- **Errors:** `{ "error": "message" }`, plus `details` for validation errors. An unknown route gives 404 `Route not found: ...`; unexpected errors give 500.
- `GET /api/health` returns `{ "ok": true }`.

---

## 2. Endpoints

### 2.1 Auth (`/api/auth`)

| Method | Route | Notes | Auth |
| :--- | :--- | :--- | :--- |
| `POST` | `/register` | `{ name, email, password }` (min 8 chars). Returns `201 { user, token }`, sets the cookie. `409` if the email exists. | Public |
| `POST` | `/login` | `{ email, password }`. Returns `{ user, token }`, sets the cookie. | Public |
| `POST` | `/logout` | Clears the cookie, `204`. | Public |
| `GET` | `/google/url?state=...` | Returns `{ url }` for Google's consent page. The caller supplies `state`. | Public |
| `POST` | `/google` | `{ code }`. Returns `{ user, token, created }`. | Public |
| `GET` | `/me` | Current user. | User |

### 2.2 TORs (`/api/tors`)

| Method | Route | Notes | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | List published TORs (see below). Qualification is computed when logged in. | Optional |
| `GET` | `/departments`, `/local-offices` | Distinct `{ en, th }` names (no counts). | Public |
| `GET` | `/:id` | One TOR with its qualification result. | Optional |
| `GET` | `/:id/qualification` | Qualification result for the caller's company. | User |
| `GET` | `/:id/self-check` | `{ entries }` saved by the caller's company. Needs a company profile. | User |
| `PUT` | `/:id/self-check` | Replaces all answers for this TOR. Body `{ entries: [{ requirementId, answer, note? }] }`. The server computes the fingerprints. | User |

**`GET /api/tors` query parameters:** `keyword`, `status`, `department`, `budgetRange` (`under-3m`, `3m-6m`, `6m-10m`, `over-10m`), `eligibleOnly`, `openOnly`, `sort` (`opened-desc` default, `opened-asc`, `budget-desc`, `budget-asc`), `detail` (a JSON string with more filters such as `softwareOnly`, `projectScales`, `deadlinePreset`), and `page` / `pageSize`.

Paging is optional. Without `page` the whole filtered list comes back as `{ items, total }`. With it the response also has `page`, `pageSize` and `totalPages` (default page size 10, max 50). Filtering and sorting happen in the API process before the page is cut.

### 2.3 Companies (`/api/companies`)

| Method | Route | Notes | Auth |
| :--- | :--- | :--- | :--- |
| `GET`, `PUT` | `/me` | Read or save the caller's company profile. | User |
| `GET` | `/admin/stats` | Aggregate statistics. | Admin |
| `GET` | `/admin` | List companies (`{ items, page, limit, total }`). | Admin |
| `GET` | `/admin/:id` | One company. | Admin |
| `PATCH` | `/admin/:id/status` | `pending`, `active` or `suspended`. | Admin |

### 2.4 Workspace (`/api/workspace`)

| Method | Route | Notes | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/board` | Cards grouped by column. | User |
| `POST` | `/cards` | `{ torId, column?, priority? }`, `201`. | User |
| `PATCH` | `/cards/:id/move` | `{ column }`. | User |
| `PATCH` | `/cards/:id` | Update `priority`, `column`, `assigneeIds` or `checklist`. | User |
| `DELETE` | `/cards/:id`, `/cards/by-tor/:torId` | Remove a card, `204`. | User |

### 2.5 Notifications

| Method | Route | Notes | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/notifications` | The user's in-app notifications as an array. | User |
| `PATCH` | `/api/notifications/:id/read`, `/read-all` | Mark as read. | User |
| `DELETE` | `/api/notifications/:id` | Delete, `204`. | User |
| `GET`, `PUT` | `/api/notification-settings` | Channels, event preferences, digest times. | User |

### 2.6 Admin review and settings

| Method | Route | Notes | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tor-drafts` | List drafts (`reviewStatus`, `department` filters), `{ items, total }`. | Admin |
| `GET` | `/api/tor-drafts/:id` | One draft. | Admin |
| `PUT` | `/api/tor-drafts/:id` | Save an admin's edits. | Admin |
| `POST` | `/api/tor-drafts/:id/publish` | Publish to `tors` (needs title, department and a D0/D2 invitation). Returns `{ draft, tor }`. | Admin |
| `GET`, `PUT` | `/api/admin/settings` | System settings. Only the auto-approve settings and `supportEmail` have an effect for now. | Admin |
| `POST` | `/api/admin/settings/reset` | Back to the defaults. | Admin |

---

## 3. Examples

**`PUT /api/tors/:id/self-check`**
```json
{
  "entries": [
    { "requirementId": "req-man-2", "answer": true, "note": "Confirmed by the company." }
  ]
}
```
Response:
```json
{
  "entries": [
    {
      "requirementId": "req-man-2",
      "key": "manual",
      "answer": true,
      "criteriaFingerprint": "9a1f4b8c2d3e4f5a",
      "note": "Confirmed by the company.",
      "answeredAt": "2026-11-11T13:40:12.000Z"
    }
  ]
}
```

**Qualification result** (part of a TOR in `GET /api/tors/:id`, values made up and shortened):
```json
{
  "profileSetup": true,
  "eligible": true,
  "readyToBid": false,
  "status": "manual-review",
  "requiresManualReview": true,
  "rows": [
    { "requirementId": "req-cap-1", "key": "registered-capital", "status": "passed", "autoCheckable": true },
    { "requirementId": "req-man-2", "key": "manual", "status": "manual-review", "selfCheckable": true, "selfCheckStale": false }
  ]
}
```

**Errors**
```json
{ "error": "Invalid input", "details": { "formErrors": [], "fieldErrors": { "password": ["Password must be at least 8 characters"] } } }
```
Other examples: `401 "Authentication required"` or `"Invalid or expired session"`, `403 "Forbidden"`, `404 "TOR not found"`, `409 "An account with this email already exists"`.
