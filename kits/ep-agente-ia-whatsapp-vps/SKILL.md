---
name: autonomous-whatsapp-sales-billing-agent
description: Autonomous sales and billing WhatsApp agent running self-hosted on a cheap VPS with MCP tools for real-time checkout and payment reconciliation.
---

# Autonomous WhatsApp Sales & Billing Agent (Self-Hosted VPS)

## Overview
This skill enables an autonomous AI agent to handle conversational qualification, catalog recommendation, dynamic invoice generation (Pix / Stripe), and payment confirmation directly over WhatsApp on a low-cost VPS instance (~R$ 29,00/mês or ~$5.00/mo in 2026).

## Studied Reference Architectures
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) — CRM data models & conversation state routing.
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth) — Lead conversion funnels & programmatic messaging.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Autonomous agent context retention and orchestration.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) — Audio note parsing & real-time webhook streaming.
- [n8n-io/nod](https://github.com/n8n-io/nod) — Declarative event piping & lightweight container pipelines.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) — Resilient WhatsApp socket connection and session management.

## Core Execution Steps

### 1. Ingress & Routing (`trigger: Mensagem Recebida`)
- Listen to incoming WhatsApp webhooks via open-source socket gateways (e.g., Evolution API or OpenBot).
- Filter duplicate events using Redis idempotency key: `whatsapp:msg:${messageId}`.
- Dispatch payload to `Agente Roteador`.

### 2. Conversational Qualification (`agent: Agente Roteador`)
- Analyze user intent (Inquiry, Quote Request, Billing Support, Escalation).
- Retrieve catalog items or customer history from local SQLite/Postgres.
- If intent is purchasing, transition state to `checkout_pending`.

### 3. Payment Generation (`tool: Gateway Cobrança` via MCP)
- Invoke Model Context Protocol (MCP) tool `gerar_pix_dinamico` (PT-BR) or `generate_dynamic_invoice` (EN-US).
- Generate real-time EMV QR Code (Pix) or dynamic checkout link with exact TTL (typically 15 minutes).
- Register transaction in local ledger with status `PENDING`.

### 4. Output & Webhook Settlement (`output: Confirmação Instantânea`)
- Return dynamic copy-paste payload and QR Code image buffer to WhatsApp.
- Receive instant bank webhook upon settlement.
- Notify user within <500ms of bank clearance, update internal CRM, and release product/license.

## Environment Variables
```env
WHATSAPP_INSTANCE_URL="http://localhost:8080"
WHATSAPP_API_KEY="env:WHATSAPP_API_KEY"
LLM_API_KEY="env:GEMINI_API_KEY"
BANK_WEBHOOK_SECRET="env:BANK_WEBHOOK_SECRET"
DATABASE_URL="file:./data/agent_sales.db"
```