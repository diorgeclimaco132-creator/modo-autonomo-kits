# Production Guide: Self-Hosted Asterisk PABX Voice AI Agent

Deploy an autonomous voice AI receptionist for your business phone lines using Asterisk 21 LTS and real-time audio streaming. It answers inbound calls, converses naturally with sub-500ms latency, handles live barge-in, qualifies inbound leads, and triggers WhatsApp/CRM notifications for approximately **$0.015 per minute**.

---

## 1. Cost Breakdown (December 2026 Rates)

| Component | Monthly / Unit Cost | Notes |
| :--- | :--- | :--- |
| **Cloud VPS (4 vCPU, 8GB RAM)** | $8.00 to $12.00/mo | Low-latency instance close to SIP provider |
| **Inbound SIP DID Number** | $2.50 to $5.00/mo | Unlimited inbound SIP trunking |
| **Realtime Voice API Usage** | ~$0.015/minute | Native audio bidirectional streaming tokens |
| **WhatsApp Notification Webhook** | $0.00 | Direct API webhook to Deskcomm CRM or n8n |
| **Typical 2-Minute Call Total** | **~$0.03** | Versus $1.20+ for traditional call center agents |

---

## 2. Core Architecture & Reference Repositories

Leverage these production open-source tools:
- **DeskVoice Engine**: [https://github.com/DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- **Deskcomm CRM**: [https://github.com/melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- **YouTube Growth**: [https://github.com/melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
- **Paperclip Framework**: [https://github.com/paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- **n8n NOD CLI**: [https://github.com/n8n-io/nod](https://github.com/n8n-io/nod)
- **Nightly Labs OpenBot**: [https://github.com/nightly-labs/openbot](https://github.com/nightly-labs/openbot)

---

## 3. Quickstart Deployment

### Step 1: Clone and Configure Environment
```bash
git clone https://github.com/DeskLabs-OpenSource/DeskVoice.git
cd DeskVoice
cp .env.example .env
```

Configure your `.env` parameters:
```ini
SIP_TRUNK_HOST=sip.telnyx.com
SIP_TRUNK_USER=your_sip_username
SIP_TRUNK_PASS=your_sip_password
SIP_DID_NUMBER=18005550199

AI_ENGINE=gemini-multimodal-live
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
VOICE_NAME=Puck
WHATSAPP_WEBHOOK=https://crm.yourdomain.com/api/v1/voice-leads
```

### Step 2: Spin Up the Stack
```bash
docker compose up -d asterisk-sip speech-worker
```

Review the initialization health output:
```text
✓ SIP Trunk registered: BR-DID-0800 (Latency: 18ms)
✓ AudioSocket bridge listening on ws://localhost:8088/voice
✓ Realtime voice engine warm: ready to pick up
```

---

## 4. How AudioSocket Defeats Speech Lag

Traditional speech pipelines chain three round trips: Speech-to-Text (STT) -> LLM Completion -> Text-to-Speech (TTS), causing 2 to 4 seconds of dead silence. 

By leveraging **Asterisk AudioSocket**:
1. Incoming raw PCM audio frames (16-bit 8kHz/16kHz) are continuously pushed over a local WebSocket.
2. The Speech Worker feeds the audio directly into native multimodal audio APIs.
3. Turn-taking and barge-in are handled within Asterisk; when the caller speaks, Asterisk drops buffered audio instantaneously, delivering true human-like conversation pacing.

---

## 5. Security & Best Practices

1. **Lock Down SIP Port 5060**: Restrict UDP traffic on port 5060 solely to your carrier's IP subnets.
2. **RTP Port Range**: Ensure UDP range `10000-10100` is forwarded to prevent one-way audio.
3. **Rate Limiting**: Enforce maximum concurrent channels to prevent accidental wallet burn.
4. **Structured Handoff**: Format output customer records with caller ID, validated name, intent category, and summarized bullet points.
