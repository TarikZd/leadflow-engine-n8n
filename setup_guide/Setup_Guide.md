# 🚀 Automated Sales OS: Self-Hosted n8n Setup Guide

Welcome to the Automated Sales OS (n8n Edition)! This guide will walk you through exactly how to deploy your self-hosted n8n engine, connect your CRM (Monday.com), and launch your lead generation scrapers.

---

## Step 1: Set Up Your CRM (Monday.com)

Monday.com is the heart of your operating system. It’s where all your leads, contacts, and statuses will be securely managed.

1. **Create an Account:** If you don't have one yet, sign up here: [Create Monday.com Account]([PENDING: Please provide your Monday.com Affiliate Link])
2. **Build the Board:** Inside Monday.com, create a new Board. You MUST create the following columns exactly as named so the automation connects properly:
   - `Lead Status` (Status column type)
   - `LinkedIn URL` (Link column type)
   - `Scraped Email` (Email column type)
   - `Website` (Link column type)
   - `Contact Phone` (Phone column type)
   - `AI Pitch` (Long Text column type)
   - `Source` (Dropdown or Status column type)
3. **Get Your Credentials:** Click your profile icon, go to **Developers > My Access Tokens**, and generate an API Token. You will need this for Step 2.

---

## Step 2: Deploy n8n on a VPS

Self-hosting n8n saves you thousands of dollars in automation fees compared to Zapier or Make.com.

### 1. Zero Trust Setup (Cloudflare Tunnel)
Before setting up the VPS, create a secure tunnel in the Cloudflare Dashboard:
1. Navigate to **Zero Trust** -> **Networks** -> **Tunnels**.
2. Click **Add a tunnel** and select **Cloudflare Tunnel (connector)**.
3. Name it (e.g., `n8n-vps`) and copy your **Tunnel Token** from the Docker instructions.
4. Route your subdomain (e.g., `moorishn8n.ziadtarik.website`) to Service: `HTTP` and URL: `n8n:5678`.

### 2. VPS Deployment (Docker Compose)
1. SSH into your 2GB RAM Linux VPS:
   ```bash
   ssh root@<YOUR_VPS_IP>
   ```
2. Upload the `docker-compose.yml` and `.env` files from the `n8n-infrastructure/` folder.
3. Put your Cloudflare Tunnel Token into the `.env` file.
4. Launch the services:
   ```bash
   docker compose up -d
   ```
5. Navigate to your custom subdomain (e.g. `https://moorishn8n.ziadtarik.website`) in your browser to initialize n8n.

---

## Step 3: Import and Map the Automation Blueprint

1. **Download the Blueprint:** Download the pre-built blueprint file here: [📥 Download n8n Blueprint](n8n-contact-workflow.json)
2. **Import the Scenario:** Inside n8n, create a new workflow ➔ Click the gear icon / menu ➔ Select **Import from File** and upload the JSON blueprint.
3. **Configure the Monday.com Node:**
   - Authorize Monday.com using the API token generated in Step 1.
   - Select your leads board and map the webhook parameters to your Monday.com columns.
4. Toggle the workflow to **Active**.

---

## Step 4: Launch Your Scrapers (Apify)

1. **Access the Scraper:** Go to the official Google Maps Local Business Scraper here: [Apify Maps Scraper](https://apify.com/moorish-dev/google-maps-local-business-scraper?fpr=4zc7bw)
2. **Configure Webhook:** Scroll down to the **Integrations** tab in Apify, click **Add Webhook**, and paste the webhook URL copied from your n8n workflow trigger node. Set event to **Run succeeded**.
3. **Start Scraping!** Click **Save & Start**. Leads will automatically start flowing into your Monday.com board!

---

## 📚 Video Walkthrough & Support
🎥 **[Watch the 2-Minute Setup Video]([PENDING: Loom Setup Video Link])**

---

> ⚖️ **FTC Affiliate Disclosure:** This guide contains affiliate links to the software tools required to run this operating system (Monday.com, Hostinger VPS, and Apify). If you sign up using these links, I earn a small commission at zero extra cost to you. This helps support the development of this OS!
