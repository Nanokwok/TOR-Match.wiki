How to get the project running on your own machine.

> `README.md` in the repository covers the same ground as a step-by-step install guide, including the production build and the troubleshooting table. This page is the shorter version plus the things that catch people out. If the two ever disagree, the README is the one kept next to the code.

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

`AUTH_COOKIE_NAME` must be the same as in the backend, and it is the **plain** name: in production both sides add the `__Host-` prefix themselves. The frontend stops with "Missing required environment variable" if either value is empty.

Two more, both optional in development:

- `ADMIN_SESSION_SECRET` — required in production; without it the app refuses to sign or accept an admin session.
- `USER_SESSION_SECRET` — signs the user session cookie. It falls back to `JWT_SECRET` and then to `ADMIN_SESSION_SECRET`, so in production one of the three has to be set.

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
