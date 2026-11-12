How to bring announcements in from the e-GP feed and what to check afterwards. For how it works inside, see page 02.

## 1. Before you run it

- `backend/.env` needs `MONGODB_URI`, `EGP_DEPT_ID`, `VERTEX_PROJECT_ID` and `EXTRACTION_MODEL` (a Gemini model name), and you need Google credentials (`gcloud auth application-default login`). See page 07.
- `EGP_DEPT_ID` is the 4-digit e-GP agency code for the agency you want. The comment in `backend/.env.example` says where to look it up. The ingest stops with an error if it is empty.
- The feed is only served **17:01–08:29 ICT**. Outside that time the command prints a warning and carries on, but you will get an empty result.
- The Gemini calls are the part that costs money. Do a `--dry-run` first when you go back many days.

## 2. Commands

Run from the repo root. On macOS/Linux:

```bash
npm run ingest --workspace backend -- --days 3
```

On PowerShell, quote the separator: `npm run ingest --workspace backend "--" --days 3`.

| Flag | What it does |
| :--- | :--- |
| _(none)_ | All announcement types, a single query per type (the feed answers with its own default window, and at most 20 items per day) |
| `--days N` | One query per type per day for the last N days. Use 2–3 for a nightly run. Use 30 or more only for a one-off catch-up, and `--dry-run` it first because old tenders usually have closed already. |
| `--offset N` | Skip the most recent N days (to continue a long catch-up) |
| `--dry-run` | Show what would happen, change nothing |
| `--all` | Also keep announcements whose title does not look like software (they are skipped by default) |
| `--force` | Re-extract announcements that are already stored |
| `--types B0,D0` | Only these announcement types |
| `--only 123,456` | Only these project numbers |

## 3. What happens to each project

1. The title is checked. Non-software projects are skipped unless you used `--all`.
2. If the project is already stored, only what changed is updated, and for cancel/award notices that is just the status.
3. If it is new, the tender PDF is downloaded and sent to Gemini. A project is only created from a B0 tender document.
4. The result is saved as a draft (`tordrafts`). It is published to `/browse` automatically if auto-approve is on, its confidence is at or above the threshold, and the project has a D0/D2 invitation. Otherwise an admin reviews it at `/admin/tor-review`.

If one announcement fails (broken PDF, model error), the run prints a warning and goes on to the next one.

## 4. Why can't I see a TOR in Browse?

| What you see | Reason | What to do |
| :--- | :--- | :--- |
| It is not there at all | Title did not look like software, so it was skipped | Run with `--all` (and maybe `--force`) |
| It is not there at all | The project never had a B0 tender document in the feed | Nothing to do; it is not created without one |
| It is in the drafts list as `need-review` | Confidence below the threshold | Review and publish it in `/admin/tor-review` |
| It is `auto-approved` but not in Browse | No D0/D2 invitation yet, so it cannot be published | Wait for the invitation to show up in a later run, or run `npm run publish:approved --workspace backend` once it has one |
| It is in Browse but missing under "open only" | The deadline has passed, or the status is cancelled/awarded | Expected |
| Admin edits got overwritten after a re-extract | Field locking is not finished (see page 01) | Re-apply the edit |

## 5. Useful follow-up commands

All use `--workspace backend`, and most accept `-- --dry-run`.

| Command | When to use it |
| :--- | :--- |
| `npm run publish:approved` | Publish auto-approved drafts that never reached Browse |
| `npm run reextract` | Run the extraction again on documents already on file |
| `npm run age:status` | Close TORs whose deadline has passed (the ingest does this at the end too) |
| `npm run walk:feed` | Check how far back the feed answers (a diagnostic; it does not run the extraction) |
| `npm run report:announcements` | Count the stored announcements by type |

The rest are one-off fix-up scripts; see page 03.

## 6. Running it on a schedule

The repo has a Windows wrapper, `backend/scripts/ingest-cron.ps1`, which runs the plain `npm run ingest` command (no flags) and keeps a dated log in `backend/logs`. The comments in that file show how to register it with Task Scheduler at 18:00 and 07:00. On another system, schedule the same command inside the 17:01–08:29 window with your own tool; and consider adding `--days 2`, because the wrapper does not.
