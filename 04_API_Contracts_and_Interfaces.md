## 1. Protocols & Standards

The TOR-Match backend exposes a stateless RESTful HTTP API governed by the following system conventions:

- **Base URL:** `/api` (or environment-configured `NEXT_PUBLIC_API_URL`, e.g., `http://localhost:4000/api` with default backend port `4000`).
- **Data Exchange Format:** Standard JSON (`application/json; charset=utf-8`).
- **Date & Time Standard:** ISO 8601 extended format with explicit timezone offsets (`YYYY-MM-DDTHH:mm:ss+07:00` for Asia/Bangkok, or UTC `Z`).
- **Authentication Standard:** Bearer JSON Web Tokens (JWT) transmitted either via the HTTP `Authorization: Bearer <token>` header or within the secure, HTTP-only cookie (`auth_token`).
- **Error Standard:** All non-2xx error responses follow a uniform error envelope managed by `ApiError` and `errorMiddleware`:
  ```json
  {
    "error": "Descriptive human-readable error message",
    "details": null
  }
  ```

---

## 2. Core Endpoints Reference

### 2.1 Authentication & Identity (`/api/auth`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Register a new user account with email and password. | Public |
| `POST` | `/api/auth/login` | Authenticate with email/password; returns JWT and user payload. | Public |
| `POST` | `/api/auth/logout` | Clear server-side session credentials. | Public |
| `GET` | `/api/auth/google/url` | Retrieve Google OAuth 2.0 authorization URL with CSRF state token. | Public |
| `POST` | `/api/auth/google` | Exchange Google authorization code for JWT session. | Public |
| `GET` | `/api/auth/me` | Fetch currently authenticated user profile and roles. | Authenticated (`User`) |

### 2.2 TORs & Qualification Engine (`/api/tors`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tors` | Query, filter, and paginate published TOR catalog; dynamically computes qualification if authenticated. | Optional Auth |
| `GET` | `/api/tors/departments` | List distinct government departments with localized counts. | Public |
| `GET` | `/api/tors/local-offices` | List distinct government offices/districts. | Public |
| `GET` | `/api/tors/:id` | Fetch single published TOR by ID with real-time qualification. | Optional Auth |
| `GET` | `/api/tors/:id/qualification` | Detailed qualification breakdown for authenticated user's company. | Authenticated (`User`) |
| `GET` | `/api/tors/:id/self-check` | Retrieve company's saved self-check answers for a project. | Authenticated (`User`) |
| `PUT` | `/api/tors/:id/self-check` | Save or update bidder self-check declarations with SHA-1 fingerprinting. | Authenticated (`User`) |

### 2.3 Company Profiles (`/api/companies`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/companies/me` | Fetch company profile for the authenticated owner. | Authenticated (`User`) |
| `PUT` | `/api/companies/me` | Upsert company profile (financials, certs, projects, tech stack). | Authenticated (`User`) |
| `GET` | `/api/companies/admin/stats` | Retrieve aggregate compliance and registration statistics across all companies. | Admin Only |
| `GET` | `/api/companies/admin` | List all registered companies with compliance summaries. | Admin Only |
| `GET` | `/api/companies/admin/:id` | Detailed administrative view of a specific company. | Admin Only |
| `PATCH` | `/api/companies/admin/:id/status` | Update company review status (`active`, `pending`, `suspended`). | Admin Only |

### 2.4 Workspace & Kanban (`/api/workspace`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/workspace/board` | Fetch user's Kanban board cards across columns with populated TORs. | Authenticated (`User`) |
| `POST` | `/api/workspace/cards` | Add a TOR to workspace (bookmark or specific lane). | Authenticated (`User`) |
| `PATCH` | `/api/workspace/cards/:id/move` | Move a Kanban card to a different lane (`todo`, `in-progress`, `done`). | Authenticated (`User`) |
| `PATCH` | `/api/workspace/cards/:id` | Update card priority or checklist items. | Authenticated (`User`) |
| `DELETE` | `/api/workspace/cards/:id` | Remove a tracking card from workspace. | Authenticated (`User`) |
| `DELETE` | `/api/workspace/cards/by-tor/:torId`| Unbookmark a TOR by project ID. | Authenticated (`User`) |

### 2.5 Notifications & Alerts (`/api/notifications`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/notifications` | List user's in-app notifications (alerts for new matches, deadlines). | Authenticated (`User`) |
| `PATCH` | `/api/notifications/:id/read` | Mark a specific notification as read. | Authenticated (`User`) |
| `PATCH` | `/api/notifications/read-all` | Mark all notifications for the user as read. | Authenticated (`User`) |
| `DELETE` | `/api/notifications/:id` | Delete a specific notification. | Authenticated (`User`) |
| `GET` | `/api/notification-settings` | Fetch user notification channels and digest schedule preferences. | Authenticated (`User`) |
| `PUT` | `/api/notification-settings` | Update alert preferences (instant email toggles, digest times). | Authenticated (`User`) |

### 2.6 Admin Review & Settings (`/api/tor-drafts`, `/api/admin/settings`)

| Method | Route | Purpose | Auth Requirements |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/tor-drafts` | List ingested drafts requiring review or auto-approved. | Admin Only |
| `GET` | `/api/tor-drafts/:id` | Detailed view of a draft with extraction confidence and raw text. | Admin Only |
| `PUT` | `/api/tor-drafts/:id` | Save manual corrections to draft fields (locks edited fields). | Admin Only |
| `POST` | `/api/tor-drafts/:id/publish` | Manually promote a draft to the live `tors` catalog. | Admin Only |
| `GET` | `/api/admin/settings` | Read system settings (scraper interval, autoApproveThreshold). | Admin Only |
| `PUT` | `/api/admin/settings` | Update system settings and OCR/extraction thresholds. | Admin Only |
| `POST` | `/api/admin/settings/reset` | Reset system configuration to shipped defaults. | Admin Only |

---

## 3. Sample Payloads & Schemas

### 3.1 `GET /api/tors` (Catalog Search & Dynamic Qualification)

**Query Parameters:**
- `keyword` (string): Text search across title, department, summary, techTags.
- `department` (string): Department key filter.
- `budgetRange` (string): Enum (`under-3m`, `3m-6m`, `6m-10m`, `over-10m`).
- `eligibleOnly` (boolean): Filters for TORs where user's company passes automated criteria.
- `page` / `pageSize` (numbers): Pagination controls.

**Response `200 OK`:**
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
  "pageSize": 20
}
```

---

### 3.2 `PUT /api/tors/:id/self-check` (Submitting Self-Declarations)

**Request Body:**
```json
{
  "requirementId": "req-man-2",
  "answer": true,
  "note": "Company legal status confirmed in good standing."
}
```

**Response `200 OK`:**
```json
{
  "ok": true,
  "updatedAt": "2026-11-11T13:40:12.000Z"
}
```

---

### 3.3 `POST /api/auth/login` (Authentication)

**Request Body:**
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

### 3.4 Uniform Error Responses

**400 Bad Request:**
```json
{
  "error": "Invalid qualification criteria for its type",
  "details": [
    {
      "code": "invalid_type",
      "expected": "number",
      "received": "string",
      "path": ["amountThb"],
      "message": "Expected number, received string"
    }
  ]
}
```

**401 Unauthorized:**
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

