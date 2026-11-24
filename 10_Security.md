What protects the application, where each control lives, and what is written down about it. The session and password flows themselves are on page 02; this page is the controls around them.

---

## 1. The request path

Everything under `/api` passes through the same layers before a route sees it (`backend/src/app.ts`):

```mermaid
flowchart LR
    Req["Request"] --> H["Helmet<br/>response headers"]
    H --> C["CORS<br/>explicit origins only"]
    C --> R["Rate limiter<br/>per client IP"]
    R --> O["Operator guard<br/>rejects operator-like keys"]
    O --> Rt["Routes + auth middleware"]
    Rt --> Ct["Controllers<br/>(validate shape, check ownership)"]
```

Each layer is deliberately placed: the limiter sits ahead of the routes so a throttled client costs a counter lookup and nothing more, and the operator guard is mounted once rather than in each controller, so a controller that forgets to validate its input still cannot be handed an operator.

---

## 2. HTTP response headers

The API sets them with Helmet; the frontend sets its own in `frontend/next.config.ts`, because Next.js serves its pages itself.

| Header | Value |
| :--- | :--- |
| `Content-Security-Policy` | `default-src 'self'`, `object-src 'none'`, `frame-ancestors 'none'`, `base-uri 'self'`, `form-action 'self'` |
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains; preload` |
| `X-Frame-Options` | `DENY` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` (frontend) | `camera=(), microphone=(), geolocation=()` |
| `X-Powered-By` | removed, so the response does not advertise the framework |

Two deliberate exceptions on the frontend: the CSP is looser in development, because Next's dev tooling needs it, and the PDF viewer route gets `X-Frame-Options: SAMEORIGIN` with its own CSP so a draft document can be shown in a frame on our own page.

`tests/security-headers.test.ts` and `frontend/tests/next-config-headers.test.ts` assert these, so a header cannot be dropped silently.

---

## 3. CORS

`CORS_ORIGIN` is a comma-separated list of exact origins, and `parseCorsOrigins()` **throws at start-up if it contains a wildcard**: the API sends cookies (`credentials: true`), and a wildcard would mean "any site may read an authenticated response". Methods and allowed headers are spelled out rather than left to the package defaults, which otherwise echo whatever a preflight asks for.

---

## 4. Rate limits

The counters are in memory (`express-rate-limit`), so **restarting the backend resets them** — worth knowing before a demo.

| Scope | Limit | Window | Notes |
| :--- | :--- | :--- | :--- |
| Every `/api` route | `RATE_LIMIT_MAX_REQUESTS` (100) | `RATE_LIMIT_WINDOW_MS` (1 min) | `/api/health` is skipped so a load balancer keeps getting an answer |
| `POST /auth/login` | 5 | 15 min | Only failures count; a successful login does not |
| `POST /auth/forgot-password` | 5 | 15 min | Every request counts, because each one can cost an email |
| `POST /auth/reset-password` | 10 | 15 min | |
| `POST /auth/change-password` | 5 | 15 min | Every try is a guess at the current password |

All of them are per client IP. The app sets `trust proxy`, and the Next.js layer forwards the visitor's address, so a limit follows the real client rather than the frontend server.

---

## 5. Injection and input

**Operator rejection.** `reject-operators.middleware.ts` walks the body and query, to a depth of 20, and refuses the request if any key starts with a dollar sign, contains a dot, or is `__proto__` — the shapes behind NoSQL operator injection and prototype pollution. It **rejects rather than strips**: removing an operator from a nested object would leave a different question, answered as though it had been asked.

Path parameters are not covered, because the middleware runs before the routes exist. Each controller checks its own ids with `isValidObjectId` instead.

**Shape validation.** Zod schemas still check types, enums and lengths per endpoint. The middleware only closes the operator door for all of them at once.

**Downloaded documents.** `utils/file-validator.ts` judges a file by its first bytes — `%PDF-` for a PDF, a full `PK` local-file or empty-archive header for a ZIP — never by its URL, its extension or the server's `Content-Type`. A missing document often answers `200` with an HTML error page, and a parser handed that would bill a whole model request to read an error message.

---

## 6. Fetching from the outside world (SSRF)

The document links come from a feed we do not control, so `scraper/url-guard.ts` decides what may be fetched:

- the scheme is `http` or `https`;
- the host is on `SCRAPER_ALLOWED_HOSTS` (default `gprocurement.go.th,cgd.go.th,bangkok.go.th`), each matching its subdomains;
- every address the host resolves to is public — loopback, RFC 1918, carrier-grade NAT and `169.254.0.0/16`, which is where cloud metadata lives, are all refused;
- the same checks run again on each redirect.

