## Intelligent Email Automation and Classification System

The system runs on **n8n** and is divided into three independent but interconnected workflows.

### General Architecture

The system consists of **three workflows**:

1. Main workflow for email analysis and classification.
2. Urgent emails subworkflow, responsible for fast notification and response.
3. Error handling workflow.

---

## MAIN WORKFLOW

### General Flow

1. **Gmail Trigger**
   - Runs periodically.
   - Includes inbox and spam.

2. **Fast Analyzer (JavaScript)**
   - Detects spam and no-reply emails.
   - Reduces unnecessary calls to the AI model.
   - Optimizes API usage costs.

3. **Duplicate Verification**
   - Queries Supabase.
   - Prevents reprocessing previously stored emails.

4. **AI Classification**
   - Uses OpenAI GPT-4o-mini.
   - Classifies emails into: Spam / Normal / Urgent.

5. **Automatic Routing**
   - Spam / No-reply: Gmail labeling and Supabase logging.
   - Normal: marked as unread and stored in Supabase.
   - Urgent: triggers the subworkflow and stores data in Supabase.

---

## URGENT EMAILS SUBWORKFLOW

- Sends an immediate Telegram notification.
- Displays sender, subject, and message body.
- Allows replying directly from Telegram.
- Sends the response via Gmail.
- Updates the email status in Supabase, overwriting the received email record with response data.

---

## ERROR WORKFLOW

- Captures global errors.
- Collects detailed error information.
- Notifies the user via Telegram.
- Logs the error into the `errors` table in Supabase.
- Includes `Stop and Error` nodes at critical points.

---

## DATABASE

Supabase contains two main tables:

### `emails` table
- id_correo
- sender
- subject
- message
- classification
- replied
- response_id

### `errors` table
- timestamp
- message
- node

---

## Tools Used

- n8n (workflows and subworkflows)
- OpenAI (GPT-4o-mini)
- Supabase
- Gmail API
- Telegram Bot
- JavaScript (email prefiltering)

---

## Author

Almirón Gonzalo  
Automation and AI integration specialist using n8n.
