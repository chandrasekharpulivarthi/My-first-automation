# My-first-automation
# Automated Post Generation & Publishing (n8n Workflow)

An automated [n8n](https://n8n.io/) workflow (`My workflow 911506`) that watches a Google Sheet for updates, processes the data through two chained Google Gemini LLM steps, and automatically creates a post.

## How It Works

1. **Google Sheets Trigger (`anyUpdate`)**  
   Listens for any new or updated rows in the connected Google Sheet.
2. **Basic LLM Chain + Google Gemini Chat Model**  
   Processes the incoming row data using Google Gemini to generate the initial content or draft.
3. **Basic LLM Chain1 + Google Gemini Chat Model1**  
   Refines, formats, or expands on the output from the first chain using a second Google Gemini model step.
4. **Create a post (`create: post`)**  
   Publishes the final generated content to the configured platform.

## Files

- `My_workflow_911506.json` — Exported n8n workflow definition.

## Prerequisites

- An active **n8n** instance (self-hosted or cloud).
- **Google Sheets** account and OAuth credentials.
- **Google Gemini API** key (for the chat model nodes).
- Account credentials for the target **Create a post** platform.

## Setup & Usage

1. Download `My_workflow_911506.json` from this repository.
2. Open your n8n editor, click the **`...`** menu at the top, and select **Import from File**.
3. Choose the downloaded `.json` file.
4. Open each node that requires authentication and connect your own credentials:
   - **Google Sheets Trigger** (select your spreadsheet and sheet)
   - **Google Gemini Chat Model** & **Google Gemini Chat Model1**
   - **Create a post**
5. Click **Execute workflow** to test it with a sample item, then **Publish** / activate the workflow.

## Security Note

n8n strips saved OAuth tokens and API credentials on export, so no private keys are included in the workflow JSON. Always review exported files before pushing to a public repository to ensure no sensitive data is hardcoded inside prompts or parameters.
