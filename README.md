🚀 Automated CRM & Lead Lifecycle Management System
A production-ready automation workflow built with n8n that handles the entire lead generation lifecycle—from initial capture to automated follow-ups and CRM synchronization.

📌 Project Overview
The goal of this project is to eliminate manual data entry and ensure 100% follow-up consistency. The workflow connects multiple platforms (Webhooks, Google Sheets, Gmail, and Notion) into a single, seamless engine.

🛠 Tech Stack
Automation Tool: n8n.io

Database/Backup: Google Sheets

Communication: Gmail API

CRM: Notion

Trigger: HTTP Webhooks

⚙️ Workflow Logic (Step-by-Step)
Data Ingestion: Receives lead data via a Webhook (compatible with any frontend form).

Redundancy & Storage: Instantly appends data to Google Sheets for a permanent record.

Immediate Engagement: * Sends a personalized "Thank You" email to the customer.

Sends an internal notification email to the team for immediate awareness.

CRM Integration: Creates a new database page in Notion with custom properties (Name, Email, Phone, Query).

Delayed Logic (The 'Wait' Node): Pauses the workflow for 2 days to give the customer time to respond.

Automated Follow-up: Triggers a secondary professional follow-up email automatically.

Lifecycle Update: Uses Dynamic ID Mapping to update the existing Notion page status to "Follow-up Sent".

💡 Key Technical Features
Dynamic Mapping: Uses expressions like {{ $node["Notion CRM page"].json["id"] }} to ensure the correct lead is updated.

Delayed Execution: Implements a Wait Node to manage long-running business processes.

Error Prevention: Ensures data is stored in multiple locations (Sheets + Notion) for reliability.

🚀 How to Use
Import the .json workflow file into your n8n instance.

Connect your Gmail, Google Sheets, and Notion credentials.

Update the Database ID in the Notion nodes.

Set the Webhook URL in your lead form and hit Active!

<img width="1357" height="597" alt="image" src="https://github.com/user-attachments/assets/4c5cbe74-c402-47f9-8a48-bc6db2af6d4f" />


