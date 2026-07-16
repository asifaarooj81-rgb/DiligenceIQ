# DiligenceIQ — Automated Due Diligence Document Analyzer

**Drop a document in a folder. Walk away. Come back to a classified, extracted, cross-checked due-diligence dashboard — with the discrepancies already flagged for you.**

Investment analysts burn 1–2 weeks manually reading data rooms, hunting for the one clause that doesn't match the cap table. DiligenceIQ automates that entire read-through: it watches a Google Drive "data room," routes every incoming file through the right extraction path (native text, OCR for scans, image compression for photos), classifies it into one of seven due-diligence categories with an LLM, pulls out the structured facts that matter, and — once the checklist is complete — cross-references every document against every other one to surface real red flags (equity totals that don't sum to 100%, mismatched vesting dates, unsigned IP assignments) with a severity rating attached.

Built end-to-end on **free-tier infrastructure only** — no OpenAI bill, no paid OCR, no paid database — proving the same production-grade automation pattern is achievable without a corporate budget.

---

## What it does

1. **Watches** a Google Drive folder for new files.
2. **Routes** each file by type — image, scanned/text-based PDF, Word, or Excel — through the right extraction path.
3. **Extracts** raw text natively where possible, and falls back to OCR for scans and photos.
4. **Classifies** the document into one of 8 due-diligence categories using an LLM.
5. **Extracts structured facts** (dates, amounts, parties, equity percentages, etc.) specific to that document type.
6. **Stores** every extracted fact in a Google Sheet.
7. **Cross-references** facts across all documents once the checklist is complete, flagging discrepancies (e.g. equity % that doesn't sum to 100, mismatched dates) with a severity rating.
8. **Notifies** the deal team via Slack, and escalates high-severity findings via email.

---

## Architecture

```
Google Drive Trigger
        │
   Download File
        │
 Extract File Metadata (mimeType, size, supported?)
        │
  Is File Supported? ──false──► Alert: Unsupported File
        │true
  Is Image File?
   │true          │false
   ▼              ▼
Compress      Is Natively Extractable? ──false──► Alert: Unsupported File
Image for OCR      │true
   │              Extract Text (Native) ──(error)──► Alert: Unsupported File
   ▼                   │
OCR.space Free OCR   Text Extraction Sufficient? ──false──► OCR.space Free OCR
   │                   │true
Check OCR Confidence   │
   │                   │
OCR Confidence         │
Acceptable? ─false─►   │
Alert: Low Confidence  │
   │true                │
   └─────────┬──────────┘
             ▼
     Groq — Classify Document
             │
     Parse Classification
             │
     Select Extraction Prompt
             │
     Groq — Extract Facts
             │
     Parse Extracted Facts
             │
     Merge & Normalize Facts
             │
     Append Deal Facts (Google Sheets)
             │
     Get All Deal Facts
             │
     Check Completeness
             │
     All Documents Received?
      │true              │false
      ▼                  ▼
Groq — Cross-Reference   Slack: Progress Update
Analysis
      │
Parse Discrepancies
      │
Update Discrepancy Report
      │
High Severity Found?
  │true          │false
  ▼              ▼
Email Alert    Slack: Send Summary
+ Slack Summary
```

A separate **Workflow Error Trigger → Slack notification** handles unhandled failures anywhere in the run (must be set as this workflow's designated Error Workflow in n8n Settings to activate).

---

## Free-API stack

| Paid original | Free replacement used here |
|---|---|
| OpenAI (classification/extraction/cross-reference) | **Groq** — free-tier, OpenAI-compatible `chat/completions` API, `llama-3.3-70b-versatile` |
| Google Vision / AWS Textract (OCR) | **OCR.space** — free tier, 25,000 requests/month |
| Airtable / Postgres (fact storage) | **Google Sheets** — no cost at this volume |
| Slack / Gmail notifications | Free tiers, unchanged |

---

## Setup

### 1. Import the workflow
In n8n: **Workflows → Import from File** → select `DiligenceIQ_-_Data_Room_Analyzer.json`.

### 2. Create accounts / API keys
| Service | What you need |
|---|---|
| [Groq Console](https://console.groq.com) | Free API key |
| [OCR.space](https://ocr.space/ocrapi) | Free API key (25k req/month) |
| Google Cloud / Drive | OAuth2 credential with Drive read access |
| Google Sheets | OAuth2 credential with Sheets read/write access |
| Slack | Bot token with `chat:write` scope |
| Gmail | OAuth2 credential with send access |

### 3. Wire up credentials in n8n
- **Google Drive nodes** (`New Document Trigger`, `Download File`): attach your Google Drive OAuth2 credential.
- **Google Sheets nodes** (`Append Deal Facts`, `Get All Deal Facts`, `Update Discrepancy Report`): attach your Google Sheets OAuth2 credential.
- **Slack nodes**: attach your Slack credential.
- **Gmail node**: attach your Gmail OAuth2 credential.
- **Groq nodes** (`Groq - Classify Document`, `Groq - Extract Facts`, `Groq - Cross-Reference Analysis`): create one **Header Auth** credential (name it e.g. "Groq API") with header `Authorization: Bearer <your Groq key>`, and attach it to all three nodes. Do not paste the key directly into the node body — the credential keeps it out of the exported JSON.

### 4. Replace placeholders
Search the imported workflow for these placeholder values and replace with your own:

| Placeholder | Found in | Replace with |
|---|---|---|
| `PUT_YOUR_DATA_ROOM_FOLDER_ID_HERE` | `New Document Trigger` | Your watched Google Drive folder ID |
| `PUT_YOUR_GOOGLE_SHEET_ID_HERE` | `Append Deal Facts`, `Get All Deal Facts`, `Update Discrepancy Report` | Your Google Sheet ID |
| `YOUR_SHEET_NAME` | Same 3 nodes | Your actual sheet/tab names |
| `PUT_YOUR_FREE_OCRSPACE_KEY_HERE` | `OCR.space Free OCR` | Your OCR.space API key |
| `deal-lead@example.com` | `Email Alert - High Severity` | Real recipient address |
| `deal-team` / `deal-team-errors` | Slack nodes | Your actual Slack channel names |

### 5. Create the Google Sheet
Create a spreadsheet with two tabs:
- **DealFacts** — columns: `dealId, fileName, docType, extractedFacts, processedAt`
- **DiscrepancyReport** — columns: `dealId, discrepancies, highSeverityCount, mediumSeverityCount, reportedAt`

### 6. Set the Error Workflow
In workflow **Settings → Error Workflow**, select this workflow itself (or a dedicated error-handling workflow) so `Workflow Error Trigger` actually fires on failure.

### 7. Activate
Toggle the workflow **Active**, or test manually via **Execute Workflow** with a file already sitting in the watched folder.

---

## Known limitations

- **`dealId` is not yet a real shared identifier.** `Check Completeness` currently can only see facts from the single file that triggered the current run — it does not aggregate across all files in a deal. Fixing this requires stamping every file with a shared `dealId` (e.g. the Drive folder ID) and changing `Get All Deal Facts`'s lookup from `fileName` to `dealId`.
- **OCR.space free tier caps files at 1.5 MB.** Images are automatically compressed via `Compress Image for OCR` before upload; very large scanned PDFs (routed through the `Text Extraction Sufficient?` false branch) are sent to OCR.space uncompressed and may fail if oversized.
- **`Compress Image for OCR` requires ImageMagick** installed on the machine running n8n (used internally by the Edit Image node). Verify with `convert -version` in your n8n host's terminal.
- **Groq's context window** comfortably fits most individual contracts/cap tables in one call. Extremely long documents (hundreds of pages) could be truncated — there is no chunking/summarization step in this version.
- **`docType` categories are fixed** to the 7 required categories + "other." Extending the checklist requires updating both `Select Extraction Prompt` and `Check Completeness`.

---

## Tech notes for reviewers

This project demonstrates:
- Multi-branch conditional routing based on file MIME type (image vs. native-text vs. unsupported)
- Graceful degradation: native text extraction → OCR fallback → OCR confidence gating → manual-review alerting
- LLM-based document classification and structured extraction using a free, OpenAI-compatible API (Groq)
- Cross-document consistency checking via an LLM reasoning step over aggregated structured data
- Error-output handling (`continueErrorOutput`) so a single malformed file doesn't halt the pipeline
- Credential hygiene: no API keys committed to the workflow JSON — all secrets are placeholders resolved via n8n's credential store

---

## Author

**Asifa Arooj**

- GitHub: [github.com/asifaarooj81-rgb](https://github.com/asifaarooj81-rgb)
- LinkedIn: [linkedin.com/in/asifa-arooj-a3aa51403](https://www.linkedin.com/in/asifa-arooj-a3aa51403)

If this project is useful or you'd like to collaborate on automation/AI workflow builds, feel free to connect.
