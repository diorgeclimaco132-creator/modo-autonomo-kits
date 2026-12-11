# n8n Desktop Agent: Auto-Cancel SaaS & Collect Invoices

This production guide walks you through setting up an autonomous desktop engine built on **Electron**, **Nod**, and **n8n** in **December 2026**. The agent leverages vision-based computer use to cancel hidden SaaS subscriptions and download invoice PDFs inside a sandboxed workspace, protected by human approval gates.

---

## 1. Reference Architecture & Repositories
- [n8n-io/nod](https://github.com/n8n-io/nod): Official desktop node engine and MCP connector.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip): Computer-use primitives and process isolation.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot): Visual coordinate mapping and desktop navigation.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice): Electron desktop client patterns.
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): CRM integration and invoice tracking.
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth): Execution telemetry and logging models.

---

## 2. Infrastructure & API Cost Estimates (2026)

| Item | Estimated Cost | Billing Type |
| :--- | :--- | :--- |
| Self-hosted n8n VPS (2 vCPU, 4GB RAM) | $6.00 to $9.00 | Monthly |
| Vision API (Gemini 2.5 Flash / Claude) | $0.004 to $0.01 per run | Pay-as-you-go |
| Nod & Electron Stack | $0.00 (Open-Source) | Free |
| **Total Estimated Operating Cost** | **~$7.50 / month** | Based on ~200 actions/mo |

---

## 3. Step-by-Step Implementation

### Step 1: Install Nod Desktop Runtime
Install the desktop runner globally:

```bash
npm install -g @n8n/desktop-node
mkdir -p ~/nod-workspace && cd ~/nod-workspace
```

### Step 2: Establish the MCP Bridge
Connect the desktop node engine to your self-hosted n8n:

```bash
$ n8n-desktop-node --connect mcp://local.nod
# Output:
# ✓ Enclave authenticated with self-hosted n8n
```

### Step 3: Run Sub-Cancellation Task in Isolated Browser
Dispatch the workflow with strict sandboxing enabled:

```bash
$ task: cancel_sub domain=predatory-tool.com
# Output:
# ✓ Chromium isolado iniciado em 420ms
# ⚠️ High-impact action flagged: Subscription cancellation.
# Human confirmation token dispatched to n8n webhook.
```

### Step 4: Confirm Action & Execute Click
Once approved via n8n notification:

```bash
# ✓ Coordenada clicada com sucesso: [x:842, y:310]
# ✓ Cancelamento confirmado via webhook
```

---

## 4. Security & Production Checklist
- Keep `NOD_WORKSPACE_ISOLATED=true` to prevent leaking personal browser session cookies.
- Implement strict `humanApprovalRequired: true` for all DOM clicks mutating state or executing payments.
- Validate returned screenshot diffs before logging the task as successful in n8n.
