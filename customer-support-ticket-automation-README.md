# Customer Support Ticket Automation

**An n8n workflow by Solomon Builds AI**

A practical customer-support workflow that captures incoming requests, creates a unique ticket reference, assigns a priority, routes requests to the right team, sends email notifications and records submissions in Google Sheets.

## What it does

1. Collects customer name, email, category, severity and message through an n8n form.
2. Generates a unique ticket ID for each submission.
3. Assesses priority using the selected category and severity.
4. Routes tickets to billing, technical support or general support.
5. Sends team notifications by email, with a separate alert path for critical tickets.
6. Sends a confirmation email when a valid customer email is provided.
7. Records ticket details in Google Sheets.

## Priority rules in this demonstration

- **Critical:** service completely unavailable or severity marked Critical.
- **High:** severity marked High or Payment/Billing category.
- **Medium:** Technical Problem when no higher-priority rule applies.
- **Low:** other general requests.

## Technology

- n8n — workflow orchestration
- Gmail — support-team alerts and customer confirmations
- Google Sheets — ticket tracking

## Files

- `workflow/customer-support-ticket-automation.json` — sanitised workflow export for review and custom setup.

## Setup

1. Import the JSON file into your n8n instance.
2. Connect your own Gmail and Google Sheets credentials.
3. Select your own Google Sheets document and worksheet.
4. Replace the example team email addresses in the notification nodes.
5. Check the Google Sheets column mapping against your tracker headings.
6. Test every category and priority path with sample data before activating the workflow.

**Important:** The public workflow export is a configuration template. Credentials, personal email addresses and the original spreadsheet reference have been removed. Each business must connect its own accounts and configure its own destinations.

## Demonstration status

This workflow was tested with sample submissions. A successful test produced a ticket record in Google Sheets and an email notification. It is presented as a portfolio demonstration, not as a claim that it is deployed in a customer's live environment.

## Responsible use

Use test data while configuring the workflow. Restrict access to ticket records, protect customer information, monitor failed executions and ensure a human team member reviews and responds to requests. Critical alerts must not replace emergency or human response procedures.

## About

Built by **Solomon Builds AI** as a practical demonstration of business process automation with n8n.

- GitHub: https://github.com/solomonbuildsAI
