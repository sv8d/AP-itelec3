# Versions (Branch) of the IT Support Automation

## Version A — Original (as-is)
| Item | Value |
|---|---|
| Flow | **IT Support Ticket Processing** — `imyR2xpKuCNZ74kwMIRdo` |
| Published version | `YkR0kuk670frpZY9m34SX` (ENABLED, LOCKED, valid) |
| Form | IT Support Request Form — `1m9O9TW2rEXtIhQkK7wIe2rvcMl79HZmT-8xadzCRPIg` |
| Form link | https://docs.google.com/forms/d/e/1FAIpQLSfw_7zi2Hh3ndsdOaItmko8-q3G3kYhkRndBwLRrmG4_RURMg/viewform |
| Tracker | IT Support Ticket Tracker — `1NSpRb1gs_TAMSe1fdglrwUhP2j4rLmCjUOGVivOPGdo` |
| Screenshot field | **Text** (paste a link/description) |
| Emails | Sent via `/messages/send` (no attachment) |

## Version B — With Attachment Support
| Item | Value |
|---|---|
| Flow | **IT Support Ticket Processing (With Attachment)** — `7M4TWmUr7xBdCH9StobSU` |
| Published version | `MhLpgGcjcOviTqvu5rBvu` (ENABLED, LOCKED, valid) — re-published by user; audited and working |
| Form | IT Support Request Form (With Attachment) — `1N51n7PUHCSOozglpuq1ummMCYn7jCdwVq6I7v8rAeOs` |
| Form link | https://docs.google.com/forms/d/e/1FAIpQLScRj-qlAHpRRPGJ7JoJ3vEle_U9sCOqt6ajhV20lZX-z597Ew/viewform |
| Tracker | IT Support Ticket Tracker (With Attachment) — `1-eq5TiQDM1EVpCisCvLOafEucB58RDXxDjp4cngTdmI` |
| Screenshot field | **File upload** (optional, max 10 MB) |
| Emails | IT notification includes the file as a real MIME attachment, named after the uploaded file (fallback `supporting-file.<ext>`) |

### Version B flow steps
1. Google Forms – New Response
2. Google Sheets – Read existing tickets (for ID)
3. Code – Generate Ticket ID + extract uploaded file ID
4. Google Drive – Download supporting file from Drive (continues even if none)
5. Code – Fetch file bytes from the signed URL, build MIME attachment + base64url raw
6. Gmail – Send IT notification with attachment (`/messages/send`)
7. Google Sheets – Record ticket in tracker
8. Gmail – Send employee confirmation

### Testing status
- Valid flow, published, Test Flow run **SUCCEEDED**.
- No-file path: Drive step fails gracefully (continueOnFailure) and emails still send.
- Attachment path: Drive piece enforces a **10 MB** file limit; files under that are base64-encoded into the multipart email.
- Bug fixed (real cause): the Drive `read-file` action returns a **signed URL string**, not base64 bytes. The Code step now `fetch()`es that URL, base64-encodes the actual file bytes, and embeds them in the MIME message.
- **Final verification (run `LzJCuR694YB8gRdVPSWAs`, ticket IT-2026-0005):** all 8 steps SUCCEEDED; the IT email in Gmail Sent has one attachment with the original filename and it **previews as a valid image** (previously the 201 B URL text was attached and appeared corrupted).

### Notes
- Both flows are independent; the original was not modified.
- Use Version B form for the attachment demo, Version A form for the simple demo.
- Screenshots: `flow-screenshot.jpeg` (A), `attachment-flow-screenshot.jpeg` (B).

## Version C — With Groq Analysis
| Item | Value |
|---|---|
| Flow | **IT Support Ticket Processing (Version C — Groq Analysis)** — `py0KT4UvjKqzP513052PA` |
| Published version | `giEXSG4eqhyveWNzL725x` (ENABLED, LOCKED, valid) |
| Form | Version B form (with attachment) — `1N51n7PUHCSOozglpuq1ummMCYn7jCdwVq6I7v8rAeOs` (same as Version B) |
| Tracker | Same as Version B — `1-eq5TiQDM1EVpCisCvLOafEucB58RDXxDjp4cngTdmI` |
| Groq step | Piece `@activepieces/piece-groq` v0.6.2, action `ask-ai`, model `openai/gpt-oss-120b`, connection `ag7iiCdiYT2kQXwlr8pPf` |

### Version C flow steps
1. Google Forms – New Response (Version B form)
2. Groq – Ask AI (new; inserted after the trigger; analyzes the form answers; returns JSON: `submission_status`, `complete`, `missing_requirements`, `coordinator_summary`)
3. Google Sheets – Read existing tickets (for ID)
4. Code – Generate Ticket ID + extract uploaded file ID
5. Google Drive – Download supporting file from Drive (continues even if none)
6. Code – Fetch file bytes from the signed URL, build MIME attachment + base64url raw
7. Gmail – Send IT notification with attachment
8. Google Sheets – Record ticket in tracker
9. Gmail – Send employee confirmation

### Version C design rules
- Groq is **advisory only**: the deterministic Code steps (ticket ID generation, email building) still validate and win.
- The Groq prompt is adapted to the Version B form question IDs (Full Name, Work Email, Department, Issue Category, Issue Title, Description, Priority, Device, Screenshot).
- Groq output quirk: it returns `[{ "Think": null, "Content": "<JSON string>" }]`, so the JSON is read from `output[0].Content`.
- **Groq output is wired into the IT email**: step_4 ("Build IT email with attachment") receives `groq: {{groq['output']}}` and appends to the IT notification body: `AI analysis: <submission_status>` (always), `Coordinator note: <coordinator_summary>` (when non-empty), and `Missing requirements: <list>` (when non-empty) — both with and without an attachment. If Groq fails or returns invalid JSON, the email is sent unchanged (the try/catch ignores it).
- The Groq prompt requires `coordinator_summary` to be 1–2 sentences and never empty, so the note is always visible in the email.
- **Failure alert on the ledger write:** "Record ticket in tracker" keeps `continueOnFailure`, but its Failure branch now runs `alert_code` (Code: builds a base64url alert email with the ticket ID/title/employee/priority) → `alert_send` (Gmail Custom API): if the Google Sheets row fails, an alert email `[ALERT] Ticket not recorded in tracker: <ID>` is sent to `itsimonemakinano@gmail.com`, then the flow continues to the employee confirmation.
- The rest of the Version B pipeline (Drive download, MIME attachment, Gmail sends) is unchanged.

### Testing status
- Valid flow, published, all steps valid.
- Groq connection (`ag7iiCdiYT2kQXwlr8pPf`) confirmed present in the flow's version connections.
- step_4 code logic unit-tested locally (Node) with a mock Groq output: the coordinator note and missing requirements are appended correctly; no-attachment path also includes them.
- No live end-to-end run yet (needs a form submission + live Groq API call).

### Notes
- Version C was created by duplicating the Version B flow and inserting the Groq step between the trigger and "Read existing tickets".
- Use Version B form for the attachment demo, Version A form for the simple demo.
- Screenshots: `flow-screenshot.jpeg` (A), `attachment-flow-screenshot.jpeg` (B). Version B flowchart: `version-b-flowchart.html`; presentation: `it-support-ppt.html`.
