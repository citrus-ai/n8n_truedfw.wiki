# ⚙️ Real Estate Operations Automation Suite

This document outlines the core automation workflows that power our operational efficiency, streamline property management tasks, and ensure rapid, accurate communication. By leveraging these systems, we expedite mundane processes, reduce manual errors, and provide a superior, tech-enabled experience for both owners and tenants.

---

## **Current List of Automations:**

### 1. 🛑 Error Handling
* **1. Auto Retry Failed Executions**
    * Ensures system resilience by automatically re-attempting processes that encounter temporary failures, minimizing manual intervention.

### 2. 📧 Email Monitor Automations
* **1. SMS Outreach using Quo**
    * Automatically identifies priority email communications and triggers an SMS outreach to the relevant party for urgent follow-up.
* **2. Generate Leads from Incoming Email Notifications**
    * Parses specific incoming emails (e.g., inquiries) and converts them into structured leads on a dedicated board for sales/follow-up.
* **3. Reply to Email from Monday Board**
    * Allows team members to craft and send customized email replies directly from an item on the Monday board, centralizing communication records.
* **4. Enrich Email items on Monday Board**
    * Pulls additional context or contact data for emails logged on the Monday board to ensure team members have complete information.

### 3. 💾 Database Update
* **1. Database Update - Webhook Catcher!**
    * A centralized endpoint for receiving data from external services via webhooks, triggering immediate database updates.
* **2. Supabase - Clear all tables**
    * A utility automation used for environment setup or testing to quickly reset the state of the database.
* **3. Appfolio -> DB - Owner Data Update**
    * Syncs the latest owner contact, financial, and property ownership data from Appfolio to the internal database.
* **4. Appfolio -> DB - Property Metadata update**
    * Maintains up-to-date details (e.g., address, unit specs, keys) for all properties in the internal database.
* **5. Appfolio -> DB - Tenant Data Update**
    * Ensures tenant lease status, contact information, and move-in/out dates are accurately reflected in the internal database.

### 4. 📄 Owner Report Automation
* *Workflow details pending.*
    * This category is reserved for future automations related to generating periodic owner reports.

### 5. 🛠️ Automation Utilities
* **1. N8N -> Monday : Get column ID from column name**
    * A utility function to programmatically fetch the specific column ID required for API interactions with Monday.com.
* **2. Add Items into Group - Add property key**
    * An internal helper to organize new items on a board by automatically assigning and using a unique property identifier to group them.
* **3. Move Items into Group - Add property key**
    * Facilitates the organized movement of existing board items into the correct group based on their assigned property key.
* **4. Generate Property Keys for Board**
    * Creates and assigns unique property keys for items on a Monday board, standardizing data linkage across systems.
* **5. Get mail templates!**
    * Retrieves standardized email templates from a source for use in various communication workflows, ensuring brand consistency.

### 6. 🧠 Gmail AI Agent
* **1. MASTER AGENT - Tenant Data**
    * The primary AI workflow responsible for interpreting tenant-related communications and extracting key data points.
* **2. 🤖🛠️ Email Storage into Database for AI Context**
    * The pipeline for securely ingesting and structuring incoming email data to be used as context for the AI agent.
* **3. 🤖🛠️ Email AI Agent Data Ingestion Pipeline**
    * Manages the entire process of preparing and feeding email data into the AI model for processing and learning.
* **4. 🤖 Email AI Agent**
    * The core function that uses AI to understand email intent, classify communications, and suggest or execute next steps.

### 7. 🗓️ Renewals Reminder Automation
* **1. 0 Appfolio Extract Ingestion into Supabase**
    * Extracts a list of upcoming lease expirations from Appfolio and feeds the data into Supabase.
* **2. 1.0 Monday.com Webhook Catcher!**
    * Receives signals from the Renewal board to initiate specific steps in the reminder process.
* **3. 1.1 Fetch Tenant Information**
    * Retrieves detailed tenant and lease data necessary for composing personalized renewal reminders.
* **4. 1.2.1 Send Email Reminder**
    * Sends the first automated email notification to the tenant regarding their upcoming lease renewal.
* **5. 1.2 Email Reminder Automation**
    * The overall control flow for sending scheduled renewal reminder communications.
* **6. 1 Email Reminder Automation [With Webhook]**
    * The primary, automated process triggered by a webhook for standard renewal reminders.
* **7. 1 [Manual Reminders] Email Reminder Automation [With Webhook]**
    * A separate flow for triggering renewal reminders manually when needed, using the same core mechanism.
* **8. Calendly -> Monday Routine Assessment Update**
    * Integrates tenant-scheduled routine assessments via Calendly directly into the Monday board.

### 8. 🚪 Tenant Move Out Automation
* **1. 2.0 Tenant Move Out Automation**
    * The master workflow that handles all steps of a tenant move-out, from notice to final closeout.
* **2. 2.1 MO Intimation Email to Owner**
    * Sends the initial automated notification to the property owner upon receiving a formal move-out notice.
* **3. 3.0 Notify Owner of Tenant Move Out**
    * Follow-up or scheduled notification to the owner providing details or next steps for the move-out process.
* **4. 3.1 MO Intimation Email to Owner copy**
    * A duplicate or secondary path for owner notification, potentially for testing or backup.
* **5. Appfolio -> Monday Move Out Notification Update copy**
    * Transfers the move-out details from Appfolio and updates the corresponding Monday item.
* **6. Gmail reply -> Monday - Tenant Intent Update [Aaron]**
    * A specialized agent that processes email replies from 'Aaron' regarding move-out intent and updates the Monday board.
* **7. Gmail reply -> Monday - Tenant Intent Update [Lenny]**
    * A specialized agent that processes email replies from 'Lenny' regarding move-out intent and updates the Monday board.
* **8. Gmail reply -> Monday - Tenant Intent Update [Tom]**
    * A specialized agent that processes email replies from 'Tom' regarding move-out intent and updates the Monday board.