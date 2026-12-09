# Production Guide: Autonomous Web Browsing with Claude Code and Playwright MCP (2026)

Repetitive manual operations—such as retrieving supplier invoices, filling compliance portals, or exporting daily operational metrics from SaaS dashboards lacking open APIs—no longer require custom scraper maintenance. 

By leveraging the **Playwright Model Context Protocol (MCP)** server, Claude Code directly controls a real headless or headed browser to reason, interact, and execute tasks autonomously.

---

## 1. System Overview

The `@modelcontextprotocol/server-playwright` package exposes structured browser control tools directly into the Claude workspace:
- `browser_navigate`: Loads target URLs and handles redirects.
- `browser_click`: Interacts with dynamic buttons, dropdowns, and pagination.
- `browser_fill`: Inputs structured data and search filters.
- `browser_download`: Captures and organizes downloaded artifacts.

### Recommended Architectural References
Review these active repositories for structural patterns regarding agent tools and enterprise integrations:
- [Paperclip AI](https://github.com/paperclipai/paperclip): Open agent browser coordination.
- [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): Business document and customer record handling.
- [OpenBot](https://github.com/nightly-labs/openbot): Autonomous agent loops.
- [DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice): Low-latency agent events.
- [n8n NOD](https://github.com/n8n-io/nod): Event-driven node pipelines.

---

## 2. Infrastructure & Cost Breakdown (December 2026)

| Component | Estimated Cost | Notes |
| :--- | :--- | :--- |
| **Model Tokens (Claude Code)** | $0.02 – $0.05 per batch | Cost per 50-step navigation run |
| **Playwright MCP Server** | $0.00 (Open Source) | Free community standard server |
| **Cloud VPS (Optional)** | $5.00 – $8.00/month | For automated cron/headless execution |
| **Total to start** | **<$10.00** | Completely runnable on local machines |

---

## 3. Step-by-Step Installation

### Step 1: Initialize Playwright Runtime
Ensure Node.js 20+ or 22+ LTS is active, then install Chromium system binaries:
```bash
npx -y playwright install --with-deps chromium
```

### Step 2: Register Playwright MCP in Claude Code
Run the single-line MCP registration command:
```bash
claude mcp add playwright npx -y @modelcontextprotocol/server-playwright
```
Expected output:
```text
✓ Server 'playwright' linked to Claude Code workspace
> Tools available: browser_navigate, browser_click, browser_fill, browser_download
```

### Step 3: Run the Autonomous Flow
Prepare a local destination directory and execute your prompt:
```bash
mkdir -p ./downloads/invoices
claude "Open supplier portal at 'https://portal.supplier.local', navigate to Invoices, filter by the current billing cycle, and fetch 50 invoices into ./downloads/invoices/"
```

---

## 4. Production Safety Rules
1. **Credential Hygiene**: Store session states or authentication cookies via persistent browser contexts rather than injecting passwords into conversation histories.
2. **Human Approval**: Require explicit approval on buttons containing critical mutations (`Submit Payment`, `Delete Data`).
3. **Artifact Verification**: Validate that downloaded PDFs have a non-zero byte size before terminating the agent process.
