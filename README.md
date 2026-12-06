# ⚡ LeadFlow — Automated Lead Scoring, CRM Sync & Follow-up System

\<div align="center">

**An n8n-powered lead management automation that captures, validates, scores, and tracks customer enquiries — with real-time Telegram alerts, automated Gmail confirmations, and intelligent follow-up reminders.**





\


\</div>

---

## 📸 Workflow Overview



*LeadFlow automates the complete enquiry lifecycle, from initial form submission to lead qualification and follow-up reminders.*

---

## 🎯 The Problem

Managing customer enquiries manually creates unnecessary operational work and can lead to missed opportunities.

Businesses and agencies frequently struggle with:

- Delayed responses to potential customers.
- Poor prioritization of high-value enquiries.
- Invalid or incorrectly formatted contact information.
- Scattered lead records and inconsistent tracking.
- Forgotten follow-ups and missed sales opportunities.

**LeadFlow addresses these challenges by automating the lead management process using n8n.**

## 🚀 What LeadFlow Does

LeadFlow automates the entire lead intake and follow-up lifecycle:

1. **Captures Enquiries:** Receives new customer submissions through an enquiry form.
2. **Normalizes Data:** Cleans and standardizes incoming lead information using custom JavaScript logic.
3. **Scores Leads:** Calculates a lead score from 0–100 based on configured budget, timeline, and project requirements.
4. **Stores Records:** Automatically appends structured lead information to Google Sheets.
5. **Validates Contacts:** Performs phone number and email format checks.
6. **Sends Real-Time Alerts:** Notifies the business owner through Telegram when a new valid lead arrives.
7. **Confirms Enquiries:** Sends an automated confirmation email to the customer through Gmail.
8. **Monitors Follow-ups:** Waits for a configured interval, checks the latest lead status, and sends a Telegram reminder when follow-up is still required.
9. **Handles Invalid Leads:** Sends a separate Telegram alert when contact validation fails, allowing manual review.

---

## 🏗️ Architecture & Execution Flow

```mermaid
flowchart TD
    A["Enquiry Form"] --> B["Normalize & Score<br/>JavaScript"]
    B --> C["Append Lead to<br/>Google Sheets"]
    C --> D{"Check Contact Validity"}

    D -->|"Valid"| E["Telegram - New Lead Alert"]
    E --> F["Gmail - Customer Confirmation"]
    F --> G["Wait - Follow-up Interval"]
    G --> H["Read Latest Lead Status"]
    H --> I{"Check Follow-up Status"}

    I -->|"Follow-up Required"| J["Telegram - Follow-up Reminder"]
    I -->|"No Follow-up Needed"| K["End"]

    D -->|"Invalid"| L["Telegram - Invalid Lead Alert"]
```

### Workflow Branches

| Branch                 | Execution                                                                      |
| ---------------------- | ------------------------------------------------------------------------------ |
| Valid Lead             | Telegram Alert → Gmail Confirmation → Wait → Status Check → Follow-up Reminder |
| Invalid Lead           | Telegram Invalid Lead Alert → Manual Review                                    |
| Follow-up Not Required | No additional reminder is sent                                                 |

---

## ✨ Key Technical Highlights

### 1. Intelligent Data Normalization

Custom JavaScript logic cleans incoming phone numbers and standardizes lead information.

- Removes whitespace and supported phone prefixes.
- Handles the Indian country code (`+91`) and leading `0`.
- Validates Indian mobile number format using:

```javascript
/^[6-9]\d{9}$/
```

- Performs email format validation.
- Produces standardized contact validation results.

*Note: Format validation does not establish whether a phone number is active or an email inbox exists.*

### 2. Rule-Based Lead Scoring

LeadFlow uses deterministic JavaScript-based scoring rather than relying on an AI model for basic qualification.

Lead scores range from **0 to 100**, using configured business rules based on:

- Budget range.
- Project timeline and urgency.
- Requested service and project scope.

Leads are assigned priority categories based on the configured scoring logic.

### 3. Conditional Lead Routing

An IF node separates validated and invalid enquiries.

- Valid contacts enter the primary lead notification and confirmation workflow.
- Invalid contacts are routed to a separate Telegram alert for manual review.

### 4. Automated Customer Communication

The workflow integrates two communication channels:

- **Telegram Bot API:** Real-time notifications for the business owner.
- **Gmail:** Automated acknowledgement emails for prospective customers.

### 5. Delayed Follow-up Monitoring

The n8n Wait node pauses execution for the configured follow-up interval.

After the waiting period:

1. The workflow reads the latest lead status from Google Sheets.
2. It checks whether additional follow-up is required.
3. If the configured conditions are met, it sends a Telegram reminder.

This helps reduce forgotten follow-ups without relying on continuous polling or busy-wait loops.

---

## 🛠️ Technology Stack

