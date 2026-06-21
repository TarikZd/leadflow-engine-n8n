# 📋 LeadFlow Engine (n8n Edition): Active Tasks

**Product:** The LeadFlow Engine — Self-Hosted Sales Automation OS (n8n Edition)

This document tracks all development tasks for this template. Strictly adhere to the `AGENTS.md` protocol.

- `[ ]` uncompleted tasks
- `[/]` in progress tasks
- `[x]` completed tasks

---

## 🏃 Current Sprint

### Foundation
- [ ] **C1: [DESIGN] ⚡CRITICAL - Define n8n Workflow Architecture**
  - **Impact:** `blueprint/`
  - **Details:** Map out the full n8n workflow: Apify webhook trigger → data transformation → Monday.com item creation. Define all required nodes and credential placeholders.
  - **Affiliate Check:** Requires Hostinger VPS affiliate link for self-hosting guide.

- [ ] **C2: [CONTENT] ⚡CRITICAL - Draft Notion Dashboard Design**
  - **Impact:** `notion_workspace/`
  - **Details:** Design the Notion template page layout for the n8n edition. Must include the "Start Here" toggle, the Monday.com CRM embed, the Automation Control Panel (n8n self-hosted panel link), and the Apify scraper links.
  - **Affiliate Check:** Monday.com, Apify, Hostinger affiliate links required.

### Blueprint
- [ ] **H1: [AUTOMATION] 🔴 HIGH - Build n8n JSON Workflow Blueprint**
  - **Impact:** `blueprint/`
  - **Details:** Build the exportable n8n `.json` workflow file. Must include: Apify webhook node (trigger), data mapping nodes, Monday.com API node (create item). Strip all credentials before export.
  - **Affiliate Check:** N/A

### Content
- [ ] **H2: [CONTENT] 🔴 HIGH - Draft Setup Guide (n8n Self-Hosted Edition)**
  - **Impact:** `setup_guide/`
  - **Details:** Write the full buyer setup guide covering: (1) How to self-host n8n on a VPS (Hostinger), (2) How to import the workflow JSON, (3) How to connect Apify scraper webhook, (4) How to connect Monday.com API. Must include FTC disclosure and all affiliate links.
  - **Affiliate Check:** ⚠️ Monday.com + Hostinger VPS + Apify affiliate links required.

### Marketing
- [ ] **H3: [MARKETING] 🔴 HIGH - Create Notion Marketplace Listing (n8n Edition)**
  - **Impact:** `marketing/`
  - **Details:** Write SEO-optimized Notion Marketplace product listing. Title: "The LeadFlow Engine — Self-Hosted Sales Automation OS (n8n Edition)". Target keywords: n8n notion template, self-hosted CRM, open source sales OS.
  - **Affiliate Check:** N/A

- [ ] **M1: [CONTENT] ⚠️ MEDIUM - Record Loom Demo Video (n8n Edition)**
  - **Impact:** `marketing/`
  - **Details:** Write the Loom video script showing the n8n workflow processing an Apify scrape and populating Monday.com automatically.
  - **Affiliate Check:** N/A
