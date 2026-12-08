# Agente Comercial Autônomo no WhatsApp na Sua Própria VPS (Sem Mensalidade)

Em pleno 2026, você não precisa pagar mensalidades de R$ 350 a R$ 800 por plataformas fechadas de automação de WhatsApp. Neste guia prático, você subirá uma infraestrutura própria em uma VPS básica de R$ 28 por mês, capaz de atender clientes, responder dúvidas de catálogo, checar estoque e gerar Pix para pagamento instantâneo.

## Estimativa de Custos (Dezembro de 2026)
- **VPS 2 vCPU / 4 GB RAM**: ~R$ 28,00 a R$ 35,00/mês (Hetzner, Contabo ou Linode nacional).
- **Banco Postgres + Baileys Core**: R$ 0,00 (Open Source sob licença permissiva).
- **API do Modelo Cognitivo (LLM)**: ~R$ 0,0008 por mensagem atendida (~R$ 4,50/mês para 5.000 mensagens).
- **Custo Total Médio**: ~R$ 32,50 a R$ 39,50/mês (Economia superior a 90% frente aos SaaS tradicionais).

---

## Passo 1: Preparar a VPS Linux (Ubuntu 24.04/26.04 LTS)

Acesse o terminal do seu servidor via SSH e garanta o ambiente Docker configurado:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y docker.io docker-compose-v2 curl git
sudo usermod -aG docker $USER
newgrp docker
```

## Passo 2: Clonar e Estruturar o Projeto

Crie o diretório de trabalho do vendedor autônomo:

```bash
mkdir -p ~/vendedor-zap && cd ~/vendedor-zap
```

Crie o arquivo `agente-zap.yml`:

```yaml
version: '3.8'
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: zap_admin
      POSTGRES_PASSWORD: sua_senha_segura_aqui
      POSTGRES_DB: zap_vendas
    volumes:
      - pgdata:/var/lib/postgresql/data
    restart: unless-stopped

  baileys-core:
    image: nightlylabs/openbot-baileys:latest
    environment:
      DATABASE_URL: postgres://zap_admin:sua_senha_segura_aqui@postgres-db:5432/zap_vendas
      PORT: 8080
    depends_on:
      - postgres-db
    ports:
      - "8080:8080"
    restart: unless-stopped

  mcp-agente:
    image: nightlylabs/openbot-brain:latest
    environment:
      LLM_API_KEY: env:GEMINI_API_KEY
      PIX_KEY: "suachavepix@dominio.com.br"
      STOCK_DB_URL: postgres://zap_admin:sua_senha_segura_aqui@postgres-db:5432/zap_vendas
    depends_on:
      - baileys-core
    restart: unless-stopped

volumes:
  pgdata:
```

## Passo 3: Inicialização e Leitura do QR Code

Execute o deploy dos serviços:

```bash
docker compose -f agente-zap.yml up -d
```

Saída esperada no terminal:
```text
✓ [baileys-core] Conexão WhatsApp autenticada com sucesso
✓ [postgres-db] Banco de dados e sessões sincronizados
✓ [mcp-agente] Persona comercial carregada (catalogo_2026.json)
✓ [health-check] Vendedor ouvindo na porta 8080 (0% CPU)
```

Para parear o número da sua loja:
```bash
docker compose -f agente-zap.yml logs -f baileys-core
```
Aponte a câmera do WhatsApp (Aparelhos Conectados) para o QR Code renderizado no console.

---

## Repositórios Oficiais Estudados
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) — Arquitetura de CRM e mensagens.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) — Runtime de orquestração de bots.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) — Resolução de voz e áudio no WhatsApp.
- [n8n-io/nod](https://github.com/n8n-io/nod) — Integração e conectores de nós.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Engine de agentes e ferramentas.
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth) — Rastreamento de métricas e conversão.