| Technology                                             | Purpose                                |
| ------------------------------------------------------ | -------------------------------------- |
| [n8n](https://n8n.io/)                                 | Workflow orchestration and automation  |
| JavaScript                                             | Data normalization and lead scoring    |
| [Google Sheets](https://sheets.google.com/)            | Lead database and status tracking      |
| [Telegram Bot API](https://core.telegram.org/bots/api) | Real-time notifications                |
| [Gmail](https://mail.google.com/)                      | Automated customer confirmation emails |

---

## 📊 Lead Database Structure

LeadFlow uses Google Sheets as a lightweight CRM database.

The following fields are used to organize and track lead information:

| Field           | Description                       |
| --------------- | --------------------------------- |
| `lead_id`       | Unique lead identifier            |
| `submitted_at`  | Enquiry submission timestamp      |
| `full_name`     | Customer name                     |
| `phone`         | Normalized phone number           |
| `email`         | Customer email address            |
| `service`       | Requested service                 |
| `budget_range`  | Customer budget                   |
| `timeline`      | Expected delivery timeline        |
| `message`       | Customer enquiry                  |
| `phone_valid`   | Phone format validation result    |
| `email_valid`   | Email format validation result    |
| `contact_valid` | Overall contact validation result |
| `lead_score`    | Calculated score (0–100)          |
| `lead_priority` | Assigned lead priority            |
| `status`        | Current lead status               |

### Example Lead Record

\<details> \<summary>\<strong>View sample normalized lead JSON\</strong>\</summary>

```json
{
  "lead_id": "LD-179654138895-6YPLDQ",
  "submitted_at": "2026-12-06T10:30:00Z",
  "full_name": "Rakesh Sharma",
  "phone": "9876543210",
  "email": "rakesh@example.com",
  "service": "Website Development",
  "budget_range": "₹20,000–₹49,999",
  "timeline": "Within 7 days",
  "message": "I need a business website.",
  "phone_valid": true,
  "email_valid": true,
  "contact_valid": true,
  "lead_score": 100,
  "lead_priority": "High",
  "status": "New"
}
```

\</details>

---

## 🚀 Getting Started

Follow these steps to import and run LeadFlow in your own n8n instance.

### Prerequisites

Before starting, make sure you have:

- An [n8n](https://n8n.io/) instance (self-hosted or Cloud).
- A Google account with Google Sheets access.
- A Gmail account.
- A Telegram account.
- A Telegram bot token generated through [@BotFather](https://t.me/BotFather).

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/leadflow-n8n-automation.git

cd leadflow-n8n-automation
```

### 2. Import the Workflow

1. Open your n8n dashboard.
2. Navigate to **Workflows**.
3. Select **Import from File**.
4. Choose:

```text
workflows/leadflow-workflow.json
```

5. Open the imported workflow.

### 3. Configure Credentials

Connect the following services:

**Telegram Bot API**

- Create a bot using @BotFather.
- Copy your bot token.
- Add the token to your Telegram credentials in n8n.
- Configure the destination chat ID.

**Google Sheets OAuth2**

- Configure Google Sheets OAuth credentials.
- Connect your Google account.
- Select your target spreadsheet.
- Make sure the spreadsheet has the expected lead database columns.

**Gmail OAuth2**

- Configure Gmail OAuth credentials.
- Connect the account used to send customer confirmation emails.

### 4. Configure Workflow Settings

Review and update:

- Telegram chat ID.
- Google Sheets document and sheet selection.
- Enquiry form settings.
- Lead scoring rules.
- Follow-up waiting interval.
- Lead status conditions.

Make sure all required credentials and node parameters are configured correctly.

### 5. Save, Activate & Test

1. Save the workflow.
2. Activate or publish it according to your n8n version and trigger configuration.
3. Submit a test enquiry.
4. Verify the Google Sheets record.
5. Check the Telegram notification.
6. Verify the Gmail confirmation.
7. Test both valid and invalid contact paths.

**Your LeadFlow automation is ready to use once all integrations and tests succeed.**

---

## 🧪 Testing Scenarios

The following scenarios are recommended before using the workflow with real enquiries.

| Test Case                        | Expected Result                                          |
| -------------------------------- | -------------------------------------------------------- |
| Valid phone and email            | Valid lead notification and customer confirmation        |
| Invalid phone number             | Invalid lead alert                                       |
| Invalid email format             | Invalid lead alert                                       |
| High-budget enquiry              | Higher lead score according to configured rules          |
| Urgent project timeline          | Score reflects configured urgency rules                  |
| Lead still requiring follow-up   | Telegram follow-up reminder                              |
| Lead status updated before check | Reminder follows the latest configured status conditions |

---

## 🔐 Security & Best Practices

Security matters when working with customer information and third-party integrations.

- Never upload Telegram bot tokens or API keys.
- Never commit OAuth client secrets or private credentials.
- Store credentials securely inside n8n.
- Never expose real customer information in sample datasets.
- Use synthetic data for testing and demonstrations.
- Review workflow exports before publishing them publicly.
- Restrict access to the Google Sheets database.
- Use a separate test environment before deploying changes.

---

## 🔮 Future Enhancements

Potential improvements for future versions:

- AI-powered lead intent classification.
- AI-generated customer enquiry summaries.
- Automatic duplicate lead detection.
- CRM integrations such as HubSpot or Zoho.
- Advanced lead analytics dashboard.
- Retry mechanisms and centralized error handling.
- Automated lead conversion tracking.

---

## 📁 Repository Structure

```text
leadflow-n8n-automation/
│
├── assets/
│   └── workflow-architecture.png
│
├── workflows/
│   └── leadflow-workflow.json
│
├── README.md
└── LICENSE
```

---

## 📄 License

This project is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

Built with **n8n, JavaScript, and API integrations** as a hands-on workflow automation project.

If you find this project useful, consider giving it a ⭐ on GitHub.

**Contributions, suggestions, and feedback are welcome!**

