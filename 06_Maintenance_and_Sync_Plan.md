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

---

## 2. Checks

### 2.1 CI
`.github/workflows/ci.yml` runs on pushes to `main` and on pull requests:

- **Frontend:** `npm ci`, `next typegen`, `tsc --noEmit`, lint, build.
- **Backend:** `npm ci`, `tsc --noEmit`, lint, build.
- **Secret scan:** fails if a `.env` file is tracked, then runs gitleaks over the whole history.

**CI does not run `npm test`.** The tests are run locally. We have not checked whether `main` is protected so that failing checks block merging.

### 2.2 Tests
`npm test` at the root runs the tests in both workspaces. The backend has 29 test files (qualification, taxonomy, extraction schema, announcement planning, filters, digests, notifications, auth and more); the frontend has 4. Tests that need MongoDB use `mongodb-memory-server` (`backend/tests/helpers/memory-db.ts`).

A few tests catch drift between code and schemas:
- `qualification-taxonomy.test.ts`: every qualification key has a taxonomy entry, every criteria type is a key, and every profile field is a real path on the `Company` model.
- `extract-schema.test.ts`: the extraction schema renders to a JSON Schema with the expected fields (it does not call Gemini).
- `qualification-keys.test.ts`: Thai requirement wording is classified to the right key.

### 2.3 Keeping this wiki up to date
Nothing checks the wiki against the code; we update it by hand. The PR template asks for build and lint to pass, no committed `.env`, and schema changes mirrored in `frontend/src/types`. It does not mention the wiki, so remember to update it when a PR changes an endpoint, a model or the ingestion flow.

---

## 3. How we work

- Feature branches from `main`, Conventional Commit messages, pull requests (see `CONTRIBUTING.md`).
- We try to get at least one teammate to review each PR. Nothing in the repository enforces this.
- Short team syncs when needed, and demos for the course milestones.
