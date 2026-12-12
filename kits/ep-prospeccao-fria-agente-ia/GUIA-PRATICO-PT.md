# Prospecção Fria Open Source: Adeus Mensalidade de R$ 500 em Ferramenta B2B

Em pleno dezembro de 2026, plataformas tradicionais de outreach B2B cobram mais de R$ 500/mês por usuário para rodar sequências genéricas com limites arbitrários de créditos. Com o agente **Sellbird**, você sobe seu próprio motor de enriquecimento e envio pagando apenas pelo consumo real de API e uma VPS básica.

---

## Tabela de Custos Reais (Base Brasil - 2026)

| Item | Custo Mensal (R$) | Observação |
| :--- | :--- | :--- |
| Servidor VPS Linux (2 vCPU / 4 GB RAM) | R$ 32,00 | Suficiente para orquestração e fila SQLite/Redis |
| Domínios Secundários (3x registros) | R$ 10,00 | Amortizado mensalmente para proteção do domínio principal |
| Google Workspace / Titan Mail (4 caixas) | R$ 48,00 | Para rotação segura de SMTP |
| Consumo de API LLM (Claude / Gemini) | R$ 18,50 | ~1.000 leads enriquecidos com scraping em tempo real |
| **Total Médio Mensal** | **R$ 108,50** | **Economia superior a R$ 390/mês comparado ao SaaS proprietário** |

---

## Passo a Passo de Implantação

### 1. Clonar o Agente e Preparar o Ambiente
```bash
git clone https://github.com/sellbird/agent
cd agent
```

### 2. Configurar Chaves de Acesso
Crie o arquivo `.env` com suas credenciais seguras:
```bash
cp .env.example .env
export ANTHROPIC_API_KEY="YOUR_REDACTED_SECRET_PLACEHOLDER"
```

### 3. Subir os Serviços
Inicie a fila de processamento, o crawler de sites e o pool de rotação SMTP:
```bash
docker compose up -d --build
```

Confirme a inicialização no log:
```text
✓ Worker inicializado na porta 8080
✓ Rotação SMTP ativa (4 caixas postais)
✓ Fila de prospecção pronta para disparo
```

### 4. Carregar Base de Leads
Insira sua planilha `leads.csv` no diretório `data/queue/` com as colunas: `nome`, `empresa`, `site`, `email`.
O agente acionará a varredura automática, consolidará o resumo executivo e deixará os rascunhos na aba de aprovação humana antes de qualquer disparo real.

---

## Repositórios de Referência Úteis
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): Referência de pipeline e modelos de CRM.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip): Framework para encadeamento e orquestração de prompts B2B.
- [n8n-io/nod](https://github.com/n8n-io/nod): Conexão direta com webhooks de entrada e CRM legado.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot): Exemplo de orquestrador modular para agentes autônomos.