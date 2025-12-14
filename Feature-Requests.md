# Feature Requests

This page serves as the centralized list for all proposed new automations and enhancements. New requests should be added to the top of the **"💡 Proposed Features"** section, using the established format for quick logging and review.

---

## 📋 Legend

| Icon | Status | Description |
| :---: | :--- | :--- |
| **💡** | **Idea** | New request; needs definition/review. |
| **🛠️** | **Defined** | Scope and steps are clear; ready for technical planning. |
| **✅** | **Approved** | Feature is prioritized and scheduled for development. |
| **🏗️** | **In Progress** | Currently being built/tested by the team. |

---

## 💡 Proposed Features

### 1. **💡** Automated Showing Feedback & Owner Report Generation

> **Goal:** Automate tenant/agent follow-up after showings and aggregate showing volume data to generate draft weekly listing reports for owners.
> 
> **Systems:** Broker Bay (Email/Webhooks), Email Monitor, SMS Service, Monday.com (Listing Board), Email/Outreach Service.
> 
> **Request By:** True Guard Property Management | **Date:** 2025-12-11
> 
> **Summary:**
> * *Short description of the workflow:* When a showing occurs (via Broker Bay notification), automatically send a text/email to the prospect thanking them and requesting application intent feedback. Simultaneously, aggregate all showing data linked by Property ID to create a DRAFT weekly "Showing Report" email for the PM to review and send to the owner.
> * **Priority:** High

### 2. **💡** Automated New PM Client Onboarding/Leads Intake

> **Goal:** Automate the extraction, tracking, and initial communication for paid "APM LeadInbox" Owner Leads to accelerate the sales process.
> 
> **Systems:** Gmail/Email Monitor, Monday.com (New PM Client Leads Board), SMS Service, Email/Outreach Service.
> 
> **Request By:** True Guard Property Management | **Date:** 2025-12-08
> 
> **Summary:**
> * *Short description of the workflow:* When a new "APM LeadInbox" email is received, the system must extract owner/property data and create a new item on the "New PM Client Leads" Monday board. This triggers an immediate text message (to schedule a call) and an email (with company info/PDFs) to the new lead.
> * **Priority:** High

### 3. **💡** Automated Property Lead List Generation

> **Goal:** Generate a targeted list of property addresses from public listing sites to feed into the marketing outreach workflow.
> 
> **Systems:** Internal Workflow Engine (N8N/similar), External Property Listing Sites, Contact Info Disclosure Service.
> 
> **Request By:** True Guard Property Management | **Date:** 2025-12-11
> 
> **Summary:**
> * *Short description of the workflow:* System needs to scan property listing sites for addresses matching criteria, paginate through results to acquire a comprehensive list, and then process addresses to obtain owner contact details for marketing.
> * **Priority:** High
