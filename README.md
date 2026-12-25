# Funding Enquiry Assistant

A small n8n workflow that processes funding enquiries from companies using AI.
I built it as a learning project, with AI guidance.

![Workflow](workflow.png)

## What it does
1. A form collects the company name, email and project description.
2. Gemini creates a project summary and funding topic as JSON.
3. The result is split into fields and saved to an n8n Data table.
4. Gemini drafts a reply in German.
5. The draft is emailed to me for review. Nothing goes to the company automatically.

## Error handling
- The AI steps retry automatically if the service is busy.
- A separate workflow (`error-alert.json`) emails me the failed step and error.

## How to run it
1. Start n8n with `npx n8n` and import both JSON files.
2. Add your own Gemini API key and SMTP credentials.
3. Replace `you@example.com` with your email address.
4. Create a Data table `Enquiries` with the text columns
   `company_name`, `email`, `project_summary`, `funding_topic`,
   and select it in the Insert row node.
5. Select `error-alert` as the error workflow and publish.

## What I learned
- A placeholder dropped inside a word broke my prompt.
- A field set to "Fixed" saved my code as plain text.
- AI services can be temporarily unavailable, so retries matter.

## Working on next
- Matching each enquiry to a suitable funding programme (sample data)
- A separate path for incomplete enquiries
- Required fields in the form
