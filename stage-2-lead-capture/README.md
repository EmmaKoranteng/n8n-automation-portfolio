# Stage 2: Lead Capture System

## Problem
Small businesses collect leads through contact forms, then copy them
into a spreadsheet and email a thank-you by hand. Leads get lost and
replies are slow. This workflow does it in seconds.

## Two versions
- `workflow-form.json`: n8n-hosted form -> clean data -> Google Sheets -> confirmation email
- `workflow-webhook.json`: for forms on another website. Validates the
  email, saves the lead, sends the confirmation, and replies with JSON.

## How the webhook version works
Webhook (POST) -> IF (email contains "@")
- true: Edit Fields -> Google Sheets (append) -> Gmail -> Respond 200
- false: Respond 400 with an error message

## Test it
```bash
curl -X POST http://localhost:5678/webhook-test/lead \
  -H "Content-Type: application/json" \
  -d '{"name":"Kofi Boateng","email":"test@example.com","company":"Accra Foods","message":"Do you do catering invoices?"}'
```

## Setup
1. Import a workflow JSON in n8n (menu -> Import from file).
2. Create Google Sheets and Gmail OAuth2 credentials.
3. Create a sheet with headers: submittedAt, name, email, company, message.
4. Select your sheet in the Google Sheets node.

## What I learned
- Webhooks: test vs production URLs, and the `body` envelope
- Validation with IF, and proper 200/400 response codes
- Google OAuth2 setup
- Debugging invisible characters (a stray tab in a field name)
