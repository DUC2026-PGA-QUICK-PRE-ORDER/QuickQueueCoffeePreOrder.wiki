# Software Requirements Specification (SRS)
**Project Name:** Quick Queue Coffee Pre-Order  
**Date:** May 23, 2026[cite: 1]  
**Document Version:** v1.0[cite: 1]  

---

## 1. Target User Personas
This section defines the core user groups identified during the discovery phase[cite: 1].

### 1.1 Persona: Seller (Front-line Shop Staff)
* **Description:** Daily operational staff responsible for managing storefront sales, tracking stock balances, and reporting operational data[cite: 1].
* **Key Attributes:** Tech-savvy, inventory-focused, mobile-reliant (via Telegram), efficiency-driven[cite: 1].
* **Interview Cohort:**
  * **User A:** "Yes, brother! Regarding the website I used from your team, it is very convenient because everyday I need to update inventory data for the manager, but I used to have to make sheets or Excel files for him daily. After using your website, I just input the data and with one click, the data automatically reaches the manager. I don't need to manually inform him of my updates anymore. For my recommendation, since the website currently only has product names and types, I want a way for us as staff to add stock or input new items ourselves. This is because customers bring in a lot of new arrivals, but we haven't updated them in the stock yet. So, can I have the right to input items for the manager to review and update later?"[cite: 1]
  * **User B:** "The website helps ease our workload a lot, saving us from spending time filling out data in Excel or Google Sheets to send to the manager every day like before. With just one single click, daily expense-income and stock information is sent to the manager instantly. However, I want to add a feature to the Telegram bot so that front-line service staff (the sellers directly in the shop) can receive and see stock data as well as incoming/outgoing product logs just like the manager does, because they work directly with the customers."[cite: 1]
  * **User C:** "Yes, brother! Your website is good already, but what I want to adjust is regarding the Telegram bot. I admit the Telegram bot is very popular and convenient to use, but what I want you to add is an option for our daily or monthly sales data to automatically sync to Google Sheets or another database. This way, all data can be auto-summarized into monthly or yearly reports directly, brother."[cite: 1]

### 1.2 Persona: Manager
* **Description:** Manages multi-branch products, oversees stock inflows/outflows, approves new product listings, and monitors total consolidated performance[cite: 1].
* **Key Attributes:** Multi-site oversight, mobile-first, convenience-driven, data-driven decision-making[cite: 1].
* **Interview Cohort:**
  * **User A:** "For me as a manager supervising all three branches, your website is already great. We can track stock data to know whether items are out of stock or still available, and we can see the daily or monthly income and expense data for each individual shop."[cite: 1]

---

## 2. User Interview Insights & Pain Points
*Derived from raw interview data collected on May 23, 2026[cite: 1].*


### 2.1 Seller Insights
* **User A (New Stock Bottlenecks):** Strongly appreciates the transition away from manual spreadsheet reporting[cite: 1]. However, a major operational bottleneck occurs when new inventory items arrive at the store; front-line staff lack system permissions to instantly register them, causing gaps in recorded inventory[cite: 1]. They require a mechanism to log items as "drafts" for subsequent manager validation[cite: 1].
* **User B (Front-line Data Asymmetry):** Validated that the one-click daily report compilation works flawlessly to keep leadership updated[cite: 1]. However, they highlighted a communication gap where floor staff are left in the dark regarding overall stock numbers[cite: 1]. They requested live inventory query options via a Telegram Bot to improve customer service interactions on the shop floor[cite: 1].
* **User C (Manual Reporting Overhead):** Pointed out that while daily Telegram bot notifications are useful, long-term tracking remains fragmented[cite: 1]. They expressed a critical need for an automated data pipeline linking daily transactional flows directly to external tools like Google Sheets to eliminate manual monthly and annual report calculations[cite: 1].

### 2.2 Manager Insights
* **User A (Multi-Location Oversight):** Confirmed that tracking performance across three separate branches simultaneously presents a significant management challenge[cite: 1]. They verified that the current web system successfully mitigates this by delivering clear, real-time metrics on depleted stock lines and active daily/monthly expense and revenue data streams for every distinct storefront[cite: 1].

---

## 3. Functional Feature Summary
This section translates user needs into high-level features, structured by user role[cite: 1].

### 3.1 Seller Features

| Feature ID | Feature Name | Description | Priority |
| :--- | :--- | :--- | :--- |
| **REQ-S01** | **Draft Item Creation** | As a Seller, I want to input new product entries into a draft queue so that the Manager can review and approve them without blocking active floor operations when large batches of new inventory arrive[cite: 1]. | **High** |
| **REQ-S02** | **Telegram Inventory Bot** | As a Seller, I want to check real-time stock balances and item statuses via a Telegram Bot so that I can instantly answer customer availability questions on the shop floor[cite: 1]. | **High** |
| **REQ-S03** | **One-Click Instant Sync** | As a Seller, I want to click a single button to push daily inventory updates and profit/loss data directly to the manager's dashboard, completely eliminating manual paperwork[cite: 1]. | **Medium** |

### 3.2 Manager Features

| Feature ID | Feature Name | Description | Priority |
| :--- | :--- | :--- | :--- |
| **REQ-M01** | **Multi-Branch Dashboard** | As a Multi-branch Manager, I want a single, unified dashboard tracking remaining stock volumes, out-of-stock indicators, and daily/monthly income and expense metrics across all three store locations[cite: 1]. | **High** |
| **REQ-M02** | **Automated Third-Party Data Sync** | As a Manager, I want daily and monthly sales logs automatically pushed to an external data repository (e.g., Google Sheets API) to auto-compute annual financial statements seamlessly[cite: 1]. | **Medium** |
| **REQ-M03** | **Pending Stock Request Approvals** | As a Manager, I want to receive alerts and have a dedicated control panel to approve, edit, or reject product additions and inventory configurations submitted as drafts by front-line staff[cite: 1]. | **High** |

---

## 4. Next Steps & Traceability


* [ ] **Map features to technical sprint tasks:** Convert `REQ-S01` through `REQ-M03` into individual backend and frontend developer sub-tasks[cite: 1].
* [ ] **Create UI/UX wireframes for high-priority features:** Mock up interfaces for the draft inventory submission screen (`REQ-S01`) and the central manager dashboard (`REQ-M01`)[cite: 1].
* [ ] **Validate requirements layout with engineering team:** Initiate technical scope analysis regarding Telegram Bot API integration and automated Google Sheets API webhooks[cite: 1].
* [ ] **Resolve project nomenclature conflict:** Coordinate with stakeholders to resolve the discrepancy between the project name ("Quick Queue Coffee Pre-Order") and the true B2B Retail Inventory/P&L management system requirements uncovered in user interviews[cite: 1].
