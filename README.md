# Hassan — Projects Portfolio

I build n8n workflow automations, AI chat and voice agents, lead routing pipelines, and outreach systems.

---

## n8n Workflows

### 1. AI Restaurant & Clinic Chatbot (`./AI Restaurant Chatbot.json`)
- **What it does:** Handles incoming WhatsApp messages with an AI agent, checks sheet data, checks/books calendar slots, logs Q&A and submissions to Google Sheets, and sends email alerts.
- **Stack:** n8n, WhatsApp, OpenAI (`gpt-4o-mini`), Google Sheets, Google Calendar, Gmail

### 2. Cold Email Engine — Roofing, Solar & Home Services (`./Cold Email Engine - Roofing_Solar_Home Services.json`)
- **What it does:** Runs scheduled cold outreach and 3-day follow-ups from Google Sheets, checks daily limits and email format, and classifies incoming replies to update lead status.
- **Stack:** n8n, Gmail, Google Sheets, OpenAI (`gpt-5-mini`)

### 3. Cross-Platform Video Uploader (`./Cross-Platform Video bugs.json`)
- **What it does:** Checks a daily 3-video limit in Google Sheets, fetches pending videos from Google Drive, routes uploads to YouTube, TikTok, and Instagram, and updates queue/stats sheets.
- **Stack:** n8n, Google Sheets, Google Drive, YouTube, HTTP Request, Facebook Graph API

### 4. Email Outreach Workflow (`./Email Outreach Workflow.json`)
- **What it does:** Fetches unsent leads from Google Sheets, enforces a per-run send cap, sends emails via Gmail with randomized delays, and marks rows as `sent`.
- **Stack:** n8n, Google Sheets, Gmail

### 5. Multi-Account Rotating Email Sender (`./email.json`)
- **What it does:** Runs Monday–Friday campaigns with spintax, message variations, and round-robin rotation across up to 3 Gmail accounts, logging sent status with randomized waits.
- **Stack:** n8n, Google Sheets, Gmail, JavaScript Code

### 6. Resilient Roofing Lead Automation (`./Resilient Roofing Lead Automation.json`)
- **What it does:** Receives webhook leads, sends an immediate SMS reply, classifies emergency vs. standard requests with AI, alerts via Slack/Gmail or sends standard SMS, and updates Google Sheets.
- **Stack:** n8n, Webhook, Twilio, OpenAI (`gpt-4o-mini`), Groq, Slack, Gmail, Google Sheets

### 7. The Recap AI — Dentist Voice Agent (`./The Recap AI - Dentist Voice Agent.json`)
- **What it does:** Processes webhook booking requests with a tool-using AI agent to check calendar availability, prevent double bookings, schedule appointments, and log patient details.
- **Stack:** n8n, Webhook, OpenAI (`gpt-4o-mini`), Google Calendar, Google Sheets

---

## Core Stack
- **Automation:** n8n, Webhooks, Code Nodes
- **AI & Agents:** LangChain Agents, OpenAI, Groq
- **Data & Comms:** Google Sheets, Google Calendar, Google Drive, Gmail, WhatsApp, Twilio, Slack