A known gap, written down in the file: the guard's DNS lookup and the actual fetch resolve the name separately, so a server that answers differently the second time could still slip past. Pinning the resolved address would close it, needs a custom dispatcher, and is not done.

---

## 7. Passwords

Stored with bcrypt. On registration, on a reset and on a change, the new password is also checked against **Have I Been Pwned**:

1. SHA-1 the password and take the first 5 characters of the hash.
2. Ask `api.pwnedpasswords.com/range/<prefix>` with `Add-Padding: true`.
3. Compare the remaining 35 characters against the returned list **locally**.

HIBP therefore never sees the password, or even its full hash — this is k-anonymity. The padding makes the response size uninformative to anyone watching the traffic, and the padding entries, which have a count of zero, are filtered out. SHA-1 appears here only because it is the format HIBP publishes its index in; nothing is stored that way.

The check **fails open**: on a timeout (1.5s), an unreachable API or a non-200 answer the password is accepted and sign-up continues. Our availability should not depend on a third party.

There are no composition rules. The minimum is 8 characters plus the breach check, which follows NIST SP 800-63B — rules of the "one uppercase, one symbol" kind push people towards passwords like `Password1!`, which are themselves in every breach list.

---

## 8. Sessions

Covered in full on page 02, section 4. In short: a 30-minute idle timeout for every user, an absolute 7-day cap that activity cannot extend, `tokenVersion` on the user document to revoke issued tokens on logout and password change, the JWT algorithm pinned so a token asking for `alg: none` is refused, and `__Host-` cookie prefixes in production.

---

## 9. Authorization

Checked on the server, never by hiding a button. `requireAuth` establishes who is calling, `requireRole("admin")` guards the admin routers, and each controller that touches user-owned data filters by the caller's id rather than trusting an id from the request. `tests/ownership.db.test.ts` tries to reach another user's data with a valid token, and `security-logging.db.test.ts` checks that the refusal is logged.

---

## 10. Security logging

One function, `utils/security-logger.ts`, so the format and the redaction rules are the same everywhere. The events:

`AUTH_LOGIN_SUCCESS`, `AUTH_LOGIN_FAILURE`, `AUTH_LOGOUT`, `AUTH_SESSION_REVOKED`, `AUTH_REGISTRATION`, `PASSWORD_CHANGED`, `PASSWORD_CHANGE_FAILED`, `AUTH_PASSWORD_RESET_REQUESTED`, `AUTH_PASSWORD_RESET_FAILED`, `TOR_PUBLISHED`, `ACCESS_DENIED`, `ROLE_ACCESS_DENIED`, `COMPANY_STATUS_MODIFIED`, `INPUT_VALIDATION_FAILURE`.

Each line carries the event, the time, the account involved and the source IP. `docs/security/logging-policy.md` says what is recorded and what must never be: passwords, tokens and reset links are never written to a log.

---

## 11. Secrets

No secret is hard-coded. `requiredSecret()` in `config/env.ts` gives `JWT_SECRET` a development fallback but **refuses to start in production without it** — a signing key with a working default means the server boots, auth appears to work, and every token is signed with a value that is public in the repository. On the frontend, `ADMIN_SESSION_SECRET` is optional in development and required in production — without it the app refuses to sign or accept an admin session — while `USER_SESSION_SECRET` falls back to `JWT_SECRET` and then to `ADMIN_SESSION_SECRET`, so one of the three must be set.

CI fails if a `.env` file is tracked, and gitleaks runs over the whole history.

---

## 12. Checks that run on their own

| Check | Where | When |
| :--- | :--- | :--- |
| Semgrep (SAST) | `.github/workflows/security.yml` | Every push and pull request |
| `npm audit --omit=dev --audit-level=high` | `ci.yml`, dependency audit job | Every push and pull request |
| gitleaks and the tracked-`.env` check | `ci.yml`, secret scan job | Every push and pull request |
| The security tests (18 backend files) | `ci.yml`, backend and frontend jobs | Every push and pull request |
| OWASP ZAP (DAST) | By hand | Output in `docs/security/dast/` |

Written up in `docs/security/`: `sast-report.md`, `logging-policy.md`, `data-classification.md`, `vulnerability-management-and-sbom.md` and `sbom.json`.

> **Gap.** The ZAP scan has raw HTML and JSON output but no written report, unlike the SAST side. Its findings are mostly artefacts of the development CSP and have not been re-checked against a production build.

---

## 13. Privacy and PDPA

`/privacy` carries the privacy policy, the PDPA notices and the procedure for a deletion or access request. Sign-up and the company-setup wizard link to it at the point where personal data is collected. `docs/security/data-classification.md` lists what is held and how sensitive each part is.
