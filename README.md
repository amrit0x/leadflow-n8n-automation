# ⚡ LeadFlow — Automated Lead Scoring, CRM Sync & Multi-Channel Alert Engine

> An event-driven lead qualification pipeline built with **n8n**, **Telegram Bot API**, **Google Sheets API**, and **Gmail API**.

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Data_Normalization-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-CRM-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

![Workflow Architecture](docs/workflow-architecture.png)

---

## 🎯 The Problem It Solves

Small businesses and web agencies lose up to **40% of potential clients** due to slow response times and unprioritized inquiries.

**LeadFlow** automates the entire intake lifecycle:

1. **Instant Capture:** Listens for incoming web form submissions in real time.
2. **Data Normalization:** Cleans malformed phone numbers and validates contact formats using custom JavaScript.
3. **Deterministic Scoring:** Scores every lead (`0–100`) based on stated budget, delivery urgency, and project scope.
4. **CRM Logging:** Appends a structured record with a unique Lead ID (`UID`) to Google Sheets.
5. **Real-Time Alerts:** Pings the business owner on Telegram with priority tags and sends a branded confirmation email to the prospect.
6. **SLA Enforcement:** Monitors the CRM sheet after a configurable wait window and re-alerts the owner if a hot lead has not been contacted.

---

## 🏗️ Architecture & Execution Flow

```mermaid
flowchart TD
    A[📝 Enquiry Form] --> B[⚙️ Normalize & Score JS Node]
    B --> C[📊 Append to Google Sheets CRM]
    C --> D{Valid Contact?}
    D -- Yes --> E[📲 Telegram Priority Alert - Owner]
    E --> F[✉️ Gmail Confirmation - Client]
    F --> G[⏱️ Persistent SLA Wait Check]
    G --> H{Status Updated?}
    H -- No --> I[🚨 Telegram SLA Breach Ping]
    H -- Yes --> J[✅ Complete]
    D -- No --> K[⚠️ Telegram 'Needs Review' Alert]
```

---

## ✨ Key Technical Highlights

| Feature | Implementation |
| :--- | :--- |
| **Resilient Data Normalization** | Strips international prefixes (`+91`, `0`), trims whitespace, and validates Indian mobile numbers against `^[6-9]\d{9}$`. |
| **Deterministic Rule Scoring** | Uses pure JavaScript rules (budget, timeline, scope) for predictable, zero-hallucination scoring without LLM latency or cost. |
| **Dual-Branch Triage Routing** | Routes invalid or spam submissions to a dedicated `Needs Review` Telegram alert so the main sales pipeline stays clean. |
| **State-Persistent SLA Monitoring** | Uses n8n's `Wait` engine to pause execution and re-check Google Sheets status without CPU busy-waiting. |

---

## 🚀 Quick Setup & Import

### Prerequisites
* A self-hosted [n8n](https://n8n.io/) instance or n8n Cloud account.
* A Telegram Bot token (via `@BotFather`) and your target `chat_id`.
* Google Cloud OAuth2 credentials enabled for **Google Sheets API** and **Gmail API**.

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/leadflow-n8n-automation.git
   cd leadflow-n8n-automation
   ```

2. **Import the workflow:**
   In n8n, navigate to **Workflows → Import from File...** and select `workflows/leadflow-workflow.json`.

3. **Configure credentials:**
   * **Telegram API:** Enter your Bot Token.
   * **Google Sheets OAuth2:** Connect your Google account and select your target CRM spreadsheet.
   * **Gmail OAuth2:** Connect the sender inbox used for client confirmations.

4. **Update environment placeholders:**
   Replace the placeholder `Chat ID` and `Sheet ID` values in the Telegram and Google Sheets nodes, then toggle the workflow to **Active**.

---

## 📋 Expected Google Sheet Columns

Create a Google Sheet with the following header row before activating the workflow:

```text
lead_id | full_name | phone | email | service | budget_range | timeline | lead_score | lead_priority | status
```

---

## 📊 Sample Payload

<details>
<summary>Click to view normalized Lead JSON</summary>

```json
{
  "lead_id": "LD-179654138895-6YPLDQ",
  "full_name": "Rakesh Sharma",
  "phone": "9876543210",
  "email": "rakesh@example.com",
  "service": "Website Development",
  "budget_range": "₹20,000–₹49,999",
  "timeline": "Within 7 days",
  "lead_score": 100,
  "lead_priority": "High",
  "status": "New"
}
```

</details>

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
