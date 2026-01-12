# Intelligent Email Automation and Classification System (n8n)

Email automation system designed to **reduce operational workload**, **prioritize critical messages**, and **reply to urgent emails without accessing Gmail**.

Built with **n8n + OpenAI + Supabase + Gmail + Telegram**.

---

## Problem

- Overloaded inboxes  
- Important emails lost among spam  
- Delayed responses  
- Time wasted manually classifying emails  
- Lack of real-time alerts  

---

## Solution

This system fully automates email management:

- Intelligent AI-based classification (GPT-4o-mini)  
- JavaScript pre-filtering to reduce AI costs  
- Urgent email detection  
- Immediate notification via Telegram  
- Reply to emails directly from Telegram  
- Database logging for metrics and control  
- Centralized error handling and alerts  

---

## Results

- Drastic reduction in response time  
- Automatic prioritization of critical emails  
- Lower AI costs thanks to pre-filtering  
- Complete history of processed emails  
- Automatic alerts in case of system failures  

---

## Architecture

The system is composed of **3 independent workflows**:

1. **clasificador_emails** → main workflow  
2. **subworkflow_mailsUrgentes** → notification and quick response  
3. **error_emails** → error capture and handling  

Complete diagram and technical explanation:  
`/docs/architecture.md`

---

## Included Workflows

Located in `/workflows/`:

- `clasificador_emails.json`  
- `subworkflow_mailsUrgentes.json`  
- `error_emails.json`  

> The workflows are sanitized and do not include real credentials.

---

## Technologies

- n8n (workflows and subworkflows)  
- OpenAI (GPT-4o-mini)  
- Supabase (database)  
- Gmail API  
- Telegram Bot  
- JavaScript (pre-filtering)  

---

## 🚀 Installation

The following link will take you to the complete installation guide:  
[INSTALLATION.md](./INSTALLATION.md)

## Author

**Almirón Gonzalo**  
Automation specialist with n8n and AI integration.
