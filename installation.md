# Installation & Usage Guide

This guide explains how to run this repository **locally** using the provided configuration files.

>  This repository contains **sanitized workflows**. You must provide your own credentials.

---

##  Prerequisites

Before starting, make sure you already have:

- n8n running locally via **Docker Compose**
- Access to the `docker-compose.yml` included in this repository
- Access to the `.env.example` file
- Valid credentials for:
  - Gmail
  - OpenAI
  - Supabase
  - Telegram

This guide assumes n8n is already accessible at:
```
http://localhost:5678
```

---

## Step 1 – Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ai-email-classifier-n8n.git
cd ai-email-classifier-n8n
```

---

## Step 2 – Environment variables

1. Duplicate the example environment file:

```bash
cp .env.example .env
```

2. Open `.env` and complete the required values:

- OpenAI API key
- Supabase URL and service role key
- Telegram bot token
- Telegram chat ID

 **Never commit the `.env` file.**

---

##  Step 3 – Start n8n

From the project root:

```bash
docker-compose up -d
```

Once running, open n8n in your browser:

```
http://localhost:5678
```

---

## Step 4 – Import workflows

Inside the n8n UI:

1. Click **Import workflow**
2. Import the following files from the `/workflows` folder:
   - `clasificador_emails.json`
   - `subworkflow_mailsUrgentes.json`
   - `error_emails.json`

Make sure all three workflows are imported successfully.

---

##  Step 5 – Configure credentials in n8n

Create the following credentials inside n8n and link them to the corresponding nodes:

### Gmail
- OAuth2 authentication
- Used for reading incoming emails and sending replies

### OpenAI
- API key from `.env`
- Model used: `gpt-4o-mini`

### Supabase
- Project URL
- Service role key
- Used for email persistence and error logging

### Telegram
- Bot token
- Chat ID
- Used for urgent email notifications and replies

---

## Step 6 – Database structure (Supabase)

Create the following tables in Supabase.

### `emails`
| Column | Type |
|------|------|
| id_correo | text (unique) |
| sender | text |
| subject | text |
| message | text |
| classification | text |
| replied | boolean |
| response_id | text |

---

### `errors`
| Column | Type |
|------|------|
| timestamp | timestamp |
| message | text |
| node | text |

---

## Step 7 – Activate workflows

Activate the workflows in the following order:

1. `error_emails`
2. `subworkflow_mailsUrgentes`
3. `clasificador_emails`

Once activated, the system will begin polling Gmail automatically.

---

## Step 8 – Test the system

Send test emails to the connected Gmail account:

- A normal email
- A spam-like email
- An urgent email (request, issue, deadline)

Expected behavior:
- Emails are classified automatically
- Urgent emails trigger a Telegram notification
- Replies can be sent directly from Telegram
- All data is stored in Supabase

---

## Notes

- Workflows are optimized to minimize AI usage and cost
- Polling intervals can be adjusted in the Gmail Trigger
- This project is intended as a **reference implementation** and can be customized per client

---

## Author

**Gonzalo Almirón**  
Automation & AI Specialist – n8n

