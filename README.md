# Customer Inquiry Handler (n8n Demo)

Sorts mixed sales, support, and billing messages from one contact form into a spreadsheet and sends instant email alerts.

## Demo

**1. A customer sends a message**

<img width="1604" height="657" alt="Inquiry form showing Message received" src="https://github.com/user-attachments/assets/086a4123-a117-4ee5-ae8b-2a5404201e83" />

**Duplicates are blocked**
<img width="1356" height="661" alt="image" src="https://github.com/user-attachments/assets/2cc0edbd-db2b-4351-94cb-420b27a75217" />

**Bad input is rejected**
<img width="1282" height="677" alt="image" src="https://github.com/user-attachments/assets/c8b7c7d4-8663-4962-a99f-cd372e98a956" />



**2. AI sorts it and saves it to Google Sheets**

<img width="1392" height="333" alt="image" src="https://github.com/user-attachments/assets/7c5e00e3-490b-4580-819d-526402552998" />


**3. The team gets an email alert**

<img width="487" height="263" alt="Email alert with category, urgency and summary" src="https://github.com/user-attachments/assets/e02a5209-afb7-4e95-bb18-ee69cf78d97d" />

**4. The full workflow in n8n**

<img width="1855" height="697" alt="Main n8n workflow" src="https://github.com/user-attachments/assets/bd7f3c5a-427e-4f88-bf38-89a97f3602d3" />

**5. A separate workflow reports errors**

<img width="838" height="222" alt="n8n error workflow" src="https://github.com/user-attachments/assets/5fdf042a-aeec-4ae6-8a18-2225dffd5d8a" />


## High-Level Flow

```mermaid
flowchart LR
  A[Contact Form] -->|POST JSON| B[n8n Webhook]
  B --> C[Validate & 24h Duplicate Check]
  C -->|Invalid / Duplicate| G[Form Response]
  C -->|New| D[Gemini Classification or Fallback]
  D --> E[Google Sheets Log]
  E -->|Sheets Error| H[Error Workflow Email + 500]
  E -->|Saved| F[Gmail Alert or Mark Alert Failed]
  F --> G
```

## Low-Level Architecture

```mermaid
flowchart TD
  Form[form/index.html] -->|POST name, email, message| WH[Webhook: customer-inquiry]
  WH --> VAL[Code: Validate Input]
  VAL --> IFV{Is Input Valid?}
  IFV -->|No| R400[Respond 400 Validation Error]
  IFV -->|Yes| GSREAD[Google Sheets: Get Recent Rows<br/>Always Output Data]
  GSREAD -->|Error after retries| PREPREAD[Code: Prepare Read Error]
  PREPREAD --> R500[Respond 500 Sheets Error]
  R500 --> STOP[Stop and Error: Trigger Error Workflow]
  STOP -.->|Passes failedNode & error| ERRWF[error-workflow.json: Error Trigger]
  ERRWF --> ERRFMT[Code: Extract Node Name & Redact Secrets]
  ERRFMT --> ERRMAIL[Gmail: Send Error Email]

  GSREAD -->|Rows or empty item| DUP[Code: Check Duplicate 24h<br/>Ignores empty item]
  DUP --> IFD{Is Duplicate?}
  IFD -->|Yes| R200D[Respond 200 Duplicate]
  IFD -->|No| BLD[Code: Build Gemini Request]
  BLD --> GEM[HTTP Request: Gemini Classify]
  GEM -->|Success or Error after retries| PARSE[Code: Parse AI & Prepare Row<br/>Sanitizes = + - @]
  PARSE --> GSSAVE[Google Sheets: Save Inquiry Row]
  GSSAVE -->|Error after retries| PREPSAVE[Code: Prepare Save Error]
  PREPSAVE --> R500
  GSSAVE -->|Success| GMAIL[Gmail: Send Gmail Alert]
  GMAIL -->|Success| R200S[Respond 200 Success]
  GMAIL -->|Error after retries| GSUPD[Google Sheets: Mark Alert Failed]
  GSUPD -->|Success| R200S
  GSUPD -->|Error after retries| R200S
```

## Tools

