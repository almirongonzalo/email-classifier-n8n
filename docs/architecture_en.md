## Intelligent Email Automation and Classification System

Automated system for email classification and management using **n8n**, **OpenAI**, and **Supabase**. Automatically classifies emails into categories (Spam, Urgent, Normal), sends notifications for important messages via Telegram, and stores all data in a database for monitoring and future improvements.

---

## Key Features

- Automatic email classification using AI (GPT-4o-mini).
- Fast JavaScript prefiltering to reduce API costs.
- Instant Telegram notifications for urgent emails.
- Full logging of processed emails in Supabase.
- Fast replies to urgent emails directly from Telegram.
- Robust error handling via a dedicated workflow.
- Duplicate prevention using database validation.

---

## System Architecture

The system consists of **three workflows**:

### 1. `clasificador_emails`

Main workflow where the entire process starts.

- Triggered by Gmail.
- Processes incoming emails, including spam.
- Performs JavaScript prefiltering to reduce LLM load.
- Checks duplicates in the database.
- Classifies emails using OpenAI.
- Routes the flow based on classification.
- Stores all data in Supabase.
- Automatically triggers the error workflow if any failure occurs.

---

### 2. `subworkflow_mailsUrgentes`

Secondary workflow, activated only when requested by the main workflow.

- Sends Telegram notifications.
- Displays sender, subject, and message.
- Allows replying from Telegram within a 20-minute window.
- Sends the response via Gmail.
- Updates the corresponding record in Supabase.

---

### 3. `error_emails`

Workflow dedicated exclusively to error handling.

- Triggered on any global error.
- Collects detailed error information.
- Notifies the user via Telegram.
- Logs the error in Supabase for later analysis.
