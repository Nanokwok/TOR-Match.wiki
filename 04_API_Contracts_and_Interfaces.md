## 1. Protocols & Standards

The TOR-Match backend exposes a stateless RESTful HTTP API governed by the following system conventions:

- **Base URL:** `/api` (or environment-configured `NEXT_PUBLIC_API_URL`, e.g., `http://localhost:4000/api` with default backend port `4000`).
- **Data Exchange Format:** Standard JSON (`application/json; charset=utf-8`).
- **Date & Time:** Timestamps added by Mongoose and `evaluatedAt` are ISO-8601 UTC. TOR `deadline` and `announcementDate` are stored as strings, requested from the model as `YYYY-MM-DDTHH:mm:ss+07:00`; they can be empty when the announcement states no date.
- **Authentication:** A JWT (payload `sub`, `email`, `role`) sent either in the HttpOnly cookie (default name `tm_token`, set by `AUTH_COOKIE_NAME`) or in `Authorization: Bearer <token>`. The cookie is checked first. The cookie is `Secure` only in production.
- **Errors:** Errors thrown as `ApiError` are returned by `errorMiddleware` as `{ "error": "<message>", "details": <value> }`; `details` is omitted when empty and, for validation errors, holds whatever the controller attached (see §3.4). An unmatched route returns 404 `{ "error": "Route not found: <METHOD> <url>" }`. Unexpected errors return 500 `{ "error": "Internal server error" }` (plus a `detail` string outside production).
- **Other:** `GET /api/health` returns `{ "ok": true }`. CORS allows the origins in `CORS_ORIGIN` with credentials.

---

## 2. Core Endpoints Reference

### 2.1 Authentication & Identity (`/api/auth`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Body `{ name, email, password }` (password at least 8 characters). Sets the auth cookie and returns `201 { user, token }`; `409` if the email exists. | Public |
| `POST` | `/api/auth/login` | Body `{ email, password }`. Sets the auth cookie and returns `200 { user, token }`; `401` for bad credentials or for a Google-only account. | Public |
| `POST` | `/api/auth/logout` | Clears the auth cookie; returns `204`. | Public |
| `GET` | `/api/auth/google/url?state=<8-200 chars>` | Returns `{ url }` for Google's consent page. The `state` value is supplied by the caller (the frontend stores it in a cookie and checks it on return); `503` if Google sign-in is not configured. | Public |
| `POST` | `/api/auth/google` | Body `{ code }`. Exchanges the code, verifies the ID token, then creates, links or signs in the user. Returns `{ user, token, created }` (`201` when created). | Public |
| `GET` | `/api/auth/me` | Fetch currently authenticated user profile and roles. | Authenticated (`User`) |

### 2.2 TORs & Qualification Engine (`/api/tors`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tors` | List published TORs with filters (see §3.1); qualification is computed per TOR for the caller's company when authenticated. | Optional Auth |
| `GET` | `/api/tors/departments` | Returns a sorted array of the distinct `{ en, th }` department names found in `tors` (no counts). | Public |
| `GET` | `/api/tors/local-offices` | Returns a sorted array of the distinct `{ en, th }` local-office names found in `tors`. | Public |
| `GET` | `/api/tors/:id` | Fetch a single published TOR by ID; qualification is computed on each request. | Optional Auth |
| `GET` | `/api/tors/:id/qualification` | Returns the qualification result (`matchCompanyToTor`) for the caller's company; without a company profile it returns `profileSetup: false` rather than an error. | Authenticated (`User`) |
| `GET` | `/api/tors/:id/self-check` | Returns `{ entries }` saved by the caller's company for this TOR. Requires a company profile. | Authenticated (`User`) |
| `PUT` | `/api/tors/:id/self-check` | Replace the company's whole answer set for this TOR (body `{ entries: [{ requirementId, answer, note? }] }`); the server computes each fingerprint and rejects unknown requirement ids with `400`. Requires a company profile. | Authenticated (`User`) |

### 2.3 Company Profiles (`/api/companies`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/companies/me` | Fetch company profile for the authenticated owner. | Authenticated (`User`) |
| `PUT` | `/api/companies/me` | Upsert company profile (financials, certs, projects, tech stack). | Authenticated (`User`) |
| `GET` | `/api/companies/admin/stats` | Retrieve aggregate compliance and registration statistics across all companies. | Admin Only |
| `GET` | `/api/companies/admin` | List companies; returns `{ items, page, limit, total }`. | Admin Only |
| `GET` | `/api/companies/admin/:id` | Detailed administrative view of a specific company. | Admin Only |
| `PATCH` | `/api/companies/admin/:id/status` | Update company review status (`active`, `pending`, `suspended`). | Admin Only |

