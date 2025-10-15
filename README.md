# n8n Automation POC: HubSpot Lead Sync to Notion

## 1. Overview

This Proof of Concept (POC) demonstrates the use of **n8n** as a unified automation layer to connect **HubSpot**, a third-party data enrichment API, and **Notion**.  
The project addresses the challenges of manual data entry and fragmented systems by creating a resilient, automated workflow for processing new sales leads.

The primary workflow triggers on a new contact creation in HubSpot, enriches the contact's data with firmographic information, applies business logic to categorize the lead, and centralizes the final record in a Notion database.  
A secondary workflow provides robust error handling by capturing failures and sending email notifications.

## 2. Objectives

- **Automate Lead Ingestion:** Instantly capture new contacts from HubSpot via webhooks.
- **Enrich Contact Data:** Enhance raw lead information by querying the Abstract API for company details.
- **Centralize Record-Keeping:** Create structured lead entries in a dedicated Notion database.
- **Ensure Reliability:** Implement a separate error-handling mechanism to surface failures via email notifications.
- **Enable Environment Promotion:** Manage workflows as version-controlled JSON files in a Git repository, defining a clear process for dev-to-prod deployments.

## 3. Technical Stack & Prerequisites

- **n8n:** Self-hosted via Docker
- **Docker Desktop:** For managing the n8n container
- **ngrok:** To expose the local n8n instance to public webhooks
- **HubSpot:** Developer Account required for Private App and API token
- **Notion:** Workspace with integration token
- **Abstract API:** Free account for Company Enrichment API key
- **Git:** For version control of workflow JSON files
- **SMTP-enabled email account (e.g., Gmail, Outlook):** For sending error notifications

## 4. Local Setup and Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/narayan-mindfire/n8n-poc.git
cd n8n-poc
```

### Step 2: Start the ngrok Tunnel

A public, secure URL is required for the HubSpot webhook to communicate with your local n8n instance.

Download and authenticate ngrok from the official website, then run:

```bash
ngrok http 5678
```

Copy the `https://` forwarding URL provided (e.g., `https://random-chars.ngrok-free.app`).  
Keep this terminal open — the tunnel closes if terminated.

### Step 3: Configure and Run the n8n Docker Container

1. Stop and remove any existing n8n containers to avoid conflicts.
2. In **Docker Desktop**, go to **Images** → find your `n8nio/n8n` image → click **Run**.
3. Configure the new container:

| Setting               | Value                                                     |
| --------------------- | --------------------------------------------------------- |
| Container Name        | `n8n-poc`                                                 |
| Ports                 | Local 5678 → Container 5678                               |
| Volumes               | Local volume (e.g., `n8n_data`) → `/home/node/.n8n`       |
| Environment Variables | `WEBHOOK_URL`, `N8N_TRUST_PROXY=true`, `TZ=Asia/calcutta` |

Click **Run** to start the container.

## 5. n8n Configuration

### Step 1: Import the Workflows

Access n8n at `http://localhost:5678` and import the following JSON files from `workflows/dev`:

- `Lead Sync.json`
- `Failure Notifier.json`

### Step 2: Set Up Credentials

Go to **Credentials** and add:

| Credential Name       | Type              | Description                          |
| --------------------- | ----------------- | ------------------------------------ |
| HubSpot App Token API | API Key           | Private App token from HubSpot       |
| Notion Credentials    | Integration Token | Token from Notion workspace          |
| Abstract API Key      | Header Auth       | `Authorization: Bearer YOUR_API_KEY` |
| SMTP                  | Email             | For sending error notifications      |

## 6. Workflow Architecture

![alt text](image.png)

### Main Workflow: Lead Sync

1. **HubSpot Trigger:** Fires when a new contact is created.
2. **Get Contact Details:** Fetches full contact details from HubSpot.
3. **Get Company Data:** Enriches contact using the Abstract API (via email domain).
4. **Check Company Size:** IF node checks if `employee_count >= 100`.
5. **Set Tier:**
   - Enterprise (true path)
   - Standard (false path)
6. **Add Lead to Notion:** Creates a new record in the Notion database with enriched data.

### Error Workflow: Failure Notifier

![alt text](image-1.png)

1. **On Error Trigger:** Runs automatically if any workflow fails in production.
2. **Send Email:** Sends a formatted email with details about the failure (workflow name, error message, log link).

## 7. Dev-to-Prod Promotion Process

1. **Development:** Build and test workflows in Dev.
2. **Export:** Download working workflows as `.json`.
3. **Version Control:** Commit `.json` to `workflows/dev` and raise a Pull Request.
4. **Promotion:** Upon PR merge, copy file from `dev` → `prod`.
5. **Deployment:** Import `.json` into Production n8n and activate the workflow.  
   Ensure production credentials match Dev naming.

## 8. Testing

1. Ensure ngrok tunnel is active.
2. Activate both **Lead Sync** and **Failure Notifier** workflows.
3. Create a new contact in HubSpot.
4. Verify the record appears in Notion.
5. Check the **Executions Log** in n8n for success confirmation.
