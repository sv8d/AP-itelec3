# Activepieces Guide — IT Support Ticket Automation

A plain-English + technical guide to the pieces, flow, and data used in this project.

---

## 1. Core Concepts (what "Activepieces" means)

| Concept | Meaning |
|---|---|
| **Flow** | An automation = 1 trigger + a chain of actions. |
| **Piece** | An integration package (Google Forms, Google Sheets, Gmail, Google Drive, Code). Each piece contains triggers and/or actions. |
| **Connection** | An authenticated account link (OAuth2). We reference it as `{{connections['externalId']}}` so secrets never appear in the flow. |
| **Trigger** | The event that starts a run (here: a new Google Form response). |
| **Action** | A step that does something (read a sheet, run code, send an email). |
| **Dynamic value** | A reference to data from an earlier step: `{{step_2['output']['ticket_id']}}`. |
| **Run** | One execution of the flow, with per-step status (SUCCEEDED / FAILED). |
| **Draft vs Published** | Edits live in a DRAFT version; `LOCK_AND_PUBLISH` creates a LOCKED version that actually runs. |
| **Test Step / Test Flow** | Run one step or the whole flow with saved sample data (safe for debugging). |

---

## 2. The Pieces Used and What Each One Does

### 2.1 Google Forms — "New Response" (trigger)
- **What it does:** Polls the selected form every few minutes and starts the flow for each **new** submission.
- **Configured with:** form ID, `run_on: new_only`.
- **Output:** `responseId`, `createTime`, and `answers` — an object keyed by question ID:
  - Text question: `{ textAnswers: { answers: [{ value: "..." }] } }`
  - File-upload question: `{ fileUploadAnswers: { answers: [{ fileId: "...", driveFile: {title: "..."} }] } }`
- **Why this piece:** native, no custom webhook setup.

### 2.2 Google Sheets — "Get All Rows" / "Add Row"
- **Get All Rows:** reads the tracker so the Code step can find the highest existing ticket number.
  - Output shape: `[{ row: 2, values: { "Ticket ID": "IT-2026-0001", ... } }, ...]`
  - `first_row_headers: true` tells it row 1 is headers.
- **Add Row:** appends one row of 12 values (Ticket ID, Date, Employee Name, Email, Department, Category, Title, Description, Priority, Device, Status, Last Updated).
  - `values` must be shaped `{ values: [ ... ] }`.
- **Why this piece:** the tracker is the single source of truth for IT personnel.

### 2.3 Code piece (Deno JavaScript)
- **What it does:** runs a small JS function. We define `export const code = async (inputs) => {...}`.
- **Inputs:** key/value pairs we map from earlier steps (e.g., `rows` = Get All Rows output, `answers` = trigger answers).
- **Outputs:** any object we return — accessed later as `{{step_2['output']['ticket_id']}}`.
- **Used for:**
  1. Generating the unique ticket ID (`IT-YYYY-NNNN`).
  2. Mapping form answers into named fields.
  3. Extracting the uploaded file ID + filename.
  4. Building email subjects/bodies.
  5. Base64url-encoding the MIME message for Gmail.
- **Why Code instead of only native actions:** the ID calculation and MIME attachment building are logic that no single native action performs.

### 2.4 Google Drive — "Download File" (`read-file`)
- **What it does:** takes a Drive `fileId` and returns a **signed URL string** pointing to the file (e.g. `https://cloud.activepieces.com/api/v1/files/...?token=...`). It does **not** return raw file bytes — a Code step must `fetch()` that URL to get the bytes.
- **Used only in Version B:** the file uploaded through Google Forms lives in Drive; this step fetches its bytes so they can be attached to the email.
- **Limit:** the piece rejects files larger than **10 MB**.
- **Configured with:** `continueOnFailure: true` — if no file was uploaded (optional field), the flow continues and sends the email without an attachment.

### 2.5 Gmail — "Custom API Call"
- **What it does:** sends a raw HTTP request authenticated by the Gmail connection.
- **Endpoint used:** `POST https://gmail.googleapis.com/gmail/v1/users/me/messages/send`
- **Body:** `{ data: { raw: "<base64url of the full RFC-822 message>" } }`
- **Why not Gmail "Send Email":** that action did not validate reliably when configured through the API; the Custom API Call is deterministic and we already control the exact message (including multipart attachments).
- **Earlier version:** used `/users/me/drafts` for safe testing; switched to `/messages/send` after approval.

