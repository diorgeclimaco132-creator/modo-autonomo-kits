---
name: playwright-mcp-browser-automation
description: Use Claude Code with Model Context Protocol (MCP) and Playwright to autonomously navigate internal portals, authenticate with stored sessions, extract data, and download files.
---

# Playwright MCP Autonomous Web Automation Skill

This skill enables an autonomous agent (Claude Code / OpenCode / Gemini CLI) to command a real browser instance through the Playwright MCP server (`@modelcontextprotocol/server-playwright`). It is designed for enterprise web tasks such as downloading invoices, scraping dynamic dashboards, and automating administrative workflows without custom scraping scripts.

## Reference Architectures & Repositories

Review these foundational open-source projects for patterns in agent workflows, browser automation, and CRM integrations:
- **DeskcommCRM**: [https://github.com/melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) — Enterprise CRM and customer record workflows.
- **Paperclip AI**: [https://github.com/paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Agent-to-browser orchestration and multi-tool pipelines.
- **OpenBot**: [https://github.com/nightly-labs/openbot](https://github.com/nightly-labs/openbot) — Autonomous autonomous agent task runners.
- **DeskVoice**: [https://github.com/DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) — Real-time event and voice interfaces.
- **n8n NOD**: [https://github.com/n8n-io/nod](https://github.com/n8n-io/nod) — Automated workflow orchestration node patterns.
- **YouTube Growth**: [https://github.com/melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth) — Analytics extraction and pipeline patterns.

---

## Tools Provided by Playwright MCP

Once configured, the agent receives access to these primary tools:
- `browser_navigate`: Opens any HTTP/HTTPS URL.
- `browser_click`: Clicks elements identified by CSS selectors or accessibility labels.
- `browser_fill`: Enters text or credentials into input fields.
- `browser_download`: Handles browser download dialogs and saves target files (e.g., PDF invoices, CSVs) to local storage.
- `browser_screenshot`: Captures current page state for visual inspection.

---

## Prerequisites & Installation

1. **Node.js Runtime** (v20+ or v22 LTS):
   ```bash
   node -v && npm -v
   ```
2. **Install Playwright Browsers**:
   ```bash
   npx -y playwright install --with-deps chromium
   ```
3. **Register MCP Server with Claude Code**:
   ```bash
   claude mcp add playwright npx -y @modelcontextprotocol/server-playwright
   ```

---

## Execution Workflow

### Step 1: Pre-run Isolation Check
Always verify that target download directories exist before triggering file downloads:
```bash
mkdir -p ./downloads/invoices
```

### Step 2: Running Autonomous Batch Task
Invoke Claude Code with clear success criteria and bounds:
```bash
claude "Acesse o portal 'https://compras.empresa.local', faça login com a sessão ativa, filtre as notas fiscais do mês atual e salve os 50 primeiros PDFs na pasta ./downloads/invoices/"
```

### Step 3: Safety Guardrails & Human-in-the-Loop
- Never allow the agent to input production credit cards or submit irreversible deletion requests without confirmation.
- Keep authentication tokens in `.env` or use persistent browser profile directories (`user_data_dir`) so cleartext passwords are not passed inside prompts.
- Enforce headless mode in CI/CD pipelines, but use headed mode during development (`HEADLESS=false`) to debug visual selectors.
