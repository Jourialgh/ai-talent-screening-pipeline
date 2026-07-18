# AI-Powered Talent Screening Pipeline

An automated, end-to-end software pipeline that intercepts candidate submissions, extracts resume text from raw binaries, and leverages advanced AI evaluation models alongside live search tools to score and route technical applications.

---

## 🖼️ Interface & Architecture Preview

### System Canvas
![System Architecture](architecture.png)

### HR Notification Delivery
![HR Email Notification](email_screenshot.png)

---

## 🏛️ System Architecture

The workflow runs 24/7 on an event-driven orchestration layer:
* **Intake:** A webhook listener intercepts live candidate form data and retrieves secure PDF download links.
* **Data Extraction:** Downloads raw binary data via an HTTP stream and parses unstructured PDF formatting into clean string buffers.
* **Contextual Enrichment:** Queries a Google Sheets relational database to pull the specific job description and tech-stack requirements for the applied role.
*   **Agentic Evaluation:** Passes data to an AI Agent powered by **Google Gemini** utilizing:
       * **Simple Memory:** Session tracking to maintain context across execution run windows.
       * **SerpAPI / Google Search Tool:** Dynamic runtime web queries to verify obscure frameworks or candidate project backgrounds on the fly.
* **Data Logging & Notification:** Appends deep markdown screening analyses into a centralized Google Sheet and dispatches notification link to the HR team via Gmail.

---

## 🛠️ Technology Stack
* **Orchestration / iPaaS:** n8n
* **LLM Engine:** Google Gemini (Generative AI)
* **API Integration:** Google Sheets API, Gmail API, Webhooks
* **Tools / Protocols:** SerpAPI (Live Web Search Engine), HTTP Binary Streams, PDF Parsing Buffer

---

## 📋 Operational Prerequisites (For HR Teams)
To ensure the pipeline evaluates applicants accurately without manual intervention, the internal HR team must maintain the data integrity of the tracking sheets:
* **Database Alignment:** Prior to opening a position, the exact job title must be added to the Master Job Database sheet along with a comprehensive text description of the desired tech stack.
* **Exact Matching:** The job title text in the database must  mirror the string value options inside the application form's dropdown field. If a candidate applies for an unlisted role, the context extraction stage will skip the rubric lookup.

---

## 🚀 How To Import & Deploy
1. Clone this repository or download the files.
2. Open your self-hosted or cloud **n8n** instance workspace.
3. Click the menu button in the top-right corner of the canvas, select **Import from File**, and upload `CV Scanner & Evaluation Pipeline.json`.
4. Configure your specific API credentials for the **Gemini Chat Model**, **Google Sheets**, **Gmail**, and **SerpAPI** nodes.
5. Change your trigger node to display the **Production URL**, copy the address, and paste it into your webhook-enabled form builder (e.g., Tally).
6. Flip the toggle switch in n8n from **Development** to **Active** to begin live automated processing.
