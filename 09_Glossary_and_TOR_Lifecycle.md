Words and codes used in the project, and how a TOR moves from an announcement to what a user sees.

## 1. The life of a TOR

A project is announced several times. Each announcement has a code (`anounceType` in the feed). The ones we use:

| Code | Thai name | What it is | What we do with it |
| :--- | :--- | :--- | :--- |
| `P0` | แผนการจัดซื้อจัดจ้าง | Procurement plan | Only recorded as history. A project is not created from it. |
| `15` | ประกาศราคากลาง | Median price notice | Small model call that reads the median price, only for a project we already have. |
| `B0` | ร่างเอกสารประกวดราคา | Draft tender document | **Creates the project.** Has the bidder qualifications but no closing date. |
| `D0` | ประกาศเชิญชวน | Invitation to bid | Two pages, gives the deadline. Status becomes `open`. |
| `D2` | เปลี่ยนแปลงประกาศเชิญชวน | Change to the invitation | Status becomes `changed` (bidding is still open). |
| `D1` | ยกเลิกประกาศเชิญชวน | Invitation cancelled | Status becomes `cancelled`. |
| `W0` | ประกาศรายชื่อผู้ชนะ | Winner announced | Status becomes `awarded`. |
| `W1` | ยกเลิกประกาศผู้ชนะ | Winner notice cancelled | Status becomes `winner-cancelled`. |
| `W2` | เปลี่ยนแปลงประกาศผู้ชนะ | Winner notice changed | Status becomes `winner-revised`. |

```mermaid
flowchart LR
    B0["B0 tender<br/>(qualifications, no deadline)"] --> Draft["Saved as a TorDraft"]
    Draft --> D0["D0 invitation arrives<br/>(gives the deadline)"]
    D0 --> Pub["Published to /browse<br/>status: open"]
    Pub --> Soon["7 days before the deadline:<br/>closing-soon"]
    Soon --> Closed["Deadline passes: closed"]
    Pub --> Out["D1 cancelled, W0 awarded,<br/>W1 / W2 winner notices"]
```

Things to know:
- A draft is only published once it has a D0 (or D2). Until then it waits, even with a high confidence score.
- Cancel/award statuses are final. A deadline passing, or an old D0 still in the feed, does not change them.
- D2 (`changed`) keeps bidding open, so its deadline runs out like an `open` one.
- `closing-soon` is set within 7 days of the deadline, and `closed` once it has passed (`npm run age:status`, which the ingest also runs at the end).
- The reminder emails (7 days, 3 days, 24 hours before the deadline) only go out for `open` and `closing-soon` TORs.

## 2. Status values (`Tor.status`)

| Status | Meaning |
| :--- | :--- |
| `draft` | Before bidding opens (declared in the schema, used by the timeline on the frontend) |
| `open` | Invitation published, bidding open |
| `closing-soon` | Open, deadline within 7 days |
| `changed` | Invitation was changed (D2); bidding still open |
| `closed` | Deadline passed |
| `cancelled` | Invitation cancelled (D1) |
| `awarded` | Winner announced (W0) |
| `winner-cancelled`, `winner-revised` | Winner notice cancelled or changed (W1, W2) |

Only `open` and `closing-soon` count as biddable (match notifications and the "open only" filter use them).

## 3. Draft review status (`TorDraft.reviewStatus`)

| Value | Meaning |
| :--- | :--- |
| `need-review` | Waiting for an admin (confidence was below the threshold, or auto-approve is off) |
| `auto-approved` | Confidence reached the threshold. Published once it has a D0/D2. |
| `approved` | An admin reviewed it. Later extractions keep this status. |

## 4. Qualification terms

| Term | Meaning |
| :--- | :--- |
| Requirement / row | One qualification clause of a TOR, with its Thai and English text |
| `key` | The kind of requirement: `registered-capital`, `past-contract`, `certification`, `egp-registered`, `not-blacklisted`, `company-size`, `specialization`, or `manual` (no automatic check) |
| Row status | `passed`, `failed`, `insufficient-data` (the profile is missing what the check needs), or `manual-review` (needs a person) |
| `eligible` | True when the company passes every automatically checked requirement and none is missing data. Used by the browse filter and the "new match" notification. **Self-check answers never change it.** |
| `readyToBid` | Every requirement is accounted for, either checked by the system or confirmed by the bidder. This is what the TOR detail page shows. |
| Self-check | The bidder answers Yes/No for a requirement the system cannot check |
| Stale | A self-check answer given for an earlier version of the requirement. It is ignored and the bidder has to answer again. |
| Fingerprint | First 16 characters of a SHA-1 of the requirement's key, criteria and Thai text. Used to notice that a requirement changed. |
| Deal-breaker | A company that met the TOR's requirements before now fails one in the new version (the alert is `deal-breaker`) |

## 5. Other words

| Term | Meaning |
| :--- | :--- |
| TOR | Terms of Reference (ขอบเขตของงาน), the document describing the work and the bidder requirements |
| e-GP | Thailand's electronic government procurement system |
| CGD | Comptroller General's Department (กรมบัญชีกลาง), which publishes the RSS feed |
| BMA | Bangkok Metropolitan Administration, the agency whose announcements we read |
| `announcementNo` | The project number (เลขที่โครงการ). It identifies a TOR in both `tordrafts` and `tors`. |
| Median price (ราคากลาง) | The reference price published for a project |
| `sourceUrl` | Where "ดูหน้าต้นฉบับ" sends the user: the agency's own page for the project when we could find it, otherwise the invitation or document link from the feed (ADR-007) |
| `softwareRelated` | Whether the title looks like software work (a title heuristic, can be wrong) |
| `aiConfidence` | The model's own confidence in an extraction, 0–100. It is a rough signal, not a measured accuracy. |
| Auto-approve threshold | Admin setting at `/admin/settings` (50–100, default 90) |
| BFF | Backend-for-frontend: the Next.js server code that calls the Express API on the user's behalf |
| Project scale | `SMALL`, `MEDIUM`, `LARGE` or `ENTERPRISE`, filled in by the model during extraction |
| Procurement method | `e-bidding`, `e-market`, `selective`, `specific` or `price-agreement` |
| Notification categories | `match`, `high-budget` (budget above ฿10M), `deal-breaker`, `deadline`, `system` |
