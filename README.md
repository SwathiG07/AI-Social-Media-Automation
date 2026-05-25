# AI-Powered Social Media Automation System

Multi-workflow AI automation platform built using **n8n**, **OpenAI**, **Google Sheets**, **Google Drive**, **Telegram**, and **Pollinations AI** for automated social media content generation, regeneration, scheduling, and publishing.

---

# Features

- AI-generated LinkedIn & Twitter/X content
- AI-generated social media images
- Selective regeneration system
- Google Drive image backup
- Telegram publishing notifications
- Scheduled publishing workflows
- Google Sheets database integration
- Modular multi-workflow architecture

---

# Workflow Architecture

## Workflow 1 — Twitter Reply Automation
- Extracts tweets via RSS
- Generates AI replies
- Sends replies to Telegram

## Workflow 2 — AI Content Generation System
- Generates LinkedIn & Twitter content
- Generates AI images
- Handles regeneration logic
- Uploads images to Google Drive
- Updates Google Sheets

### Regeneration Paths
- Full Generation
- Twitter-Only Regeneration
- LinkedIn-Only Regeneration

## Workflow 3 — Scheduled Publishing System
- Checks approvals
- Validates post timing
- Sends Telegram publishing alerts
- Updates publishing status

---

# Technologies Used

- n8n
- OpenAI
- Google Sheets API
- Google Drive API
- Telegram Bot API
- Pollinations AI
- JavaScript

---

# Project Structure

AI-Social-Media-Automation/
│
├── workflows/
├── documentation/
├── screenshots/
├── code/
├── README.md
├── LICENSE
└── .gitignore

---

# Setup

1. Import workflow JSON into n8n
2. Configure:
   - OpenAI credentials
   - Google Sheets credentials
   - Google Drive credentials
   - Telegram Bot credentials
3. Update Sheet IDs and Folder IDs
4. Enable workflows

---

# Future Improvements

- Direct LinkedIn posting
- Direct Twitter/X posting
- Multi-user support
- Analytics dashboard
- SaaS deployment

---

# License

MIT License
