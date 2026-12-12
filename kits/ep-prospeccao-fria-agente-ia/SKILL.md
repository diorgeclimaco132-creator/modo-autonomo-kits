---
name: sellbird-cold-outreach-agent
description: Autonomous B2B cold email outreach agent with live website scraping, LLM context synthesis, and self-hosted SMTP rotation. Built for 2026 self-hosted stacks to eliminate expensive monthly SaaS subscriptions.
---

# Sellbird Cold Outreach Agent

Run high-conversion, highly personalized B2B cold outreach campaigns using local or self-hosted infrastructure with direct API access. Avoid costly monthly SaaS platforms by owning your data pipeline, website enrichment scraper, and outbound SMTP rotation.

## Reference Repositories
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) - CRM data models and pipeline management.
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth) - Content & audience outreach automation patterns.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip) - Document orchestration and prompt pipeline.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) - Real-time agent integration and webhook callbacks.
- [n8n-io/nod](https://github.com/n8n-io/nod) - Node workflow orchestration and webhook execution.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) - Multi-tenant autonomous bot architectures.

## System Architecture & Flow
1. **Trigger (`Lista de Leads`)**: Ingests CSV or Postgres queue containing company name, decision-maker contact, target domain, and baseline value proposition.
2. **Tool (`Varredura do Site`)**: Headless browser or HTTP parser crawls target home page, about page, and press releases to capture core products, mission statements, and tech stack signals.
3. **Agent (`Síntese de Contexto IA`)**: Contextual LLM extracts company pain points, compares them to your solution, and identifies precise angles for outreach.
4. **Output (`Rascunho Sob Medida`)**: Generates tailored email drafts routed to a human approval inbox or directly dispatches through rotating SMTP mailboxes.

## Quick Start

```bash
# 1. Clone repository
git clone https://github.com/sellbird/agent
cd agent

# 2. Configure environment variables
cp .env.example .env
# Export your preferred LLM token
export ANTHROPIC_API_KEY="YOUR_REDACTED_SECRET_PLACEHOLDER"

# 3. Launch self-hosted orchestrator with Docker Compose
docker compose up -d --build
```

Expected boot output:
```text
✓ Worker inicializado na porta 8080
✓ Rotação SMTP ativa (4 caixas postais)
✓ Fila de prospecção pronta para disparo
✓ Worker initialized on port 8080
✓ SMTP rotation engine active (4 mailboxes)
```

## Required Environment Variables
- `ANTHROPIC_API_KEY`: API key for model synthesis.
- `SMTP_ROTATION_CONFIG`: JSON list of SMTP servers, credentials, and daily limits.
- `HEADLESS_SCRAPER_CONCURRENCY`: Default `3`.
- `HUMAN_APPROVAL_MODE`: Default `true` (enforces manual queue check before delivery).

## Safety and Deliverability
- Do not exceed 35 emails per mailbox per day.
- Maintain warm-up protocols across all 4 configured SMTP endpoints.
- Human review is strongly recommended before firing automated bulk campaigns.