# How It Works — Publishing Submission Automation

## Problem → Solution
Scattered manual handling of book submissions (email/chat, no tracking) → a centralized pipeline where every submission is analyzed, validated, logged, and answered with a prepared email.

## Live Components
| Item | Value |
|---|---|
| Flow | **AI-Powered Publishing Submission Automation** — `vyH2Yuds3fJ6XSH2Vo9GB` |
| Published version | `1HWnZWlrxp7hQgE8i39XC` (ENABLED, LOCKED, valid) |
| Trigger | Google Forms — New Response (`@activepieces/piece-google-forms` 0.8.2) |
| AI step | Groq "Ask AI" (`@activepieces/piece-groq` 0.6.2, `ask-ai`, model `openai/gpt-oss-120b`, connection `ag7iiCdiYT2kQXwlr8pPf`) |

## Architecture

```
Google Form submission (book submission)
        ↓
Trigger: Google Forms "New Response"
        ↓
Groq – Ask AI (reads the answers, returns JSON analysis)
        ↓
Code – Validate submission and prepare emails (strict checklist + status)
        ↓
Router – Route by submission status
   ├── Complete            → Sheets log → Drive author folder → Gmail draft acceptance email
   ├── Incomplete          → Sheets log → Gmail draft follow-up email
   ├── Needs Manual Review → Sheets log → Gmail draft coordinator review alert
   └── Otherwise           → Sheets log → Gmail draft coordinator status alert
```

## Step Details

### 1. Trigger — Google Forms (`new_response`)
- Output: `answers` keyed by question ID:
  - `2ee26fbc` Author name · `5c11bf29` Author email · `0215784c` Contact number
  - `0136eb98` Book title · `6d19786f` Subtitle · `7eeaecd7` Genre · `122faadf` Synopsis
  - `66e2bc40` Target audience · `7d5b79a5` Manuscript Drive link · `3ef9fd2c` Cover design link
  - `3fec550f` Supporting materials link · `4dc24823` Confirmation of review · `66bfa767` Notes

### 2. Groq – Ask AI (`ask-ai`)
- Prompt embeds all answers and asks for JSON only:
  `author_name`, `author_email`, `book_title`, `genre`, `book_summary`, `submission_complete`, `missing_requirements`, `submission_status`, `coordinator_summary`.
- Rules in the prompt: do not invent missing information; do not claim the manuscript was inspected (only links were provided).
- Output quirk: Groq returns `[{ "Think": null, "Content": "<JSON string>" }]`.

### 3. Code — Validate submission and prepare emails (Deno)
- Inputs: `answer: {{step_1['output'][0]['Content']}}` and `formAnswers: {{trigger['output']['answers']}}`.
- Parses the AI JSON; if it can't be parsed → `Needs Manual Review`.
- Re-checks the required fields itself (author name, email, book title, genre, synopsis, target audience, manuscript link, confirmation). Any blank required field forces `Incomplete`, overriding the AI.
- Builds the final `status` plus the text of every possible email (acceptance, follow-up, coordinator alert) and base64url-encodes them for Gmail.

### 4. Router — Route by submission status
- Condition per branch: `{{step_2['output']['status']}} TEXT_EXACTLY_MATCHES <value>`; the last branch is the fallback.
- **Complete:** `step_log_complete` (Sheets) → `step_drive_folder` (Drive: create author folder) → `step_draft_author_complete` (Gmail: draft acceptance email).
- **Incomplete:** `step_log_incomplete` (Sheets) → `step_draft_incomplete` (Gmail: draft follow-up email to author).
- **Needs Manual Review:** `step_log_review` (Sheets) → `step_draft_review` (Gmail: draft coordinator review alert).
- **Otherwise:** `step_log_fallback` (Sheets) → `step_draft_fallback` (Gmail: draft coordinator status alert).

## Plain-Language Walkthrough (no automation background needed)

Think of the flow as an **assembly line**. A form submission is the raw material that enters at one end; a spreadsheet row and a prepared email come out the other end. Each step is one worker at the line doing exactly one task, then handing the result to the next worker.

### Step 1 — The trigger: "New Response" (Google Forms)
**The doorbell.**
The author fills in a submission form (author name, email, book title, genre, synopsis, manuscript link, confirmation, notes…). When a new response arrives, the trigger copies all the answers and starts the line.

### Step 2 — Ask AI (Groq)
**The reader who understands what was written.**
Groq is an AI service. It gets the form answers plus an instruction sheet: "You are the publishing submission analyst. Reply with JSON only: author name, email, title, genre, a short book summary, is the submission complete, what's missing, a status, and a coordinator summary."
It's like a receptionist who actually *reads* the submission instead of just checking boxes: it can notice that a synopsis is vague, or that something important seems absent, and writes a one-paragraph summary for the coordinator.
One quirk: Groq answers in a wrapped format `[{Think, Content}]` — the real answer is inside `Content`, like a letter inside an envelope.

### Step 3 — Validate submission and prepare emails (Code)
**The strict clerk with a checklist.**
A short program, not a person. It:
1. Opens the AI's answer (the JSON inside `Content`).
2. Checks the required fields itself against a fixed checklist (author name, email, title, genre, synopsis, target audience, manuscript link, confirmation). The AI can *say* "complete", but if a required field is actually blank, the clerk overrules it and marks the submission **Incomplete**.
3. Decides the final status: `Complete`, `Incomplete`, or `Needs Manual Review` (when the AI's answer wasn't valid JSON).
4. Prepares the text of several possible emails (acceptance, follow-up, coordinator alert) and encodes them so Gmail can send them.

The key idea: **the AI gives judgment, the rules give safety.** The AI can be wrong; the checklist can't be skipped.

### Step 4 — Route by submission status (Router)
**The traffic cop.**
It reads the status the clerk produced and sends the submission down exactly one of four lanes:

| Lane | When | What happens in it |
|---|---|---|
| **Complete** | Everything was provided | Log the submission in the sheet → create a folder for the author in Drive → prepare an acceptance email to the author |
| **Incomplete** | Something required is missing | Log it in the sheet → prepare a follow-up email asking the author for the missing details |
| **Needs Manual Review** | The AI's answer couldn't be understood | Log it in the sheet → prepare an alert email to the coordinator |
| **Otherwise** | Any unexpected status | Log it in the sheet → prepare a generic status alert to the coordinator |

Each lane ends the same way: **one row in the spreadsheet** (so nothing is ever lost) plus **one prepared email** in Gmail's Drafts, ready for a human to review and send.

### In one sentence
A submission arrives → an AI reads and summarizes it → a strict checklist validates it and decides its status → a traffic cop routes it to one of four lanes → each lane logs it in a spreadsheet and leaves a ready-to-review email draft for the right person.

## Why This Design
- **AI + deterministic validation**: the AI brings understanding (summary, missing-info judgment), plain rules bring correctness (required fields, consistent status, guaranteed logging).
- Every submission is logged no matter what the status is (all four lanes write to the sheet).
- Emails are left as **drafts** so a human reviews before anything is sent.
- Native pieces only (Google Forms, Groq, Google Sheets, Google Drive, Gmail).
