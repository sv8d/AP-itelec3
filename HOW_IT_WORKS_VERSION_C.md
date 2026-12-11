# How It Works — Version C (With Groq Analysis)

## Problem → Solution
Manual IT request handling (messaging/verbal) → centralized, automated ticket pipeline.

## Live Components
| Item | Value |
|---|---|
| Flow | **IT Support Ticket Processing (Version C — Groq Analysis)** — `py0KT4UvjKqzP513052PA` |
| Published version | `giEXSG4eqhyveWNzL725x` (ENABLED, LOCKED, valid) |
| Form | IT Support Request Form (With Attachment) — `1N51n7PUHCSOozglpuq1ummMCYn7jCdwVq6I7v8rAeOs` |
| Tracker | IT Support Ticket Tracker (With Attachment) — `1-eq5TiQDM1EVpCisCvLOafEucB58RDXxDjp4cngTdmI` |
| AI step | Groq `ask-ai` (`@activepieces/piece-groq` 0.6.2, model `openai/gpt-oss-120b`, connection `ag7iiCdiYT2kQXwlr8pPf`) |

## Architecture

```
Google Form submission (Version B form, with optional file upload)
        ↓
Trigger: Google Forms "New Response"
        ↓
Groq – Ask AI (new; inserted right after the trigger; analyzes the form answers)
        ↓
Google Sheets "Get All Rows" → existing ticket rows
        ↓
Code: compute next ID (max existing + 1) + extract uploaded file ID
        ↓
Google Drive "Download File" (only if a file was uploaded; returns a signed URL string)
        ↓
Code: fetch file bytes from the signed URL, base64-encode, build MIME attachment + email raws
        ↓
Google Sheets "Add Row" → Tracker (status = Open)
        ↳ on failure: Code (build alert email) → Gmail (alert to IT)
        ↓
Gmail: IT notification (sent, with attachment if any)
        ↓
Gmail: Employee confirmation (sent)
```

## Step Details

### 1. Trigger — Google Forms (Version B form, piece `new_response`)
- Form ID: `1N51n7PUHCSOozglpuq1ummMCYn7jCdwVq6I7v8rAeOs`, `run_on: new_only`
- Output: `answers` keyed by question ID:
  - `49b02555` Full Name · `26463ed2` Work Email · `107c1a27` Department
  - `5609ee39` Issue Category · `0fb97079` Issue Title · `10a5a139` Description
  - `7f710c42` Priority · `2fd20311` Device · `24bcfc89` Screenshot info
- Also contains `fileUploadAnswers.answers[0]` with `fileId` and original `fileName`.

### 2. Groq – Ask AI (new)
- Piece: `@activepieces/piece-groq` v0.6.2, action `ask-ai`, model `openai/gpt-oss-120b`, connection `ag7iiCdiYT2kQXwlr8pPf`.
- Prompt adapted to the Version B form question IDs (Full Name, Work Email, Department, Issue Category, Issue Title, Description, Priority, Device, Screenshot) and asks for JSON: `submission_status`, `complete`, `missing_requirements`, `coordinator_summary`.
- Output quirk: Groq returns `[{ "Think": null, "Content": "<JSON string>" }]`.
- **Groq is advisory only**: the deterministic Code steps still validate and win.

### 3. Get All Rows — Google Sheets
- Reads the tracker; returns `[{row, values:{"Ticket ID": ...}}, ...]`
- `first_row_headers: true`

### 4. Code — Generate Ticket ID + extract uploaded file ID (Deno)
- Parses rows (handles `values['Ticket ID']`), finds max existing sequence, outputs `IT-<year>-<NNNN>`.
- Maps all form answers into structured fields (including the uploaded file ID/name).

### 5. Google Drive – Download supporting file from Drive
- Takes the file ID; returns a **signed URL string** (not raw bytes).

### 6. Code – Fetch file bytes from the signed URL, build MIME attachment + base64url raw
- `await fetch(url)`s the signed URL, base64-encodes the real file bytes, builds a multipart MIME message with `Content-Disposition: attachment` (filename from the form answer, fallback `supporting-file.<ext>`), base64url-encodes both emails for the Gmail API.
- **Groq output is consumed here**: the step receives `groq: {{groq['output']}}`, parses `groq[0].Content` as JSON, and appends to the IT notification body: `AI analysis: <submission_status>` (always), `Coordinator note: <coordinator_summary>` (when non-empty), and `Missing requirements: <list>` (when non-empty) — both with and without an attachment. If Groq fails or returns invalid JSON, the email is sent unchanged.

### 7. Gmail – Custom API Call (actual send) — IT notification (with attachment)
- POST `https://gmail.googleapis.com/gmail/v1/users/me/messages/send`
- Body: `{data:{raw:"<base64url>"}}` (the send endpoint requires raw at the top level)
- Verified for Version B; unchanged in Version C.

