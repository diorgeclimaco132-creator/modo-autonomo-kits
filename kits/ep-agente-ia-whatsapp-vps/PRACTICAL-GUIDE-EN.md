# Production Guide: Autonomous WhatsApp Sales & Billing Agent on Cheap VPS (2026)

Deploy a self-hosted, 24/7 conversational sales representative on WhatsApp that quotes, issues instant dynamic invoices, and validates payments for cents on a low-cost VPS.

---

## 1. Monthly Cost Breakdown (United States - US$)

| Component | Provider / Tool | Monthly Cost |
| :--- | :--- | :--- |
| **1 vCPU / 2GB RAM Cloud VPS** | Hetzner Cloud / DigitalOcean / Vultr | $4.00 to $6.00 |
| **WhatsApp Engine Layer** | [nightly-labs/openbot](https://github.com/nightly-labs/openbot) (Self-hosted) | $0.00 (FOSS) |
| **Session & State Store** | SQLite / Redis in Docker | $0.00 |
| **LLM Inference** | Gemini 2.5 Flash / Fast Agent Model | ~$0.005 to $0.01 per completed deal |
| **Total Estimated Run Cost** | 24/7 Dedicated Server Setup | **Under $6.00/month** |

---

## 2. Reference Architecture Repositories
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) — CRM contact schema and conversational deal pipelines.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) — WhatsApp engine integration.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Autonomous agent state preservation.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) — Audio note parsing.
- [n8n-io/nod](https://github.com/n8n-io/nod) — Declarative event wiring.

---

## 3. Fast Deployment Steps

### Step 1: Initialize VPS Workspace
```bash
sudo apt update && sudo apt install -y docker.io docker-compose git
mkdir -p ~/whatsapp-billing-agent && cd ~/whatsapp-billing-agent
```

### Step 2: Configure Runtime Orchestrator
Set up the agent trigger listener alongside the headless WhatsApp container. Run the runtime with your model key:
```bash
$ agent-runtime trigger --lead=tech-studio
[MCP] invoking tool: generate_dynamic_invoice
✓ Order created: ORD-8841 | Total: $150.00
✓ Stripe dynamic link sent via WhatsApp in 210ms
✓ Payment webhook confirmed: status=PAID in 38s
```

---

## 4. Production Safeguards
- **Idempotent Checkout Calls:** Ensure payment requests verify active pending orders before creating new invoices.
- **Human Fallback:** Route leads directly to human operators if uncertainty score exceeds 0.35.
- **Rate Limiting:** Throttle responses to simulate natural reading cadence and protect API limits.