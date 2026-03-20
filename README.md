# AI-Powered Ticket Processing Workflow (n8n)

## Overview
This project implements an automated multi-stage workflow in n8n for processing incoming tickets or leads. It validates input, applies AI-based classification, and handles both success and failure scenarios with logging and notifications.

---

## Workflow
![Workflow](./public/workflow.png)

---

## Key Features
- Dual trigger support (Webhook and Google Sheets)
- Input normalization and validation
- Rule-based and AI-based classification
- Conditional branching for success and failure handling
- Automated email notifications
- Logging of processed and failed records

---

## n8n Execution Output
![n8n Output](./public/n8n-op.png)

---

## Email Output
![Mail Output](./public/mail-op.png)

---

## Workflow Steps

1. **Trigger**
   - Webhook Trigger or Google Sheets Trigger initiates the workflow

2. **Preprocessing**
   - Normalize input
   - Validate input data

3. **Processing**
   - Text normalization and combination
   - Rule-based detection
   - AI classification

4. **Response Handling**
   - Parse AI response
   - Check success condition

5. **Success Flow**
   - Prepare AI result
   - Store processed ticket
   - Send notification email
   - Respond with success

6. **Failure Flow**
   - Handle invalid input
   - Store invalid tickets
   - Log AI failures and errors

---

## Setup Instructions

### 1. Import Workflow
- Open n8n
- Go to Workflows
- Select "Import from JSON"
- Upload the workflow file and save

### 2. Configure Credentials
- Google Sheets API
- Email (Gmail or SMTP)
- AI API (OpenAI/Gemini)

### 3. Data Setup
- Create required Google Sheets
- Add necessary columns for input and logs

---

## Notes
- Ensure all credentials are properly configured before execution
- Test using sample inputs via webhook or sheet trigger
- Monitor logs for debugging and improvements