### 8. Add Row — Google Sheets
- 12 columns: Ticket ID, Date Submitted, Employee Name, Employee Email, Department, Issue Category, Issue Title, Issue Description, Priority, Device, Status (`Open`), Last Updated.
- `continueOnFailure` is enabled: if the sheet write fails, the flow continues to the employee confirmation. To avoid a silent loss, the Failure branch runs `alert_code` (Code: builds a base64url alert email from step_2's ticket/title/employee/priority) → `alert_send` (Gmail Custom API): you receive `[ALERT] Ticket not recorded in tracker: <ID>` so the ticket can be recorded manually.

### 9. Gmail – Custom API Call (actual send) — Employee confirmation
- POST `https://gmail.googleapis.com/gmail/v1/users/me/messages/send`
- Body: `{data:{raw:"<base64url>"}}`

## Version C — With Groq Analysis (extra step)
1. The Version B form is reused (with the file upload question).
2. A new **Groq – Ask AI** step is inserted right after the trigger.
3. The Groq prompt is adapted to the Version B form question IDs (Full Name, Work Email, Department, Issue Category, Issue Title, Description, Priority, Device, Screenshot) and asks for JSON: `submission_status`, `complete`, `missing_requirements`, `coordinator_summary`.
4. Groq is **advisory only**: the deterministic Code steps (ticket ID generation, email building) still validate and win.
5. The Groq analysis is still put to use: the IT notification email gets an `AI analysis` line plus the coordinator summary and missing requirements, so the AI's judgment is visible to IT without overriding anything.
6. The rest of the Version B pipeline (Drive download, MIME attachment, Gmail sends) is unchanged.
7. The ledger write ("Record ticket in tracker") keeps continue-on-failure, but its Failure branch sends an alert email with the ticket details, so a failed write is never silent.

## Plain-Language Walkthrough (no automation background needed)

Think of the flow as an **assembly line**. A form submission is the raw material that enters at one end; two finished emails and a tracked ticket come out the other end. Each "step" is one worker at the line doing exactly one task, then handing the result to the next worker.

### Step 1 — The trigger: "New Response" (Google Forms)
**The doorbell of the whole system.**
Activepieces is connected to your Google Form and checks it every few minutes: "Did anyone submit something new?" When someone does, the trigger copies all the answers (name, email, issue, priority, the uploaded file…) and starts the assembly line. Nothing happens until a form is submitted.

### Step 2 — Ask AI (Groq) 🧠
**A smart assistant that reads the request before anyone else.**
Groq is an AI service. We hand it the form answers with an instruction sheet: "Read this IT request and reply with a short JSON summary: is it complete? what's missing? one or two sentences describing it."
It's like a receptionist who reads the request and scribbles a quick note on a sticky pad:
- Is anything important missing?
- A one-line summary of what the person needs.

That sticky note travels with the ticket. (It's a *helper*, not a boss: the next steps do the real, exact work. The AI's note just gets added to the IT email later.)

### Step 3 — Read existing tickets (Google Sheets)
**Opening the ledger.**
There's a spreadsheet that acts as the ticket registry. This step reads the whole sheet so the system knows what has already been issued (e.g., the last ticket was IT-2026-0012). Why? To give the new ticket the *next* number instead of a random one.

### Step 4 — Generate Ticket ID and file ID (Code)
**A tiny calculator that does exact math.**
This is a "Code" step: a short program, not a person. It:
1. Looks at the registry, finds the highest number, and adds 1 → `IT-2026-0013`.
2. Pulls out the details from the form answers (name, email, priority…).
3. If a file was uploaded, extracts its **file ID** (the file's "serial number" in Google Drive).
4. Writes the subject and body of both emails.

It's like a clerk stamping the request with a unique ticket number and preparing two draft letters.

### Step 5 — Download supporting file from Drive
**Fetching the parcel from the warehouse.**
If the employee attached a screenshot, Google Drive holds it. This step takes the file ID and asks Drive: "Please give me this file." Drive answers with a **signed link** (a private URL) to the file.

If there was **no upload**, this step fails quietly, and the line keeps moving (that's intentional: the file is optional).

### Step 6 — Build IT email with attachment (Code)
**The envelope stuffer.**
Another short program. It:
1. Follows the signed link from Step 5 and downloads the actual file bytes (the image itself).
2. Turns the file into text-safe format (base64) so it can travel inside an email.
3. Assembles the full email: recipient, subject, body, and the attachment glued in.
4. Also reads the AI's sticky note from Step 2 and adds it to the IT email body:
   - `AI analysis: Complete`
   - `Coordinator note: …`
   - (`Missing requirements: …` only if something important was missing)

If no file existed, it builds the same email without an attachment.

### Step 7 — Send IT notification (Gmail)
**Putting the first letter in the mailbox.**
This hands the finished IT email to Gmail and actually sends it to `itsimonemakinano@gmail.com`. The IT person receives: all ticket details, the AI's summary, and the attached screenshot if there was one.

### Step 8 — Record ticket in tracker (Google Sheets)
**Writing in the ledger.**
A new row is added to the spreadsheet: Ticket ID, date, employee, email, department, category, title, description, priority, device, status `Open`, last updated. Now the ticket officially exists and can be followed.
If the ledger write fails, the flow doesn't stop (the employee still gets the receipt) — but an **alert email** is sent to you with the ticket details so you can record it by hand.

### Step 9 — Send employee confirmation (Gmail)
**The receipt for the customer.**
The second email, built back in Step 4, is sent to the employee's address: "Your request IT-2026-0013 was received. The IT department will review it."

### In one sentence
A form comes in → an AI assistant summarizes it → a program assigns a ticket number → the attached file is fetched and packed into an email → IT gets the email (details + AI note + attachment) → the ticket is logged in the sheet → the employee gets a confirmation.

Every step passes its result to the next, like a relay race — and the AI note rides along until it's dropped into IT's inbox.

## Why This Design
- Groq adds semantic judgment (completeness, summary) but does not override deterministic validation.
- Native pieces only (Google Forms, Sheets, Drive, Gmail, Groq) — no extra services.
- Deterministic ID generation from the tracker avoids random collisions (verified increment up to `IT-2026-0013`).
- Continue-on-failure keeps the run finishing (the employee always gets a receipt), while the Failure-branch alert on the ledger write covers the one step whose failure would otherwise be silent.
- Emails are sent after explicit user approval; drafts were used during testing.
- All data is visible in one sheet for IT tracking.
