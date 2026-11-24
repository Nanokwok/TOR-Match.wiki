## 1. Team

This is a university software engineering project. The areas below are what the team says each person worked on; they are not derived from the repository, and the commit history is fairly mixed.

- **Thitirat Somsupangsri:** qualification matching, notifications and digests, the in-memory database test helper.
- **Pattadon Udompaipeuk:** the RSS ingestion, ZIP handling, Gemini extraction, backfill scripts and the PowerShell cron wrapper.
- **Atikarn Kruaykriangkrai:** the Next.js frontend, Kanban workspace, admin console and the admin settings.

### Who owns which wiki page

| Page | Owner | Reviewer |
| :--- | :--- | :--- |
| 01 Architecture Overview | Atikarn | Thitirat, Pattadon |
| 02 Critical Flows | Pattadon, Thitirat | Atikarn |
| 03 Data Models | Pattadon | Thitirat, Atikarn |
| 04 API Contracts | Atikarn | Thitirat |
| 05 Decision Records | not assigned | not assigned |
| 06 Maintenance | Thitirat | Atikarn, Pattadon |
| 10 Security | not assigned | not assigned |

---

## 2. Checks

### 2.1 CI
Two workflows run on pushes and on pull requests.

`.github/workflows/ci.yml` has four jobs:

- **Frontend:** `npm ci`, `next typegen`, `tsc --noEmit`, lint, **test**, build.
- **Backend:** `npm ci`, `tsc --noEmit`, lint, **test**, build.
- **Dependency audit:** `npm audit --omit=dev --audit-level=high`, so a known high or critical advisory in a production dependency fails the build.
- **Secret scan:** fails if a `.env` file is tracked, then runs gitleaks over the whole history.

`.github/workflows/security.yml` runs Semgrep (pinned to `semgrep==1.185.0`) over the repository. Its findings and the suppressions are written up in `docs/security/sast-report.md`.

Both workflows cancel an in-flight run when a newer commit is pushed to the same branch. We have not checked whether `main` is protected so that failing checks block merging.

### 2.2 Tests
`npm test` at the root runs the tests in both workspaces. The backend has 55 test files and the frontend 9. Tests that need MongoDB use `mongodb-memory-server` (`backend/tests/helpers/memory-db.ts`); nothing touches a real database.

Roughly, the backend files cover:

| Area | Examples |
| :--- | :--- |
| Qualification and extraction | `qualification`, `qualification-keys`, `qualification-repair`, `qualification-taxonomy`, `extract-schema`, `thai-digits` |
| Ingestion | `announcement-plan`, `announcement-sources`, `egp-rss`, `tor-documents`, `tor-merge`, `software-filter`, `bma-detail-link`, `url-guard` |
| Listing and publishing | `tor-filters`, `tor-listing`, `paginate`, `list-cache`, `tor-publish`, `tor-draft-publish.db` |
| Notifications | `match-notification`, `deadline-reminder`, `deadline-status`, `digest`, `digest-email`, `digest-schedule`, `notification-settings` |
| Security | `security-headers`, `cors`, `login-rate-limit`, `api-rate-limit`, `nosql-injection`, `jwt-algorithm`, `token-revocation`, `session-idle-timeout`, `session-max-lifetime`, `session-revocation.db`, `pwned-password`, `password-reset`, `password-change.db`, `ownership.db`, `security-logging.db` |

The frontend files cover the admin and user session cookies, the browse filters, deadline formatting, the client IP forwarding and the `next.config.ts` headers.

A few tests catch drift between code and schemas:
- `qualification-taxonomy.test.ts`: every qualification key has a taxonomy entry, every criteria type is a key, and every profile field is a real path on the `Company` model.
- `extract-schema.test.ts`: the extraction schema renders to a JSON Schema with the expected fields (it does not call Gemini).
- `qualification-keys.test.ts`: Thai requirement wording is classified to the right key.

### 2.3 Security documentation
`docs/security/` holds the written side of the controls described on page 10:

| File | What it is |
| :--- | :--- |
| `sast-report.md` | The Semgrep run: rules, files, findings, what was fixed and why each remaining one is suppressed |
| `sast-results.json` | The raw Semgrep output behind that report |
| `dast/zap-auth-frontend.html`, `.json` | An authenticated OWASP ZAP scan of the frontend. Raw output only; there is no written DAST report yet |
| `logging-policy.md` | What the security log records and what it must never record |
| `data-classification.md` | Which data we hold and how sensitive it is |
| `vulnerability-management-and-sbom.md`, `sbom.json` | How dependency advisories are handled, and the generated SBOM |

### 2.4 Keeping this wiki up to date
Nothing checks the wiki against the code; we update it by hand. The PR template asks for build and lint to pass, no committed `.env`, and schema changes mirrored in `frontend/src/types`. It does not mention the wiki, so remember to update it when a PR changes an endpoint, a model or the ingestion flow.

---

## 3. How we work

- Feature branches from `main`, Conventional Commit messages, pull requests (see `CONTRIBUTING.md`).
- We try to get at least one teammate to review each PR. Nothing in the repository enforces this.
- Short team syncs when needed, and demos for the course milestones.
