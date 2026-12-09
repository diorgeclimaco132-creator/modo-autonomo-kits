# Self-Hosted WhatsApp AI Sales Agent on a Cheap VPS (2026 Production Guide)

Stop paying $99/mo to $250/mo to closed proprietary SaaS platforms that charge per conversation and lock down your customer data. This step-by-step tutorial guides you through deploying a production-ready, autonomous WhatsApp sales engineer on a $5/month VPS using **Evolution API**, **PostgreSQL with pgvector**, and smart LLM function calling.

---

## 1. 2026 Realistic Cost Breakdown

| Component | Tech / Provider | Monthly Cost ($) |
|---|---|---|
| Virtual Private Server (2 vCPU / 4 GB) | Hetzner / Hostinger / DigitalOcean | $5.00 - $7.00/mo |
| WhatsApp Gateway | Evolution API (v2 Open Source) | $0.00 (Self-hosted) |
| Vector + Relational DB | PostgreSQL + pgvector (Docker) | $0.00 (Local instance) |
| Audio Transcription & Reasoning | Gemini 2.5 Flash / Groq Whisper API | ~$0.005 per closed sale |
| **Total Estimated Run Rate** | **Complete Self-Owned Stack** | **~$6.50 / month** |

---

## 2. Prerequisites

- Fresh Linux VPS running Ubuntu 24.04 LTS.
- Custom domain with an `A` record pointing to your server public IP (`vps.yourdomain.com`).
- Docker & Docker Compose v2 installed.
- LLM API key (`env:GEMINI_API_KEY`).
- A dedicated WhatsApp phone line.

---

## 3. Essential Reference Projects

Review architectural best practices across these repositories before deployment:
- [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- [youtube-growth](https://github.com/melgarafael/youtube-growth)
- [paperclip](https://github.com/paperclipai/paperclip)
- [DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [nod](https://github.com/n8n-io/nod)
- [openbot](https://github.com/nightly-labs/openbot)

---

## 4. Deployment Instructions

### Step 1: Connect to VPS and Prepare Directory
```bash
ssh root@YOUR_VPS_IP
mkdir -p ~/whatsapp-sales-worker && cd ~/whatsapp-sales-worker
```

### Step 2: Deploy with CLI Agent
Run your automated developer agent directly:
```bash
claude code 'deploy whatsapp sales worker with evolution-api'
```
The terminal sequence handles:
- Cloning the core worker engine.
- Bootstrapping PostgreSQL with vector embeddings for your product catalog.
- Launching Evolution API and mapping the secure webhook.
- Printing the pairing QR Code right in your CLI.

### Step 3: Link Device
Scan the terminal QR code using **WhatsApp** > **Linked Devices** > **Link a Device**.
Expected log: `✓ Agent Status: ACTIVE AND LISTENING 24/7`.

### Step 4: Validate Voice & Checkout Capabilities
Send a sample voice note asking about inventory. Observe the logs:
1. Transcribing audio via embedded pipeline.
2. Executing `check_inventory_tool` against pgvector.
3. Responding with real-time stock and dynamic checkout payment links.