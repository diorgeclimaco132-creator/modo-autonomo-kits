# Build a 24/7 Autonomous WhatsApp Sales Agent on Your Own VPS (Zero SaaS Fees)

Stop paying $70 to $150 every month for proprietary WhatsApp CRM tools. In this 2026 step-by-step tutorial, you will launch a self-hosted autonomous sales representative on a lightweight $5/month cloud VPS using Docker, the Baileys protocol engine, PostgreSQL session management, and local MCP tool-calling.

## Cost Breakdown (December 2026)
- **Standard Cloud VPS (2 vCPU / 4 GB RAM)**: ~$5.00/mo (Hetzner Cloud or DigitalOcean droplet).
- **Baileys Engine & Postgres DB**: $0.00 (Open-source).
- **LLM Token API Usage**: ~$0.00015 per handled buyer chat (approx. $0.90/mo for 6,000 interactions).
- **Total Operating Cost**: Under $6.00/mo.

---

## Step 1: Provision your Linux Host

Connect to your VPS instance via SSH and install Docker Compose:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2 git
sudo usermod -aG docker $USER
newgrp docker
```

## Step 2: Configure the Stack

Create a dedicated folder and build your orchestration file:

```bash
mkdir -p ~/whatsapp-agent && cd ~/whatsapp-agent
```

Write `whatsapp-agent.yml`:

```yaml
version: '3.8'
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: bot_admin
      POSTGRES_PASSWORD: replace_with_secure_pw
      POSTGRES_DB: bot_sales
    volumes:
      - db_data:/var/lib/postgresql/data
    restart: unless-stopped

  baileys-core:
    image: nightlylabs/openbot-baileys:latest
    environment:
      DATABASE_URL: postgres://bot_admin:replace_with_secure_pw@postgres-db:5432/bot_sales
      PORT: 8080
    ports:
      - "8080:8080"
    depends_on:
      - postgres-db
    restart: unless-stopped

  mcp-agente:
    image: nightlylabs/openbot-brain:latest
    environment:
      LLM_API_KEY: env:GEMINI_API_KEY
      STRIPE_OR_PIX_ID: "account_business_ref"
    depends_on:
      - baileys-core
    restart: unless-stopped

volumes:
  db_data:
```

## Step 3: Deployment and QR Handshake

Run the container stack:

```bash
docker compose -f whatsapp-agent.yml up -d
```

Expected console feedback:
```text
✓ [baileys-core] QR Auth Handshake established
✓ [postgres-db] Memory tables migrated in 140ms
✓ [mcp-agente] Persona comercial carregada (catalogo_2026.json)
✓ [health-check] Vendedor ouvindo na porta 8080 (0% CPU)
```

Pair your number by viewing the terminal QR code:
```bash
docker compose -f whatsapp-agent.yml logs -f baileys-core
```
Scan it from WhatsApp settings (Linked Devices).

---

## Verified Open Source References
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot)
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)