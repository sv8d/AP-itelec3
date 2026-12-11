# IT Support Ticket Automation System (Activepieces)

A working automation that turns Google Form support requests into tracked tickets with email notifications.

## Live Components

| Component | Name / ID |
|---|---|
| Activepieces flow | **IT Support Ticket Processing** — `imyR2xpKuCNZ74kwMIRdo` |
| Published version | `YkR0kuk670frpZY9m34SX` (LOCKED, valid, ENABLED) |
| Project | `j6e667hoH3wbbT2V7Bt5X` (Simone's Project) |
| Google Form | **IT Support Request Form** — `1m9O9TW2rEXtIhQkK7wIe2rvcMl79HZmT-8xadzCRPIg` |
| Form link | https://docs.google.com/forms/d/e/1FAIpQLSfw_7zi2Hh3ndsdOaItmko8-q3G3kYhkRndBwLRrmG4_RURMg/viewform |
| Google Sheet | **IT Support Ticket Tracker** — `1NSpRb1gs_TAMSe1fdglrwUhP2j4rLmCjUOGVivOPGdo` |
| IT notification email | `itsimonemakinano@gmail.com` |

## How to Use

1. Share the Google Form link with employees.
2. Employee submits the form (name, email, category, title, description, priority required; other fields optional).
3. Activepieces generates a ticket ID (`IT-YYYY-NNNN`), writes a row to the tracker, and **sends two emails** (IT notification + employee confirmation).
4. Emails are **actually sent**: IT notification to `itsimonemakinano@gmail.com` and confirmation to the employee's Work Email. Verified in Gmail Sent (ticket `IT-2026-0003`).

## Workflow Steps

1. **Google Forms – New Response** (trigger)
2. **Google Sheets – Get All Rows** (reads existing tickets for ID generation)
3. **Code – Generate Ticket ID and email content** (unique ID + email bodies, base64url)
4. **Google Sheets – Add Row** (records ticket, status `Open`)
5. **Gmail – Notify IT department** (POST `/messages/send`)
6. **Gmail – Send employee confirmation** (POST `/messages/send`)

## Notes

- Gmail steps now **send real emails** (approved by user for the presentation). Earlier tests used drafts only.
- Google Forms trigger polls for new responses (a few minutes delay is normal).
- Ticket IDs are sequential and verified to increment: `IT-2026-0001` → `IT-2026-0002` → `IT-2026-0003` → `IT-2026-0004`.
- Priority handling: Urgent adds `[URGENT]` to the IT subject; High adds `[HIGH PRIORITY]`.

## Versions (Branch)
- **Version A (as-is):** flow `imyR2xpKuCNZ74kwMIRdo` — text screenshot field, emails sent.
- **Version B (with attachment):** flow `7M4TWmUr7xBdCH9StobSU`, published `MhLpgGcjcOviTqvu5rBvu` — Google Form file upload → Drive download → IT email with real MIME attachment (file bytes fetched from Drive's signed URL).
- **Version C (with Groq analysis):** flow `py0KT4UvjKqzP513052PA`, published `giEXSG4eqhyveWNzL725x` — Version B flow + a Groq "Ask AI" step (piece `@activepieces/piece-groq` v0.6.2) inserted after the trigger; Groq is advisory only (deterministic Code steps still win), but its analysis is appended to the IT notification email (`AI analysis`, `Coordinator note`, `Missing requirements`). A failure branch on "Record ticket in tracker" sends an alert email if the ledger write fails.

See `BRANCHES.md` for full details of all versions. Other docs: **`ACTIVEPIECES_GUIDE.md`** (what each piece does, technical details), `HOW_IT_WORKS_VERSION_A.md`, `HOW_IT_WORKS_VERSION_B.md`, `HOW_IT_WORKS_VERSION_C.md`, `HOW_IT_WORKS_PUBLISHING.md` (the separate AI-Powered Publishing Submission Automation), `flowchart.html`, `TESTING.md`, screenshots `flow-screenshot.jpeg` (A), `attachment-flow-screenshot.jpeg` (B). Version B flowchart and PPT are in `version-b-flowchart.html` and `it-support-ppt.html`; Version C flowchart and PPT are in `version-c-flowchart.html` and `it-support-ppt-version-c.html`.
