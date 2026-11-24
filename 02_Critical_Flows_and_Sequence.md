## 1. Main flows

There are four flows worth describing: bringing announcements in, checking a company against a TOR, logging in, and recovering a password.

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

## 4. Authentication and sessions

Login works with email/password (bcrypt) or Google. The backend signs a JWT and it is stored in an HttpOnly cookie, `tm_token` by default. The Next.js server reads the cookie and calls the API with `Authorization: Bearer`. `proxy.ts` only checks the cookie exists; the backend verifies the token on every protected route and checks the role for admin routes.

### 4.1 What is in the token, and how long it lasts

The payload carries `sub`, `email`, `role`, `tokenVersion`, `issuedAt` and `lastActiveAt`. Three separate limits end a session, and all three are checked by `auth.middleware.ts` on every protected request:

| Limit | Setting | Default | Reset by activity? |
| :--- | :--- | :--- | :--- |
| Idle timeout | `USER_IDLE_TIMEOUT_SECONDS` | 30 minutes | Yes — `lastActiveAt` moves forward |
| Absolute session age | `SESSION_MAX_AGE_SECONDS` | 7 days | **No** — counted from `issuedAt` at sign-in, which every refresh copies over |
| JWT `exp` | `JWT_EXPIRES_IN` | 7 days | Re-signed on refresh |

`POST /api/auth/refresh` re-signs the token with a new `lastActiveAt`, which extends the idle window but never the absolute age. The response sets the cookie again and also returns the token in an `X-Refreshed-Token` header, so the Next.js layer can pick it up on a normal API call.

The idle timeout applies to **every** signed-in user, not only admins. The `/admin` pages have a second, separate session on the frontend (`tm_admin_session`), and the frontend keeps its own `tm_user_session` cookie alongside it.

### 4.2 Revocation

A JWT cannot be taken back once issued, so the user document carries a `tokenVersion`. The middleware compares the version in the token with the one in the database and refuses the request if they differ. Logging out and changing a password both bump it, which invalidates every token issued before that moment — on all devices at once.

The token is also verified with the signing algorithm pinned, so a token that asks to be checked with `alg: none` is refused rather than trusted.

### 4.3 Cookie names

In production both sides prefix the cookie name with `__Host-` (`hostCookieName()` in `config/env.ts`, `cookie-names.ts` on the frontend). The browser then refuses to store it unless it is `Secure`, has `Path=/` and no `Domain`, so another subdomain cannot plant or overwrite it. In development the plain name is used, because the prefix requires `Secure` and local development runs over plain http. Put the **plain** name in `AUTH_COOKIE_NAME`; the prefix is added for you.

### 4.4 Google sign-in

Google uses the authorization-code flow (no PKCE). The frontend creates a `state` value, keeps it in a cookie, and checks it when Google redirects back. Then the backend exchanges the code and verifies the ID token. Accounts with an unverified Google email are rejected.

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

_The diagram leaves out the `Secure` flag and the `__Host-` prefix on the cookie (both only in production)._

---

## 5. Password reset and change

Two separate flows, both rate-limited per IP (page 10).

**Forgot password.** `POST /api/auth/forgot-password` always answers the same way, whether or not the address has an account — otherwise the form could be used to find out who is registered. Nothing is sent for an unknown address, for a Google-only account (there is no password to reset), or for a repeat request inside the cooldown. When a link is sent, the token is 32 random bytes and only its SHA-256 is stored, in `PasswordResetToken`, with a one-hour TTL; asking again replaces the live link rather than adding a second one. `POST /api/auth/reset-password` looks the hash up, checks the expiry itself (the TTL index only sweeps about once a minute), sets the new password and bumps `tokenVersion`.

**Change password.** `POST /api/auth/change-password` needs the current password as well as the new one, and also bumps `tokenVersion`, so every other session is signed out.

Both check the new password against Have I Been Pwned before accepting it, the same as registration does.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Express API
    participant DB as MongoDB
    participant M as SMTP

    B->>A: POST /auth/forgot-password { email }
    A-->>B: 200, the same answer either way
    opt the account exists
        A->>DB: store SHA-256(token), expires in 1 hour
        A->>M: email the link
    end
    B->>A: POST /auth/reset-password { token, password }
    A->>DB: look up the hash, check the expiry
    A->>A: reject a breached password (HIBP)
    A->>DB: save the hash, bump tokenVersion
    Note over A,DB: every earlier token stops working
```
