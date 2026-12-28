# n8n Automation Workflows

A curated collection of production-ready **n8n automation workflows** built for AI integration, API orchestration, webhook backends, and personal productivity.

> **Security Note:** All API keys, OAuth tokens, webhook URLs, and personal identifiers (such as Google Sheet IDs and email addresses) have been scrubbed and replaced with placeholders (e.g., `YOUR_GEMINI_API_KEY_HERE`, `YOUR_GOOGLE_SHEET_ID`).

---

## Featured Workflows

| Workflow File | Title / Use Case | Key Integrations | Description |
| :--- | :--- | :--- | :--- |
| `ai-lead-enrichment-&-auto-qualifier.json` | **AI Lead Enrichment & Auto-Qualifier** | Tally Trigger, Google Gemini, Google Sheets | Scores incoming leads (1–10), assigns fit tiers, and logs structured executive summaries into Google Sheets. |
| `ai-lead-enrichment-qualifier-v2.json` | **AI Lead Enrichment & Auto-Qualifier (v2)** | Tally Trigger, Google Gemini, Google Sheets | Updated/alternative version of the automated AI lead qualification and scoring workflow. |
| `anterior-posterior-workout-split.json` | **Anterior / Posterior Workout Split** | Google Gemini API, HTTP Request | Generates structured, motivating workout notifications tailored to anterior/posterior training days. |
| `chrome-extension-ai-backend.json` | **Chrome Extension AI Backend** | Webhook, AI Model | Webhook-driven backend connecting a custom Chrome extension to an AI model for real-time structured responses. |
| `gotrade-portfolio-tracker.json` | **GoTrade.Inv Portfolio Tracker** | HTTP Request, Data Processing | Tracks and organizes GoTrade investment portfolio updates automatically. |
| `multi-source-research-notification-bot.json` | **Multi-Source Research & Notification Bot** | HTTP Request, AI Model, Messaging | Aggregates research from multiple sources and sends summarized notifications. |
| `nba-live-ai-updates.json` | **NBA Live AI Updates** | Schedule Trigger, HTTP Request, JavaScript, Slack | Fetches live NBA data, processes top scorer stats via JavaScript, and delivers formatted updates to Slack. |
| `rss-digest-reddit-content-summarizer.json` | **RSS Digest & Reddit Content Summarizer** | RSS, Reddit, AI Model | Automatically summarizes curated RSS feeds and Reddit community posts into digestible updates. |
| `upper-lower-workout-split.json` | **Upper / Lower Workout Split** | Google Gemini API, HTTP Request | Generates structured, high-energy HTML workout notifications tailored by upper/lower training day. |

---

## How to Use These Workflows

1. **Download** the `.json` file for the workflow you want to use.
2. Open your **n8n** instance and create a new workflow.
3. Click the **menu (`⋮`)** in the top-right corner → **Import from File** → select the downloaded `.json` file.
4. **Configure Credentials:** Re-link your own n8n credentials (Slack, Google Gemini, Google Sheets, etc.).
5. **Replace Placeholders:** Update any placeholder values such as `YOUR_GEMINI_API_KEY_HERE` or `YOUR_GOOGLE_SHEET_ID` with your own keys and resource IDs.
6. Test the workflow manually before activating it.

---

## Tech Stack
- **Automation:** n8n
- **AI & LLMs:** Google Gemini API
- **Messaging & Collaboration:** Slack, Email
- **Data & Web:** Google Sheets, Webhooks, RSS, Custom JavaScript (Code nodes)

---

## Contact
Built and maintained by **rpdg-gan-ventures**.  
Open to custom automation, AI integration, and n8n workflow consulting.
