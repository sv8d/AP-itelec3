# How It Works — Version A (Original)

## Problem → Solution
Manual IT request handling (messaging/verbal) → centralized, automated ticket pipeline.

## Architecture

```
Google Form submission
        ↓
Trigger: Google Forms "New Response"
        ↓
Google Sheets "Get All Rows" → existing ticket rows
        ↓
Code: compute next ID (max existing + 1) + build email content
        ↓
Google Sheets "Add Row" → Tracker (status = Open)
        ↓
Gmail: IT notification (sent)
        ↓
Gmail: Employee confirmation (sent)
```

## Step Details

### 1. Trigger — Google Forms (piece `new_response`)
- Form ID: `1m9O9TW2rEXtIhQkK7wIe2rvcMl79HZmT-8xadzCRPIg`, `run_on: new_only`
- Output: `answers` keyed by question ID:
  - `49b02555` Full Name · `26463ed2` Work Email · `107c1a27` Department
  - `5609ee39` Issue Category · `0fb97079` Issue Title · `10a5a139` Description
  - `7f710c42` Priority · `2fd20311` Device · `24bcfc89` Screenshot info

### 2. Get All Rows — Google Sheets
- Reads the tracker; returns `[{row, values:{"Ticket ID": ...}}, ...]`
- `first_row_headers: true`

### 3. Code — Ticket ID + emails (Deno)
- Parses rows (handles `values['Ticket ID']`), finds max existing sequence, outputs `IT-<year>-<NNNN>`.
- Maps all form answers into structured fields.
- Generates IT subject (with `[URGENT]`/`[HIGH PRIORITY]` markers) and IT body containing all ticket details.
- Generates employee confirmation subject/body (no promised resolution time).
- Base64url-encodes both emails for the Gmail API.

### 4. Add Row — Google Sheets
- 12 columns: Ticket ID, Date Submitted, Employee Name, Employee Email, Department, Issue Category, Issue Title, Issue Description, Priority, Device, Status (`Open`), Last Updated.

### 5–6. Gmail — Custom API Call (actual send)
- POST `https://gmail.googleapis.com/gmail/v1/users/me/messages/send`
- Body: `{data:{raw:"<base64url>"}}` (the send endpoint requires raw at the top level)
- Verified: both messages appear in Gmail Sent (ticket `IT-2026-0003`).

## Why This Design
- Native pieces only (Google Forms, Sheets, Gmail) — no extra services.
- Deterministic ID generation from the tracker avoids random collisions (verified increment up to `IT-2026-0004`).
- Emails are sent after explicit user approval; drafts were used during testing.
- All data is visible in one sheet for IT tracking.
