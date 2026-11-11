## 1. Overview of Critical Business Flows

TOR-Match has three main workflows:

1. **Procurement Ingestion & Extraction:** Reads the Comptroller General’s Department (CGD) e-GP RSS feed, screens titles with a free heuristic, unpacks and ranks tender archives, runs Gemini extractions (a main pass plus small passes for the deadline and the median price), merges lifecycle events, and publishes drafts that meet the auto-approve rules.
2. **Qualification Matching & Fingerprinted Self-Check:** Evaluates a company profile against each requirement on every request (nothing is cached or stored), compares certificate expiry with today’s date in Bangkok, and uses a fingerprint of each requirement to ignore self-check answers given for an older version of it.
3. **Authentication & Session Handling:** Registration, email/password login (bcrypt), Google sign-in (authorization-code flow with a `state` value), an HttpOnly cookie holding the JWT, and forwarding of that JWT from Next.js server code to the Express API.

---

## 2. Flow 1: Automated Procurement Ingestion & Extraction Pipeline

### 2.1 Description
Government tenders are published as several separate notices over time. Ingestion (`npm run ingest`) is started by hand or by an external scheduler; the repository includes a Windows PowerShell wrapper (`backend/scripts/ingest-cron.ps1`) for Task Scheduler, and the feed only answers 17:01–08:29 ICT. A run reads the RSS XML, groups announcements by project, and plans one action per project: a project is only created from a B0 tender document; cancellation/award notices (D1, W0, W1, W2) only update status and cost no model call; a median-price notice (`15`) triggers a small model call only for a project already stored. By default projects whose titles do not look like software are skipped (`--all` disables that). For projects that are read, ZIP archives are unpacked in memory, Gemini (via Vertex AI) extracts the TOR with a JSON Schema, and separate small passes read the deadline (from the invitation) and the median price. The result is upserted as a `TorDraft`. If auto-approve is enabled and the draft's `aiConfidence` meets `SystemSettings.autoApproveThreshold`, it is marked `auto-approved` (otherwise `need-review`; a draft an admin already `approved` keeps its status) and, when it also has an invitation announcement (D0 or D2), published to `tors` and the match notifications are raised. An auto-approved draft without an invitation waits unpublished until a later extraction or `npm run publish:approved`. Drafts left in `need-review` wait for an admin.

### 2.2 Sequence Diagram

![End-to-End Ingestion Sequence](Image/02-ingestion-extraction-sequence.svg)

---

## 3. Flow 2: Dynamic Qualification Matching & Fingerprinted Self-Check

### 3.1 Description
To avoid stale match flags when company profiles change or certificates expire, matching is a pure function (`matchCompanyToTor`) executed on every request. Requirements fall into two groups:
1. **Automated criteria:** requirements whose `key` has a machine-checkable form, such as registered capital, the largest single past contract, certifications, e-GP registration status and company size (see `QUALIFICATION_TAXONOMY` for the exact list).
2. **Self-check:** requirements with no machine-checkable form (`manual`, e.g. a non-bankruptcy declaration), and automated ones for which the profile lacks the needed data (`insufficient-data`). A bidder with a company profile can answer these Yes/No.

Each stored answer carries a `criteriaFingerprint`: the first 16 hex characters of SHA-1 over the requirement key, the stable-stringified criteria and the trimmed Thai clause text. On read, if the stored fingerprint differs from the current one (the threshold or wording changed), the answer is ignored, `selfCheckStale` is `true`, and the row falls back to its automatic status (for a manual requirement, `manual-review`).

**What self-check does not do:** `eligible` (used by the browse filter and by the “you now qualify” notification) is computed from automated criteria only, so a self-check answer never makes a company eligible. `readyToBid` additionally counts the bidder’s own confirmations, and a Yes is displayed as “confirmed by you; not verified against a document”.

### 3.2 Sequence Diagram

![Dynamic Qualification Sequence](Image/02-qualification-self-check-sequence.svg)

---

## 4. Flow 3: Dual-Channel Authentication & Session Authorization Lifecycle

### 4.1 Description
Authentication supports email/password (bcrypt, 10 salt rounds) and Google sign-in. A signed JWT (payload: `sub`, `email`, `role`; default lifetime 7 days) is stored in an HttpOnly, `SameSite=Lax` cookie named by `AUTH_COOKIE_NAME` (default `tm_token`); the cookie is `Secure` only when `NODE_ENV=production`. Next.js server code reads the cookie and calls the Express API with `Authorization: Bearer`. The frontend `proxy.ts` only checks that the cookie exists (to redirect signed-out visitors); the backend verifies the signature on every protected route (`requireAuth`) and enforces `role` (`requireRole("admin")`).

Google sign-in uses the authorization-code flow (no PKCE): the frontend generates a `state` value, keeps it in the `tm_google_state` cookie and sends it to `GET /api/auth/google/url`; the callback route compares the returned `state` with that cookie, then posts the `code` to `POST /api/auth/google`, where the backend exchanges it, verifies the ID token, and creates, links or signs in the user. Accounts with an unverified Google email are rejected.

**Admin area:** the `/admin` pages use an additional frontend session: an HMAC-signed `tm_admin_session` cookie (`SameSite=Strict`, path `/admin`, 30 minutes of inactivity) plus a `tm_admin_api_token` cookie holding the API token. Admin API routes still require `role: "admin"` in the JWT.

> The diagram shows the cookie as `HttpOnly`; it is additionally `Secure` when `NODE_ENV=production`. The Google steps in the diagram omit the `state` check described above.

### 4.2 Sequence Diagram

![Authentication and Session Lifecycle](Image/02-auth-session-lifecycle-sequence.svg)