### 2.4 Workspace & Kanban (`/api/workspace`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/workspace/board` | Fetch user's Kanban board cards across columns with populated TORs. | Authenticated (`User`) |
| `POST` | `/api/workspace/cards` | Body `{ torId, column?, priority? }`; adds the TOR (idempotent per user and TOR) and returns `201` with the card. | Authenticated (`User`) |
| `PATCH` | `/api/workspace/cards/:id/move` | Body `{ column }` where column is `bookmark`, `todo`, `in-progress` or `done`. | Authenticated (`User`) |
| `PATCH` | `/api/workspace/cards/:id` | Update `priority`, `column`, `assigneeIds` or `checklist`. | Authenticated (`User`) |
| `DELETE` | `/api/workspace/cards/:id` | Remove a card; `204`. | Authenticated (`User`) |
| `DELETE` | `/api/workspace/cards/by-tor/:torId`| Unbookmark a TOR by project ID. | Authenticated (`User`) |

### 2.5 Notifications & Alerts (`/api/notifications`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/notifications` | List the user's in-app notifications (those not marked email-only), newest first, as a plain array (categories: `match`, `high-budget`, `deal-breaker`, `deadline`, `system`). | Authenticated (`User`) |
| `PATCH` | `/api/notifications/:id/read` | Mark one notification as read; returns the updated notification (`404` if it is not the caller's). | Authenticated (`User`) |
| `PATCH` | `/api/notifications/read-all` | Mark all of the user's notifications as read; `204`. | Authenticated (`User`) |
| `DELETE` | `/api/notifications/:id` | Delete one notification; `204`. | Authenticated (`User`) |
| `GET` | `/api/notification-settings` | Fetch user notification channels and digest schedule preferences. | Authenticated (`User`) |
| `PUT` | `/api/notification-settings` | Update alert preferences (instant email toggles, digest times). | Authenticated (`User`) |

### 2.6 Admin Review & Settings (`/api/tor-drafts`, `/api/admin/settings`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tor-drafts` | List drafts, optionally filtered by `reviewStatus` (`need-review`, `auto-approved`, `approved`) and `department`; returns `{ items, total }`. | Admin Only |
| `GET` | `/api/tor-drafts/:id` | The draft document, including `aiConfidence`, `reviewStatus`, links and `lockedFields` (no raw document text is stored or returned). | Admin Only |
| `PUT` | `/api/tor-drafts/:id` | Save manual corrections to draft fields (returns the updated draft). Note: this endpoint does not currently add the edited fields to `lockedFields` (see page 03). | Admin Only |
| `POST` | `/api/tor-drafts/:id/publish` | Publish the draft to `tors` (subject to `publishBlocker`: title, department, and a D0/D2 invitation); returns `{ draft, tor }`. | Admin Only |
| `GET` | `/api/admin/settings` | Read the system settings document (`autoApproveEnabled`, `autoApproveThreshold` 50–100, `supportEmail`, and other stored values). Only the auto-approve fields and `supportEmail` currently affect backend behaviour. | Admin Only |
| `PUT` | `/api/admin/settings` | Update those values. | Admin Only |
| `POST` | `/api/admin/settings/reset` | Reset to the defaults in `DEFAULT_ADMIN_SYSTEM_SETTINGS`. | Admin Only |

---

## 3. Sample Payloads & Schemas

### 3.1 `GET /api/tors` (Catalog Search & Dynamic Qualification)

**Query Parameters:**
- `keyword`: case-insensitive match on title, department, local office and summary (both languages), `announcementNo` and `techTags`.
- `status`: a TOR status, or `all`.
- `department`: the English department name (the Thai name for Thai-only TORs), or `all`.
- `budgetRange`: `under-3m`, `3m-6m`, `6m-10m`, `over-10m` or `all`.
- `eligibleOnly=true`: only TORs for which `eligible` is true (needs a company profile).
- `openOnly=true`: only TORs still taking bids (open/closing-soon status and a future deadline).
- `sort`: `opened-desc` (default), `opened-asc`, `budget-desc`, `budget-asc`.
- `detail`: a JSON string of extra filters (`projectScales`, `durationPresets`, `budgetMinThb`/`budgetMaxThb`, `procurementMethods`, `deadlinePreset`, `deadlineFrom`/`deadlineTo`, `fiscalYear`, `localOffices`, `softwareOnly`); `400` if it is not valid.
- `page` / `pageSize`: optional. **Without them the whole filtered list is returned as `{ items, total }`.** With them the response also has `page`, `pageSize` and `totalPages`; the default `pageSize` is 10 and the maximum is 50. All filtering runs in the API process before the page is cut.

**Response `200 OK`** (all values below are made up for illustration; abridged: each item also carries the other TOR fields, and each qualification row also has `keyLabel`, `reason`, `profileField` and similar fields; this example uses `page`/`pageSize`, so it also has `totalPages`):
```json
{
  "items": [
    {
      "id": "66e2c94a5e3f1a2b3c4d5e6f",
      "announcementNo": "67095001234",
      "title": {
        "th": "จ้างพัฒนาระบบคลาวด์และแพลตฟอร์มข้อมูลกลาง กรุงเทพมหานคร",
        "en": "Development of BMA Central Data Platform and Cloud System"
      },
      "department": {
        "th": "สำนักยุทธศาสตร์และประเมินผล",
        "en": "Strategy and Evaluation Department"
      },
      "budgetBaht": 15000000,
      "projectScale": "MEDIUM",
      "method": "e-bidding",
      "status": "open",
      "deadline": "2026-11-20T16:30:00+07:00",
      "softwareRelated": true,
      "techTags": ["Cloud", "Data Platform", "API", "PostgreSQL"],
      "eligible": true,
      "bookmarked": false,
      "qualification": {
        "profileSetup": true,
        "eligible": true,
        "readyToBid": false,
        "status": "manual-review",
        "requiresManualReview": true,
        "evaluatedAt": "2026-11-11T13:37:00.000Z",
        "rows": [
          {
            "requirementId": "req-cap-1",
            "key": "registered-capital",
            "requirement": {
              "th": "ทุนจดทะเบียน",
              "en": "Registered capital"
            },
            "torCriteria": {
              "th": "ทุนจดทะเบียนไม่ต่ำกว่า 5,000,000 บาท",
              "en": "Registered capital not less than 5,000,000 THB"
            },
            "companyValue": "10,000,000 THB",
            "passed": true,
            "status": "passed",
            "autoCheckable": true,
            "selfCheckable": false
          },
          {
            "requirementId": "req-man-2",
            "key": "manual",
            "requirement": {
              "th": "ไม่เป็นบุคคลล้มละลาย",
              "en": "Not be bankrupt"
            },
            "torCriteria": {
              "th": "ต้องไม่เป็นบุคคลล้มละลายหรือถูกพิทักษ์ทรัพย์",
              "en": "Must not be bankrupt or under receivership"
            },
            "companyValue": null,
            "passed": null,
            "status": "manual-review",
            "autoCheckable": false,
            "selfCheckable": true,
            "selfCheckAnswer": null,
            "selfCheckStale": false,
            "criteriaFingerprint": "9a1f4b8c2d3e4f5a"
          }
        ]
      }
    }
  ],
  "total": 1,
  "page": 1,
  "pageSize": 20,
  "totalPages": 1
}
```

---

### 3.2 `PUT /api/tors/:id/self-check` (Submitting Self-Declarations)

**Request Body** (the full set of answers for this TOR; it replaces what was stored):
```json
{
  "entries": [
    {
      "requirementId": "req-man-2",
      "answer": true,
      "note": "Company legal status confirmed in good standing."
    }
  ]
}
```

**Response `200 OK`:**
```json
{
  "entries": [
    {
      "requirementId": "req-man-2",
      "key": "manual",
      "answer": true,
      "criteriaFingerprint": "9a1f4b8c2d3e4f5a",
      "note": "Company legal status confirmed in good standing.",
      "answeredAt": "2026-11-11T13:40:12.000Z"
    }
  ]
}
```

---

### 3.3 `POST /api/auth/login` (Authentication)

**Request Body** (illustrative values):
```json
{
  "email": "contractor@techagency.co.th",
  "password": "CorrectHorseBatteryStaple123"
}
```

**Response `200 OK`:**
```json
{
  "user": {
    "id": "66e2c94a5e3f1a2b3c4d5e6a",
    "email": "contractor@techagency.co.th",
    "name": "Jane Somchai",
    "role": "user"
  },
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

### 3.4 Error Responses (examples)

**400 Bad Request** (validation errors from `register`/`login` attach Zod's flattened error as `details`; other 400s have only `error`):
```json
{
  "error": "Invalid input",
  "details": {
    "formErrors": [],
    "fieldErrors": { "password": ["Password must be at least 8 characters"] }
  }
}
```

**401 Unauthorized** (`"Authentication required"` when no token is sent, `"Invalid or expired session"` when the token fails verification):
```json
{
  "error": "Invalid or expired session"
}
```

**403 Forbidden:**
```json
{
  "error": "Forbidden"
}
```

**404 Not Found:**
```json
{
  "error": "TOR not found"
}
```

**409 Conflict** (`register` with an existing email):
```json
{
  "error": "An account with this email already exists"
}
```
