Architecture and Data Flow

The system operates as a centralized orchestrator, connecting unstructured voice data to structured business tools:

Ingestion Layer: Raw transcripts are fed into the pipeline via a manual trigger or webhook.

Intelligence Layer (Gemini 2.5 Flash API): The transcript is sent to the Gemini 2.5 Flash API to extract specific business logic, such as the $115 service fee and GNM Pressure Washing emergency routing.

Transformation Layer (JavaScript): A custom Code Node performs data sanitization. It ensures the notes field is converted from a raw string into a structured changelog array, preventing API errors in downstream tools.

Distribution Layer:

Asana: Creates a task with a joined string of all version changes.

Google Sheets: Appends a permanent row with the full JSON.stringify() artifact for auditability.

Tech Stack

Orchestrator: n8n (Desktop/Self-hosted)

Model: Gemini 2.5 Flash API (Google AI Studio)

Project Management: Asana

Database: Google Sheets

Cost: $0.00 (Zero-cost stack utilizing free-tier API quotas)

How to Run Locally

Import Workflow: Download the .json file from the /workflows folder. In n8n, go to Menu > Import from File.

API Configuration:

Gemini: Obtain an API key from Google AI Studio and paste it into the Gemini node.

Asana: Connect your account via node credentials and select your target workspace.

Google Sheets: Authenticate your Google account and select your designated spreadsheet.

Execute: Click the Execute Workflow button at the bottom of the canvas.

How to Plug in Dataset Files

Open the Edit Fields node (or the initial trigger).
Paste the text from the transcript.txt file into the value field.
The workflow will automatically process the text and generate the specific outputs for that account version.

Where Outputs are Stored

Local Repository: Final JSON specs and Memos are saved in /outputs/accounts/BEN-001/.

Asana: New tasks appear in your specified project with a full changelog in the Notes section.

Google Sheets: A new row is appended for every execution, containing the company name and the full technical spec.

Known Limitations

Context Window: Extremely long transcripts may require splitting into multiple "chunks" to fit within free-tier API limits.

Rate Limiting: The free tier of the Gemini API has per-minute request limits which may delay bulk processing of many accounts.

Production Improvements

With a production-level budget and access, the following would be implemented:

Real-time Webhooks: Directly integrating with Retell AI to trigger this workflow the millisecond a call ends.

Vector Storage: Using a database like Pinecone to store v1 "memories," allowing for automated diffing without passing files manually.

Human-in-the-loop (HITL): Adding an n8n "Wait" node that requires a human to approve extracted fees before they are pushed to the CRM.