---
name: whatsapp-sales-agent-vps
description: Autonomous WhatsApp sales worker deployed on self-hosted VPS using Evolution API, PostgreSQL pgvector, audio transcription, stock lookup, and PIX/Stripe checkout generation.
---

# WhatsApp AI Sales Agent (Self-Hosted VPS)

This skill deploys and operates a production-grade 24/7 WhatsApp AI sales agent running entirely on an inexpensive self-hosted VPS. It eliminates predatory monthly SaaS fees by combining open-source infrastructure (Evolution API + PostgreSQL/pgvector) with frontier LLM function calling.

## Reference Architecture & Repositories

Study and integrate patterns from these core repositories:
- `melgarafael/DeskcommCRM`: https://github.com/melgarafael/DeskcommCRM (Lead pipelines & CRM sync)
- `melgarafael/youtube-growth`: https://github.com/melgarafael/youtube-growth (Automation blueprints)
- `paperclipai/paperclip`: https://github.com/paperclipai/paperclip (Agent orchestration)
- `DeskLabs-OpenSource/DeskVoice`: https://github.com/DeskLabs-OpenSource/DeskVoice (Audio ingestion & real-time voice handling)
- `n8n-io/nod`: https://github.com/n8n-io/nod (Workflow scaffolding & node bridges)
- `nightly-labs/openbot`: https://github.com/nightly-labs/openbot (Multi-tenant bot connectors)

## Pipeline Workflow

```mermaid
graph LR
    A[Trigger: Mensagem Lead] --> B[Agent: Transcreve Audio / Parse Text]
    B --> C[Tool: Consulta Estoque & Catalogo]
    C --> D[Output: Proposta & Cobranca PIX / Checkout]
```

1. **Trigger (`Mensagem Lead`)**: Incoming WhatsApp webhook via Evolution API (text or voice memo).
2. **Agent (`Transcreve Audio`)**: If voice, transcribes via local Whisper or lightweight Gemini 2.5 Flash Audio endpoint. Normalizes user intent.
3. **Tool (`Consulta Estoque`)**: Queries vector database (`pgvector`) and relational inventory table for pricing, variants, and availability.
4. **Output (`Cobranca PIX`)**: Issues dynamic payment QR code/copy-paste payload, reserves inventory for 15 minutes, and triggers human-handoff if requested.

## CLI Execution Commands

To bootstrap the entire stack via agent CLI:

```bash
claude code 'subir agente de vendas whatsapp com evolution-api'
```

Or in English environments:

```bash
claude code 'deploy whatsapp sales worker with evolution-api'
```

## Step-by-Step Implementation Instructions

### Step 1: Environment & Secrets Setup
Ensure `.env` contains placeholders without exposing secrets:
```bash
PORT=3000
DATABASE_URL=postgresql://postgres:YOUR_POSTGRES_PASSWORD@postgres:5432/sales_db
EVOLUTION_API_ENDPOINT=http://evolution:8080
EVOLUTION_API_KEY=YOUR_EVOLUTION_API_KEY
LLM_API_KEY=env:GEMINI_API_KEY
PIX_PROVIDER_KEY=YOUR_PIX_API_TOKEN
WEBHOOK_PUBLIC_URL=https://vps.yourdomain.com/api/v1/webhook
```

### Step 2: Docker Compose Orchestration
Provision Docker stack containing Evolution API v2, Postgres with pgvector, and the Node.js/TypeScript sales daemon.
```yaml
version: '3.8'
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: sales_db
      POSTGRES_PASSWORD: ${DATABASE_URL}
    volumes:
      - pgdata:/var/lib/postgresql/data
  evolution:
    image: atendai/evolution-api:v2.1.0
    ports:
      - "8080:8080"
    environment:
      - AUTHENTICATION_API_KEY=${EVOLUTION_API_KEY}
  sales-worker:
    build: .
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - WEBHOOK_PUBLIC_URL=${WEBHOOK_PUBLIC_URL}
volumes:
  pgdata:
```

### Step 3: Webhook Verification & Health Check
Verify endpoint answers `200 OK` on `POST /api/v1/webhook` and routes incoming events without dropping connection sockets.