---

## 3. How Data Flows Between Steps (Version B)

| Step | Produces | Consumed by | Expression |
|---|---|---|---|
| Trigger | `answers` | Code step 2 | `{{trigger['output']['answers']}}` |
| Get All Rows | row array | Code step 2 | `{{step_1['output']}}` |
| Code step 2 | `ticket_id`, `file_id`, `file_name`, `it_subject`, `it_body`, `emp_*` | Drive + Code step 4 + Sheet + Gmail | `{{step_2['output']['...']}}` |
| Drive Download | signed URL string | Code step 4 | `{{step_3['output']}}` |
| Code step 4 | `it_raw`, `emp_raw` (base64url MIME) | Gmail steps | `{{step_4['output']['it_raw']}}` |
| Sheet Add Row | logged row | IT personnel | — |

---

## 4. Technical Details (the interesting parts)

### 4.1 Unique ticket ID
```
max = highest number in existing "IT-YYYY-NNNN" rows
ticketId = IT-<current year>-<max + 1 padded to 4 digits>
```
- Verified increment: `IT-2026-0001 → 0002 → 0003`.
- Bug fixed during build: Get All Rows returns `{row, values:{'Ticket ID':...}}`, so the Code must read `values['Ticket ID']`, not `r['Ticket ID']`.

### 4.2 Reading the uploaded file
```
fileUploadAnswers.answers[0].fileId  → Drive download
fileUploadAnswers.answers[0].driveFile.title → attachment filename
```

### 4.3 MIME attachment
The Code builds a multipart message:
```
To: itsimonemakinano@gmail.com
Subject: New IT Support Ticket - <ID> - <Title> [URGENT]
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="AP_BOUNDARY"

--AP_BOUNDARY
Content-Type: text/plain; charset="UTF-8"

<details>

--AP_BOUNDARY
Content-Type: <mime>; name="<filename>"
Content-Disposition: attachment; filename="<filename>"
Content-Transfer-Encoding: base64

<base64 file content, wrapped at 76 chars>
--AP_BOUNDARY--
```
Important: the Drive `read-file` action returns a **signed URL string** (e.g. `https://cloud.activepieces.com/api/v1/files/...?token=...`), NOT the file bytes. The Code step must `await fetch(url)`, read `arrayBuffer()`, and base64-encode those bytes. If a base64/base64url value is provided instead, convert it with:
```
b64 = b64.replace(/-/g,'+').replace(/_/g,'/');
while (b64.length % 4) b64 += '=';
```
Attaching the URL string itself produces a tiny "corrupted" file. The whole MIME message is then base64url-encoded into the Gmail API `raw` field.

### 4.4 Drafts vs Sending
| Endpoint | Behavior |
|---|---|
| `/users/me/drafts` | Creates a draft (safe testing) |
| `/users/me/messages/send` | Actually sends (production) |

We switched to `send` after explicit approval. "From" is always the connected Gmail account.

### 4.5 Error handling
- Drive step: `continueOnFailure: true` → no file doesn't break the flow.
- Gmail/Sheets: failures would appear as FAILED in the run (no silent discard).

---

## 5. How to Inspect / Debug a Run

1. Open the flow → **Runs** → click the run.
2. Each step shows **Succeeded / Failed** and duration.
3. Click a step → **Input / Output** tabs to see exactly what data was passed.
4. **Friendly View** for humans, **Raw JSON** for the exact structure.
5. **Test Step** retests one step using saved sample data; **Test Flow** runs all steps with the trigger sample.

---

## 6. Version A vs Version B (quick comparison)

| | Version A | Version B |
|---|---|---|
| Screenshot field | Text (link/description) | File upload |
| Drive step | none | Download File + MIME attachment |
| IT email | Sent, no attachment | Sent **with attachment** |
| Flow ID | `imyR2xpKuCNZ74kwMIRdo` | `7M4TWmUr7xBdCH9StobSU` |

Both are ENABLED, LOCKED, and valid. See `BRANCHES.md` for links and IDs.