| Tool | What it does here | Why picked |
| --- | --- | --- |
| n8n (v3.7.6) | Orchestrates webhook, checks, retries, and error routing | Visual logic with code nodes and built-in error workflows |
| HTML/CSS/JS (`form/index.html`) | Collects inquiries and renders loading, duplicate, and error states | Single-file, zero-build frontend with double-click protection |
| Google Gemini API (`gemini-3.5-flash-lite`) | Returns JSON category, urgency, and one-line summary | Fast structured JSON output at low cost |
| Google Sheets | Stores inquiries and supports 24-hour duplicate lookups | Familiar shared inbox table for small teams |
| Gmail | Delivers new inquiry alerts and workflow failure notices | Direct notification in an existing inbox |

## How to Run

1. **Start n8n (n8n Cloud or Docker)**
   - n8n 3 is not published on npm. Use **n8n Cloud**, or run a **Docker-based install** locally:
     ```bash
     docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
     ```
   - If running with Docker, open `http://localhost:5678` and create your owner account.

2. **Create the Google Sheet**
   - Create a spreadsheet in Google Sheets and rename the first tab to `Inquiries`.
   - Add this exact header row in Row 1 (`A1:I1`):
     `id` | `time` | `name` | `email` | `message` | `category` | `urgency` | `summary` | `status`
   - Copy the Spreadsheet ID from the URL (`https://docs.google.com/spreadsheets/d/<SHEET_ID>/edit`).

3. **Set up Google Cloud OAuth2 credentials**
   - In Google Cloud Console, create a project and enable **Google Sheets API** and **Gmail API**.
   - Configure the OAuth consent screen (External, Testing mode) and add your Gmail address as a test user.
   - Create an **OAuth client ID** (Web application) with your n8n OAuth redirect URI.
   - In n8n, create a **Google Sheets OAuth2 API** credential and a **Gmail OAuth2** credential.

4. **Create the Gemini API credential**
   - Generate an API key in Google AI Studio.
   - In n8n, create a **Header Auth** credential:
     - Name: `x-goog-api-key`
     - Value: your Gemini API key

5. **Import and wire `error-workflow.json`**
   - In n8n, import `error-workflow.json`.
   - Open **Send Error Email**, select your Gmail credential, and replace `REPLACE_WITH_ALERT_EMAIL@example.com` with your email.
   - Save and copy the error workflow's ID from the browser URL.

6. **Import and configure `workflow.json`**
   - In n8n, import `workflow.json`.
   - Open **Workflow Settings** and set **Error Workflow** to `Customer Inquiry Error Notifier (Demo)`.
   - In **Get Recent Rows**, **Save Inquiry Row**, and **Mark Alert Failed**, select your Google Sheets credential and replace `REPLACE_WITH_GOOGLE_SHEET_ID`.
   - In **Gemini Classify**, select your `x-goog-api-key` Header Auth credential.
   - In **Send Gmail Alert**, select your Gmail credential and replace `REPLACE_WITH_ALERT_EMAIL@example.com`.
   - Activate (publish) the workflow and copy the **Webhook** node's **Production URL**.

7. **Connect and open `form/index.html`**
   - Replace `WEBHOOK_URL` in `form/index.html` with your Production Webhook URL.
   - Serve `form/index.html` over HTTP (for example, `python3 -m http.server 8080` inside `form/`) so browsers allow cross-origin `POST` requests. (For production, tighten `allowedOrigins` on the Webhook node from `*` to your form origin.)
   - Test using `sample-data/test-cases.json`.

## Limits and Next Steps

- This is a portfolio demo using made-up sample data (`sample-data/test-cases.json`) and placeholder IDs.
- Google OAuth apps in Testing mode expire refresh tokens and need reconnecting in n8n about every 7 days unless published to Production.
- Two identical messages sent seconds apart may both be saved because concurrent executions can read the sheet before the first execution finishes writing.
- Duplicate detection reads the `Inquiries` sheet and scans rows in memory; for high volume or strict atomic deduplication, move storage to a database with a unique constraint or locking key (such as Postgres or Redis).
- Restrict Webhook `allowedOrigins` from `*` to your exact domain and add spam protection (such as Turnstile or rate limiting) before public deployment.
