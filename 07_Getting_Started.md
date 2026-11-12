How to get the project running on your own machine.

## 1. What you need

- Node.js (CI uses 22) and npm
- A MongoDB database (we use MongoDB Atlas). You need the connection string.
- Optional, only for specific features:
  - a Google Cloud project with Vertex AI, to run the extraction
  - an SMTP account, to send emails
  - a Google OAuth client, for "Log in with Google"

The app starts without the optional parts. Email is skipped if `SMTP_HOST` is empty, and Google login just reports that it is not configured.

## 2. Install

From the repo root:

```bash
npm install
```

## 3. Backend config

```bash
cp backend/.env.example backend/.env
```

Fill in at least `MONGODB_URI`.

> **Careful with blank lines.** `.env.example` has some lines with no value (`PORT=`, `NODE_ENV=`, `CORS_ORIGIN=`, `AUTH_COOKIE_NAME=`). The backend reads a blank value as an empty string, not as "not set", so the defaults are not used. As far as we can tell from `config/env.ts` this can give a wrong port, no allowed CORS origin and an empty cookie name. Either delete those lines or fill them in:
>
> ```
> PORT=4000
> NODE_ENV=development
> CORS_ORIGIN=http://localhost:3000
> AUTH_COOKIE_NAME=tm_token
> ```

`JWT_SECRET` has a development fallback, but in production the server refuses to start without it.

## 4. Frontend config

```bash
cp frontend/.env.example frontend/.env.local
```

```
NEXT_PUBLIC_API_URL=http://localhost:4000/api
AUTH_COOKIE_NAME=tm_token
```

`AUTH_COOKIE_NAME` must be the same as in the backend. The frontend stops with "Missing required environment variable" if either value is empty. `ADMIN_SESSION_SECRET` is optional in development.

## 5. Run

In two terminals:

```bash
npm run dev:backend     # http://localhost:4000
npm run dev:frontend    # http://localhost:3000
```

Check the API with `http://localhost:4000/api/health`, which should return `{ "ok": true }`.

## 6. Sample data and an admin account

Backend scripts are run with `--workspace backend`:

```bash
npm run seed --workspace backend
```

This loads the sample TORs. It does not delete anything unless you add `-- --fresh`.

To create an admin, put `ADMIN_EMAIL` and `ADMIN_PASSWORD` (and optionally `ADMIN_NAME`) in `backend/.env`, then:

```bash
npm run seed:admin --workspace backend
```

Or promote someone who already registered: `npm run seed:admin --workspace backend -- --promote you@example.com`. Then log in at `/admin/login`. After seeding you can delete `ADMIN_PASSWORD` from the file.

Normal users register at `/signup`, then fill in their company at `/company-setup`. The company profile is what the qualification check uses.

## 7. Optional features

| Feature | What to set |
| :--- | :--- |
| Extraction with Gemini | `VERTEX_PROJECT_ID`, `VERTEX_REGION`, `EXTRACTION_MODEL` (a Gemini model name), and log in once with `gcloud auth application-default login`. **Set `EXTRACTION_MODEL`: the default in `.env.example` is `claude-opus-5`, which will not work.** |
| Feed ingestion | `EGP_DEPT_ID` (see page 08) |
| Email | `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `APP_URL` |
| Google login | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `<APP_URL>/auth/google/callback` as an authorized redirect URI in Google Cloud Console |

## 7.1 Turning off the background jobs

The API process runs the deadline reminders (hourly) and the digest emails (every 15 minutes). Set `DEADLINE_REMINDERS_ENABLED=false` or `DIGESTS_ENABLED=false` if you don't want them while developing.

## 8. Tests

```bash
npm test
```

This runs the tests of both workspaces. They do not use your database; the few that need MongoDB start an in-memory one.

## 9. Common problems

| Problem | Likely cause |
| :--- | :--- |
| Backend exits with "Missing required environment variable: MONGODB_URI" | `backend/.env` missing or `MONGODB_URI` empty |
| Frontend fails with "Missing required environment variable" | `NEXT_PUBLIC_API_URL` or `AUTH_COOKIE_NAME` empty in `frontend/.env.local` |
| The browser blocks API calls | `CORS_ORIGIN` is empty or does not match the frontend URL |
| You are logged in but still treated as signed out | The cookie name differs between `backend/.env` and `frontend/.env.local` |
| Extraction fails on every announcement | `EXTRACTION_MODEL` still set to the Claude default, or no Google credentials |
| `npm run ingest` says "EGP_DEPT_ID must be set" | Set `EGP_DEPT_ID` in `backend/.env` |
| Ingest finds nothing | You ran it outside 17:01–08:29 ICT |
| No emails | `SMTP_HOST` is empty (this is skipped on purpose) |
