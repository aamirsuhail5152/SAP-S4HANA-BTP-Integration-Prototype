# SAP S/4HANA & BTP Integration & Process Automation Prototype

A hands-on enterprise integration and workflow automation prototype built using **SAP BTP Integration Suite (Cloud Integration)**, **SAP Build Process Automation**, **Postman**, and **SAP S/4HANA Cloud Public Edition (Trial)**.

> **Project Scope Disclaimer:** This is a conceptual and hands-on BTP learning prototype built using sanitized sample data and a mock target endpoint (`postman-echo.com/post`). Because the shared SAP S/4HANA Cloud Public Edition Basic Trial locks inbound APIs and custom configuration, S/4HANA was used for Fiori Launchpad and Procure-to-Pay data model exploration rather than live inbound API posting.

---

## 1. Business Problem & Objective

Manual supplier onboarding and email-based invoice approvals create data entry errors, duplicate vendor records, and approval bottlenecks between Procurement and Finance teams. This prototype demonstrates a **Clean Core** side-by-side architecture on SAP BTP:
* **Vendor Onboarding Integration:** Validates and routes external supplier registration payloads through SAP Integration Suite using OAuth 2.0 authentication.
* **Invoice Approval Automation:** Automates multi-tier invoice approvals in SAP Build Process Automation based on invoice value thresholds.

---

## 2. Solution Architecture

**Flow 1 — Vendor Onboarding (SAP Integration Suite)**
1. **Vendor Portal / Postman:** Sends `HTTPS POST` with JSON payload and OAuth 2.0 Bearer Token to `/http/vendor/onboard`.
2. **SAP Integration Suite (`IF_Vendor_Onboarding`):** Authenticates the caller, evaluates routing conditions, and forwards the payload via the HTTP Receiver Adapter.
3. **Mock Target Endpoint (`postman-echo.com/post`):** Simulates the target S/4HANA Business Partner API and returns a `200 OK` confirmation.

**Flow 2 — Invoice Approval (SAP Build Process Automation)**
1. **Trigger Form (`Invoice Submission Form`):** Captures `Invoice Number`, `Vendor Name`, `Invoice Amount`, and `PO Number`.
2. **Decision Branching (`Vendor_Invoice_Approval v1.0.0`):**
   * Below `₹25,000` -> Routes to **Team Manager Approval** in My Inbox
   * `₹25,001` to `₹1,00,000` -> Routes to **Department Head Approval** in My Inbox
   * Above `₹1,00,000` -> Routes to **Finance Head Approval** in My Inbox

---

## 3. Field Mapping (Vendor Onboarding)

| Source Field (Portal JSON) | Target S/4HANA Concept (Business Partner) | Data Type | Validation / Rule |
| :--- | :--- | :--- | :--- |
| `vendorName` | Business Partner Name (`BusinessPartnerName`) | String | Mandatory |
| `country` | Country / Region Key (`Country`) | String (ISO) | Mandatory (`IN`) |
| `taxIdentifier` | Tax Number (`BPTaxNumber`) | String | Mandatory (`TEST-TAX-1001`) |
| `email` | Communication Email (`EmailAddress`) | String | Valid email format |
| `contactPerson` | Contact Person Name (`FullName`) | String | Optional / Contact details |

---

## 4. Verified Test Cases & Results

| Test ID | Scenario | Input / Condition | Expected Result | Actual Verified Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **INT-01** | Valid Vendor Onboarding Call | Valid JSON + OAuth 2.0 Bearer Token (`POST /http/vendor/onboard`) | `200 OK` & iFlow status `Completed` | **Passed** — Returned `200 OK` (`2.47s`); Monitor log `Completed` (`1s 535ms`) |
| **INT-02** | Unauthorized API Request | `POST /http/vendor/onboard` without Bearer token | `401 Unauthorized` | **Passed** — Blocked with `401 Unauthorized` (`127ms`) |
| **INT-03** | Wrong HTTP Method Check | `POST` to a `GET`-only status endpoint | `404 Not Found` | **Passed** — Confirmed method mismatch behavior |
| **BPA-01** | Low-Value Invoice Routing | `INV-1001`, Amount: `20,000`, `PO-10001` | Route to **Team Manager Approval** | **Passed** — Routed to Team Manager in My Inbox; instance `Completed` |
| **BPA-02** | Mid-Value Invoice Routing | `INV-1002`, Amount: `80,000`, `PO-10002` | Route to **Department Head Approval** | **Passed** — Routed to Department Head in My Inbox; instance `Completed` |
| **BPA-03** | High-Value Invoice Routing | `INV-1003`, Amount: `1,50,000`, `PO-10003` | Route to **Finance Head Approval** | **Passed** — Routed to Finance Head in My Inbox; instance `Completed` |

---

## 5. Key Troubleshooting & Technical Learnings

* **OAuth 2.0 Token Endpoint vs. Runtime URL (`401 Unauthorized`):** Initial calls failed with `401` because the runtime endpoint URL was entered as the Access Token URL. Pointing Postman to the BTP service key's authentication `/oauth/token` URL resolved token generation.
* **S/4HANA Master-to-Transactional Data Linkage:** Inspected Standard Purchase Order `4500068756` in S/4HANA Fiori Launchpad to trace how Master Data (Supplier `USSU-TRL12`, Material `MZ-RM-AA01`, Company Code `1710`, Plant `1710`) governs transactional documents.
* **Clean Core Separation of Concerns:** Kept core ERP data models untouched while orchestrating external API connectivity in **Integration Suite** and human approval logic in **SAP Build Process Automation**.

---

## 6. Execution Evidence (Screenshots)

1. ![S/4HANA Purchase Order & Master Data Mapping](screenshots/01-s4hana-purchase-order.png)
2. ![Postman OAuth 2.0 Success (200 OK)](screenshots/02-postman-200-success.png)
3. ![Postman Security Check (401 Unauthorized)](screenshots/03-postman-401-unauthorized.png)
4. ![Integration Suite iFlow Design](screenshots/04-integration-suite-iflow.png)
5. ![Integration Suite Message Monitoring](screenshots/05-integration-suite-monitor.png)
6. ![SAP Build Process Automation Workflow](screenshots/06-sap-build-workflow.png)
7. ![SAP Build My Inbox Approval Tasks](screenshots/07-sap-build-inbox-approvals.png)
8. ![SAP Build Process Monitoring](screenshots/08-sap-build-monitor-completed.png)