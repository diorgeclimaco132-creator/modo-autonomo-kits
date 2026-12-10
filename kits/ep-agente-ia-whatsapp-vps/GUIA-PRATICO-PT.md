# Guia Prático: Agente Autônomo de Vendas e Cobrança no WhatsApp em VPS Barata (2026)

Neste guia, você vai montar uma infraestrutura completa para ter um vendedor autônomo respondendo no WhatsApp da sua empresa, gerando Pix dinâmico e confirmando o recebimento em segundos, rodando 24/7 em uma VPS de baixo custo.

---

## 1. Estimativa de Custos Mensais (Brasil - Real R$)

| Item | Provedor / Solução | Custo Médio Mensal |
| :--- | :--- | :--- |
| **VPS 2GB RAM / 1 vCPU** | Hetzner / Contabo / Hostinger | R$ 28,00 a R$ 35,00 |
| **WhatsApp Gateway** | [nightly-labs/openbot](https://github.com/nightly-labs/openbot) (Self-hosted) | R$ 0,00 (Open-Source) |
| **Banco de Dados & Cache** | SQLite + Redis local no Docker | R$ 0,00 |
| **Consumo de Tokens IA** | Modelos rápidos (Gemini 2.5 Flash / OpenCode) | R$ 0,02 a R$ 0,05 por venda |
| **Total Estimado** | Operação completa 24/7 | **Menos de R$ 35,00/mês** |

---

## 2. Pré-requisitos
- 1 Servidor VPS Ubuntu 24.04 LTS configurado com IP fixo.
- Número de WhatsApp secundário ou business pronto para pareamento via QR Code.
- Chave de API de LLM configurada no ambiente.
- Conta bancária PJ ou gateway (Mercado Pago, EFI ou Asaas) para emissão de Pix automático.

---

## 3. Passo a Passo de Instalação

### Passo 1: Preparar o Servidor e Docker
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose curl git
sudo systemctl enable --now docker
```

### Passo 2: Clonar os Repositórios de Suporte
Utilizamos referências consolidadas do ecossistema open-source:
- [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) para gestão do pipeline de leads.
- [openbot](https://github.com/nightly-labs/openbot) para a ponte com a engine do WhatsApp.
- [DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) para transcrição imediata de áudios enviados pelos clientes.

```bash
mkdir -p ~/agente-vendas && cd ~/agente-vendas
cat << 'EOF' > docker-compose.yml
services:
  whatsapp-engine:
    image: openbot/engine:latest
    restart: always
    ports:
      - "8080:8080"
    environment:
      - AUTH_SECRET=seu_token_secreto_aqui
    volumes:
      - ./whatsapp_sessions:/app/sessions

  sales-agent:
    image: python:3.12-slim
    working_dir: /app
    volumes:
      - ./:/app
    command: bash -c "pip install fastapi uvicorn httpx && python main.py"
    ports:
      - "3000:3000"
    restart: always
EOF
docker-compose up -d
```

### Passo 3: Fluxo da Cobrança com MCP
Quando o cliente diz: *"Quero fechar o plano de suporte por R$ 850,00"*:
1. O `Agente Roteador` detecta a intenção de compra.
2. Invoca o comando MCP interno `gerar_pix_dinamico`.
3. O terminal exibe em tempo real:
```text
$ agent-runtime trigger --lead=estudio-tech
[MCP] executando ferramenta: gerar_pix_dinamico
✓ Pedido criado: PED-8841 | Total: R$ 850,00
✓ QR Code Pix enviado no WhatsApp em 240ms
✓ Webhook bancário: status=PAGO em 42s
```

---

## 4. Boas Práticas e Segurança
- **Human-in-the-Loop (HITL):** Mantenha um gatilho de transbordo humano para transações de alto valor (ex: acima de R$ 1.500,00).
- **Isolamento de Secrets:** Nunca suba arquivos `.env` para repositórios públicos.
- **Controle de Spam:** Limite o agente a no máximo 1 mensagem a cada 2 segundos por contato para evitar bloqueios no WhatsApp.