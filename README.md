\# ⚡ LeadFlow: Automated Lead Scoring, CRM Sync & Multi-Channel Alert Engine\
\
\> An enterprise-grade, event-driven lead qualification pipeline built with \*\*n8n\*\*, \*\*Telegram Bot API\*\*, \*\*Google Sheets API\*\*, and \*\*Gmail SMTP\*\*.\
\
![Workflow Architecture]\(docs/workflow-architecture.png)\
\
\---\
\
\## 🎯 The Problem It Solves\
\
Small businesses and web agencies lose up to \*\*40% of potential clients\*\* simply by responding late or failing to prioritize high-budget requests. \
\
\*\*LeadFlow\*\* automates the entire intake lifecycle:\
1\. Captures form inquiries instantly.\
2\. Normalizes dirty phone numbers and validates contact formats via custom JavaScript logic.\
3\. Automatically scores leads (0–100) based on budget, delivery urgency, and project scope.\
4\. Alerts the business owner via Telegram in real time with high-priority tags.\
5\. Sends an automated branded email to the prospective client.\
6\. Enforces an SLA: monitors Google Sheets and pings the owner if a hot lead hasn't been contacted within the follow-up window.\
\
\---\
\
\## 🏗️ Architecture & Execution Flow\
\
\`\`\`text\
[ Enquiry Form ] \
&#x20;      │\
&#x20;      ▼\
[ Normalize & Score (JS Node) ] ──▶ Phone format cleanup, Regex validation & Lead Scoring\
&#x20;      │\
&#x20;      ▼\
[ Google Sheets CRM ] ────────────▶ Append structured lead record with UID\
&#x20;      │\
&#x20;      ▼\
[ Check Contact Validity (IF) ]\
&#x20;      ├──▶ [Valid (True)] ──▶ Telegram Alert (Owner) ──▶ Gmail Confirmation (Client) ──▶ Delayed SLA Check\
&#x20;      └──▶ [Invalid (False)] ─▶ Telegram "Needs Review" Alert (Owner)\
\`\`\`\
\
\---\
\
\## ✨ Key Technical Highlights\
\
\* \*\*Resilient Data Normalization:\*\* Strips international prefixes (\`+91\`, \`0\`), trims whitespace, and applies Indian standard mobile regex (\`^[6-9]\d{9}$\`).\
\* \*\*Deterministic Rule Scoring (No Hallucinations):\*\* Pure mathematical logic scoring based on stated budgets, delivery windows, and scope complexity.\
\* \*\*Dual Branch Routing:\*\* Automatically flags spam/malformed entries to a manual review triage channel while keeping clean leads in the primary sales queue.\
\* \*\*Persistent Delayed SLA Reminders:\*\* Leverages n8n's state-persistent \`Wait\` engine to monitor sheet progression without CPU busy-waiting.\
\
\---\
\
\## 🚀 Quick Setup & Import\
\
\### Prerequisites\
\* Self-hosted [n8n]\(https\://n8n.io/) instance or n8n Cloud.\
\* A Telegram Bot token (from \`@BotFather\`) and your target \`chat_id\`.\
\* Google Sheets & Gmail OAuth credentials.\
\
\### Installation\
1\. Clone this repository:\
&#x20;  \`\`\`bash\
&#x20;  git clone [https\://github.com/]\(https\://github.com/)\<your-username>/leadflow-n8n-automation.git\
&#x20;  \`\`\`\
2\. In n8n, click \*\*Workflows\*\* > \*\*Import from File...\*\* and select \`workflows/leadflow-workflow\.json\`.\
3\. Connect your credentials:\
&#x20;  \* \*\*Telegram API\*\*: Add your bot token.\
&#x20;  \* \*\*Google Sheets OAuth2\*\*: Connect your account and pick your target spreadsheet.\
&#x20;  \* \*\*Gmail OAuth2\*\*: Connect your sender inbox.\
4\. Replace placeholder IDs (\`Chat ID\`, \`Sheet ID\`) and click \*\*Publish\*\*.\
\
\---\
\
\## 📊 Sample Payloads\
\
\<details>\
\<summary>Click to view normalized Lead JSON\</summary>\
\
\`\`\`json\
{\
&#x20; "lead_id": "LD-179654138895-6YPLDQ",\
&#x20; "full_name": "Rakesh Sharma",\
&#x20; "phone": "9876543210",\
&#x20; "email": "rakesh@example.com",\
&#x20; "service": "Website Development",\
&#x20; "budget_range": "₹20,000–₹49,999",\
&#x20; "timeline": "Within 7 days",\
&#x20; "lead_score": 100,\
&#x20; "lead_priority": "High",\
&#x20; "status": "New"\
}\
\`\`\`\
\</details>\
\
\---\
\
\## 📄 License\
Distributed under the MIT License. See \`LICENSE\` for more information.
