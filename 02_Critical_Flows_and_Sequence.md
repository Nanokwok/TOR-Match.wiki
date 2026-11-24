## 1. Main flows

There are three flows worth describing: bringing announcements in, checking a company against a TOR, and logging in.

---

## 2. Ingestion and extraction

A project is announced several times (plan, draft tender, invitation, changes, winner). `npm run ingest` reads the feed, groups the announcements by project and decides what to do for each one:

- **New project:** only created from a B0 tender document. By default, projects whose title does not look like software are skipped.
- **Cancel / award notices (D1, W0, W1, W2):** only the status is updated.
- **Median price notice (15):** a small model call, only for a project we already have.
- **Tender or invitation:** the ZIP is unpacked in memory and the PDFs are sent to Gemini. Separate small calls read the deadline (from the invitation) and the median price.

The result is saved as a `TorDraft`. If auto-approve is on and `aiConfidence` reaches the threshold (default 90), the draft is marked `auto-approved`. It is published to `tors` once it also has an invitation (D0 or D2), and the match notifications go out. Otherwise it stays `need-review` for an admin. An auto-approved draft without an invitation waits until a later extraction or `npm run publish:approved`.

```mermaid
sequenceDiagram
    participant B as Backend Service (Express / Cron)
    participant F as e-GP RSS feed
    participant G as Gemini
    participant DB as MongoDB

    B->>F: fetch announcements
    B->>B: group by project and plan an action
    alt cancel or award notice
        B->>DB: update status
    else tender or invitation
        B->>F: download PDF / ZIP
        B->>G: PDFs + JSON Schema
        G-->>B: extracted TOR
        B->>DB: upsert TorDraft
        opt auto-approved and has D0 or D2
            B->>DB: publish to tors
            B->>DB: create notifications
        end
    end
```

---

## 3. Qualification matching and self-check

`matchCompanyToTor` runs on every request, so nothing needs recalculating when a profile changes or a certificate expires (expiry is compared against today's date in Bangkok).

Each requirement has a `key` (registered capital, past contract, certification, e-GP registration, ...). Keys with a rule are checked automatically. Requirements that cannot be checked, or where the profile is missing data, can be answered by the bidder with Yes/No (self-check).

Each self-check answer is stored with a fingerprint: the first 16 hex characters of SHA-1 over the key, the criteria and the Thai clause text. If the requirement changes later, the fingerprints differ, the old answer is ignored and the row is shown as stale. SHA-1 is only used to detect changes.

Self-check answers do not change `eligible` (used for the browse filter and the "you now qualify" notification). They only change what the bidder sees and `readyToBid`.

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js
    participant A as Express API
    participant DB as MongoDB
    B->>N: open /browse
    N->>A: GET /api/tors (Bearer JWT)
    A->>DB: TORs, company profile, self-checks
    loop each TOR
        A->>A: matchCompanyToTor(company, tor, now, selfChecks)
    end
    A-->>N: TORs with qualification
    N-->>B: catalog
    B->>N: confirm a requirement
    N->>A: PUT /api/tors/:id/self-check
    A->>DB: save answer + fingerprint
```

---

## 4. Authentication

Login works with email/password (bcrypt) or Google. The backend signs a JWT (`sub`, `email`, `role`, 7 days) and it is stored in an HttpOnly cookie, `tm_token` by default (`Secure` only in production). The Next.js server reads the cookie and calls the API with `Authorization: Bearer`. `proxy.ts` only checks the cookie exists; the backend verifies the token on every protected route and checks the role for admin routes.

Google uses the authorization-code flow (no PKCE). The frontend creates a `state` value, keeps it in a cookie, and checks it when Google redirects back. Then the backend exchanges the code and verifies the ID token. Accounts with an unverified Google email are rejected.

The `/admin` pages have an extra session on the frontend (`tm_admin_session`, 30 minutes of inactivity).

```mermaid
sequenceDiagram
    participant B as Browser
    participant N as Next.js
    participant A as Express API
    participant G as Google
    Note over B,A: Email and password
    B->>N: email + password
    N->>A: POST /api/auth/login
    A-->>N: user + JWT
    N-->>B: Set-Cookie tm_token
    Note over B,G: Google sign-in
    B->>N: click Login with Google
    N->>A: GET /api/auth/google/url with state
    N-->>B: save state cookie, redirect to Google
    B->>G: consent
    G-->>B: redirect to /auth/google/callback with code and state
    B->>N: callback
    N->>N: check state against the cookie
    N->>A: POST /api/auth/google with code
    A->>G: exchange code, verify ID token
    A-->>N: user + JWT
    N-->>B: Set-Cookie tm_token, redirect to /browse
    Note over B,A: Later requests
    B->>N: open a protected page
    N->>A: API call with Authorization Bearer JWT
    A-->>N: data
```

_The diagram leaves out the `Secure` flag on the cookie (only set in production)._
