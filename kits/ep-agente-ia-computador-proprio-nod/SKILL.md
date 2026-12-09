---
name: ep-agente-ia-computador-proprio-nod
description: Functional agent workflow companion kit for "Autonomous AI Agent in Isolated Sandbox Downloads Invoices for $0.04".
---

# Autonomous AI Agent in Isolated Sandbox Downloads Invoices for $0.04

## Objective
Run the deterministic multi-agent workflow demonstrated in **ep-agente-ia-computador-proprio-nod**.

## Agent Roles
1. `trigger: Gatilho Cron`
2. `tool: Sobe VM Isolada`
3. `agent: Agente no Browser`
4. `output: Entrega Segura no S3`

## Execution Rules
1. Never store raw API keys or credentials inside prompts or client files.
2. Validate structured JSON outputs against strict schemas before running side effects.
3. Require explicit human approval before external publishing or destructive actions.

## Example Steps
```bash
$ nod runner --sandbox financeiro-isolado
✓ Subindo micro-VM descartável (210ms)
✓ Abrindo chromium via ponte MCP
✓ Extrato lido com sucesso: 47 lançamentos
✓ Notas fiscais salvas: 12 PDFs -> s3://cofre-2026
✓ Destruindo máquina virtual com segurança
$ nod runner --sandbox isolated-finance
✓ Provisioning firecracker micro-VM (210ms)
```

## Reference Repositories
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [n8n-io/nod](https://github.com/n8n-io/nod)
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot)
