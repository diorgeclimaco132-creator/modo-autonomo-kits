---
name: whatsapp-vendedor-vps
description: Implantar um agente de vendas 24/7 no WhatsApp em VPS própria usando Baileys, MCP e Postgres sem mensalidades SaaS.
---

# WhatsApp Autonomous Sales Agent (Self-Hosted 2026)

Este skill permite que agentes CLI (Gemini CLI, Claude Code, OpenCode) provisionem e monitorem uma infraestrutura autônoma de atendimento e vendas integrada ao WhatsApp via Docker Compose.

## Arquitetura de Componentes
1. **Trigger**: Webhook Baileys Node.js (sessão persistente no Postgres).
2. **Agent Gateway**: Orquestrador MCP (`mcp-agente`) consumindo catálogos e regras de negócio locais.
3. **Tools**: Consulta Estoque em tempo real (`postgres-db`) e Gerador de Cobrança Pix Copia-e-Cola.
4. **Fallback Humano**: Encaminhamento para atendente caso a confiança de resposta seja inferior a 80%.

## Repositórios de Referência
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot)
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)

## Passos de Execução Automatizada

```bash
# 1. Clonar template do agente
git clone https://github.com/nightly-labs/openbot.git vendedor-zap
cd vendedor-zap

# 2. Configurar variáveis de ambiente
cp .env.example .env
# Preencher POSTGRES_PASSWORD, GEMINI_API_KEY e PIX_KEY

# 3. Subir stack com saúde garantida
docker compose -f agente-zap.yml up -d

# 4. Monitorar handshake do Baileys e escanear QR Code no terminal
docker compose -f agente-zap.yml logs -f baileys-core
```

## Regras de Execução Segura
- Bloquear envio de mensagens promocionais em massa (cold outreach) para prevenir banimento do chip.
- Limitar a geração de transações Pix com verificação de estoque prévia no PostgreSQL.
- Sempre registrar o `remoteJid` e histórico de interações no schema de memória.