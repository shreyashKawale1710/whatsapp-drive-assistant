# WhatsApp-Driven Google Drive Assistant (n8n Workflow)

This project is an n8n-based automation that integrates WhatsApp (via Twilio), Google Drive, and OpenAI (GPT-4o) to perform file operations and document summarization through simple WhatsApp commands.

## 📌 Features

- LIST files in a folder
- DELETE files with confirmation
- MOVE files from one folder to another
- SUMMARY of documents using OpenAI GPT-4o
- Audit logging in Google Sheets

## 📱 WhatsApp Command Format

```text
LIST /ProjectX
DELETE /ProjectX/report.pdf
CONFIRM DELETE /ProjectX/report.pdf
MOVE /ProjectX/report.pdf /Archive
SUMMARY /ProjectX
```

## ⚙️ Setup Instructions

### 1. Twilio WhatsApp Sandbox
- Set up Twilio Sandbox for WhatsApp: https://www.twilio.com/console/sms/whatsapp/learn
- Get the webhook URL from n8n and set it as the incoming message handler in Twilio.

### 2. Google Drive OAuth Setup
- Go to Google Cloud Console
- Create OAuth 2.0 Credentials (Desktop app or Web app)
- Add your Google Drive scopes:
  - `https://www.googleapis.com/auth/drive`
- Save Client ID and Secret to your `.env` file

### 3. OpenAI Key
- Get your API key from https://platform.openai.com/account/api-keys

### 4. Run n8n using Docker

```bash
docker run -it --rm   -p 5678:5678   -v ~/.n8n:/home/node/.n8n   --env-file .env   n8nio/n8n
```

## 📂 Files Included

- `workflow.json` — Ready to import n8n workflow
- `.env.sample` — Template for environment variables

## 🧪 Optional Enhancements

- Natural language parser
- Webhook authentication
- Extended error handling