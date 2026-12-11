# How It Works — Version B (With Attachment)

## Problem → Solution
Manual IT request handling (messaging/verbal) → centralized, automated ticket pipeline.

## Architecture

```
Google Form submission (Version B form, with optional file upload)
        ↓
Trigger: Google Forms "New Response"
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

### 2. Get All Rows — Google Sheets
- Reads the tracker; returns `[{row, values:{"Ticket ID": ...}}, ...]`
- `first_row_headers: true`

### 3. Code — Generate Ticket ID + extract uploaded file ID (Deno)
- Parses rows (handles `values['Ticket ID']`), finds max existing sequence, outputs `IT-<year>-<NNNN>`.
- Maps all form answers into structured fields (including the uploaded file ID/name).

### 4. Google Drive – Download supporting file from Drive
- Takes the file ID; returns a **signed URL string** (not raw bytes).

### 5. Code — Fetch file bytes from the signed URL, build MIME attachment + base64url raw
- `await fetch(url)`s the signed URL, base64-encodes the real file bytes, builds a multipart MIME message with `Content-Disposition: attachment` (filename from the form answer, fallback `supporting-file.<ext>`), base64url-encodes both emails for the Gmail API.

### 6. Gmail – Custom API Call (actual send) — IT notification (with attachment)
- POST `https://gmail.googleapis.com/gmail/v1/users/me/messages/send`
- Body: `{data:{raw:"<base64url>"}}` (the send endpoint requires raw at the top level)
- Verified: IT email in Gmail Sent with the real attachment (ticket `IT-2026-0005`).

### 7. Add Row — Google Sheets
- 12 columns: Ticket ID, Date Submitted, Employee Name, Employee Email, Department, Issue Category, Issue Title, Issue Description, Priority, Device, Status (`Open`), Last Updated.

### 8. Gmail – Custom API Call (actual send) — Employee confirmation
- POST `https://gmail.googleapis.com/gmail/v1/users/me/messages/send`
- Body: `{data:{raw:"<base64url>"}}`
- Verified: employee confirmation in Gmail Sent.

## Version B — How the Attachment Works (extra steps)
1. The copy of the form has a **File upload** question (optional, max 10 MB).
2. The trigger output contains `fileUploadAnswers.answers[0].fileId` and the original filename.
3. **Google Drive "Download File"** takes that file ID and returns a **signed URL string** (not raw bytes).
4. A **Code** step `await fetch(url)`s that signed URL, base64-encodes the real file bytes, builds a multipart MIME message with `Content-Disposition: attachment`, and base64url-encodes the whole message.
5. **Gmail Custom API Call** sends it via `/messages/send`.
- Important fixes learned: attaching the signed URL string itself produced a tiny corrupted file; the bytes must be fetched. Filenames come from the form answer, with `supporting-file.<ext>` as fallback.

## Why This Design
- Native pieces only (Google Forms, Sheets, Drive, Gmail) — no extra services.
- Deterministic ID generation from the tracker avoids random collisions (verified increment up to `IT-2026-0004`).
- The Drive signed URL must be fetched to get the real file bytes; attaching the URL text itself produced a tiny corrupted file.
- Emails are sent after explicit user approval; drafts were used during testing.
- All data is visible in one sheet for IT tracking.
