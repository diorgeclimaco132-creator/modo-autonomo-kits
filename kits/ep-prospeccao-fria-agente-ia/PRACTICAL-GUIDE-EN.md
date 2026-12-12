# Self-Hosted Cold Outreach: Replace $100/mo SaaS with Open Source AI

In late 2026, standard B2B sales automation suites charge upwards of $100/month per seat just to run template-driven cold outbound. With the open source **Sellbird** agent, you can host your own targeted scraping and email generation engine while paying strictly for actual compute and token usage.

---

## Real Monthly Cost Breakdown (2026)

| Item | Monthly Cost ($) | Notes |
| :--- | :--- | :--- |
| Cloud VPS (2 vCPU / 4 GB RAM) | $6.00 | Handles headless Chromium, worker tasks, and local queue |
| Secondary Sending Domains (3x) | $2.50 | Monthly amortized cost to isolate deliverability |
| Outbound Mailboxes (4x accounts) | $9.00 | Dedicated Google Workspace or specialized inbox providers |
| Model API Consumption (Claude / Gemini) | $3.80 | ~1,000 fully scraped and tailored enterprise drafts |
| **Total Monthly Investment** | **$21.30** | **Saves roughly $80/mo compared to commercial tools** |

---

## Step-by-Step Installation

### 1. Clone the Repository
```bash
git clone https://github.com/sellbird/agent
cd agent
```

### 2. Configure Environment Keys
Set up your configuration from the baseline template:
```bash
cp .env.example .env
export ANTHROPIC_API_KEY="YOUR_REDACTED_SECRET_PLACEHOLDER"
```

### 3. Deploy the Worker Stack
Start the containerized scraping pool, queue listener, and SMTP rotator:
```bash
docker compose up -d --build
```

Confirm healthy startup output:
```text
✓ Worker initialized on port 8080
✓ SMTP rotation engine active (4 mailboxes)
```

### 4. Feed Prospect Data
Place your CSV file into `data/queue/leads.csv` containing: `contact_name`, `company_name`, `website_url`, `work_email`.
The scraper visits each URL, generates bespoke pitch angles via LLM synthesis, and places tailored drafts into the staging queue for human validation.

---

## Reference Implementations
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): Production CRM schema and contact management.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip): Prompt assembly and context window management.
- [n8n-io/nod](https://github.com/n8n-io/nod): Automated webhook handling and event dispatching.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice): Webhook events and agent feedback loops.