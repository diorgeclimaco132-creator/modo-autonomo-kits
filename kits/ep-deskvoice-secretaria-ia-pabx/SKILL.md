---
name: deskvoice-pabx-voice-agent
description: Production-ready setup for an Asterisk PABX telephone server integrated with a Realtime Voice AI agent via AudioSocket/WebSockets that triages incoming phone calls and hands off qualified leads directly to WhatsApp via webhooks.
version: 2.1.0
author: DeskLabs AI Team
last_updated: 2026-12-08
---

# DeskVoice PABX Voice AI Agent (Asterisk + Realtime AudioSocket)

This skill configures, deploys, and verifies an ultra-low-latency telephony stack connecting incoming SIP phone trunks to real-time conversational voice models (Gemini 2.5 Flash Native Voice / Multimodal Live API or local speech workers), handling real-time interruption (barge-in), intent extraction, and WhatsApp webhook handoff.

## System Architecture

```
[Telephony Carrier (SIP DID)] 
          │
          ▼ (UDP 5060 / RTP 10000-20000)
[Asterisk 21 LTS (PABX Docker)]
          │
          ▼ (AudioSocket bidirectional raw PCM stream 8kHz/16kHz)
[DeskVoice Speech Worker (Node.js / Python FastStream)]
          │
          ▼ (Secure WSS bidirectional audio + tools)
[LLM Realtime Voice API / Local STT-LLM-TTS Pipeline]
          │
          ▼ (HTTP POST JSON payload)
[WhatsApp Dispatcher Webhook / Deskcomm CRM / n8n]
```

## Prerequisites & Environment

- Docker & Docker Compose v2.28+
- Public IP or VPS with ports open: `5060/udp` (SIP), `10000-10100/udp` (RTP audio), `8088/tcp` (WebSocket)
- Active SIP Trunk credentials (DID number, SIP server, username, password)
- Realtime Model API Key (`GEMINI_API_KEY` or equivalent)
- WhatsApp Cloud API or CRM webhook endpoint

## Referenced Open-Source Repositories

- **DeskLabs-OpenSource/DeskVoice**: https://github.com/DeskLabs-OpenSource/DeskVoice
- **melgarafael/DeskcommCRM**: https://github.com/melgarafael/DeskcommCRM
- **melgarafael/youtube-growth**: https://github.com/melgarafael/youtube-growth
- **paperclipai/paperclip**: https://github.com/paperclipai/paperclip
- **n8n-io/nod**: https://github.com/n8n-io/nod
- **nightly-labs/openbot**: https://github.com/nightly-labs/openbot

## Step-by-Step Execution Protocol

### Step 1: Clone Repository & Setup Environment
```bash
git clone https://github.com/DeskLabs-OpenSource/DeskVoice.git
cd DeskVoice
cp .env.example .env
```

Ensure `.env` contains:
```ini
SIP_TRUNK_HOST=sip.carrier.com
SIP_TRUNK_USER=trunk_user_placeholder
SIP_TRUNK_PASS=trunk_pass_placeholder
SIP_DID_NUMBER=551140040000
GEMINI_API_KEY=env:GEMINI_API_KEY
WHATSAPP_WEBHOOK_URL=https://api.deskcomm.com.br/v1/webhook/voice-lead
AUDIOSOCKET_PORT=8088
```

### Step 2: Configure Asterisk Dialplan (extensions.conf)
Configure `/etc/asterisk/extensions.conf` to direct incoming calls to AudioSocket:
```ini
[from-trunk]
exten => _X.,1,NoOp(Incoming call from ${CALLERID(num)})
 same => n,Answer()
 same => n,AudioSocket(8088,http://speech-worker:8088/voice)
 same => n,Hangup()
```

### Step 3: Start Telephony Stack
```bash
docker compose up -d asterisk-sip speech-worker
```

### Step 4: Verification & Smoke Test
Check container logs for healthy registration:
```bash
docker compose logs -f asterisk-sip speech-worker
```

Expected console output:
- `✓ SIP Trunk registered: BR-DID-0800 (Latency: 18ms)`
- `✓ AudioSocket bridge listening on ws://localhost:8088/voice`
- `✓ Realtime voice engine warm: ready to pick up`

### Step 5: Test Call & Function Call Handoff
Place a call to your DID. When conversation completes qualification, verify that the voice agent invokes the tool `notify_whatsapp(phone, summary, priority)` which fires a JSON POST payload to your WhatsApp webhook.
