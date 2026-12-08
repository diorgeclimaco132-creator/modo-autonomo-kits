# Radar de Concorrência Autônomo por R$ 25/mês (R$ 29 VPS)

Monitore páginas de preços e lançamentos dos seus concorrentes sem pagar assinaturas corporativas de R$ 2.000/mês. Este guia ensina como rodar uma stack moderna com **Firecrawl self-hosted**, detecção estruturada de diffs e sintetização com Gemini no Telegram.

---

## 1. Estimativa Real de Custos

| Recurso | Serviço Recomendado | Custo Mensal |
| :--- | :--- | :--- |
| **VPS (2 vCPU, 4GB RAM)** | Hetzner Cloud (CX22) ou DigitalOcean Basic | ~R$ 26 a R$ 29 (~R$ 25,00) |
| **Scraper Engine** | Firecrawl Open Source (Docker) | R$ 0,00 (Self-hosted) |
| **Modelo de Síntese** | Google Gemini 1.5 Flash | Grátis (Tier gratuito: 15 RPM) |
| **Mensageria** | Telegram Bot API | R$ 0,00 Gratuito |
| **Total** | | **~R$ 25,00/mês** |

---

## 2. Preparação do Servidor (VPS Ubuntu 22.04 LTS)

Conecte na sua máquina e instale o Docker + Docker Compose:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl git python3-pip

# Instalação oficial do Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
newgrp docker
```

---

## 3. Subindo o Firecrawl Self-Hosted

O Firecrawl elimina dores de cabeça com headless browsers, contornando bloqueios e entregando Markdown puro.

```bash
git clone https://github.com/mendableai/firecrawl.git
cd firecrawl

# Inicia os contêineres: API worker, Playwright headless pool e Redis
docker compose up -d
```

Valide se a API local está respondendo na porta `3002`:

```bash
curl -X POST http://localhost:3002/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{"url":"https://example.com"}'
```

---

## 4. Configurando o Script do Radar e Automação

Crie um diretório de trabalho no seu servidor:

```bash
mkdir -p ~/radar/{data,logs}
cd ~/radar
pip3 install requests google-generativeai
```

Crie o arquivo `.env` com suas credenciais:

```bash
cat << 'EOF' > .env
FIRECRAWL_API_URL="http://localhost:3002"
GEMINI_API_KEY="SUA_CHAVE_GEMINI_AQUI"
TELEGRAM_BOT_TOKEN="SEU_BOT_TOKEN_AQUI"
TELEGRAM_CHAT_ID="SEU_CHAT_ID_AQUI"
TARGET_URL="https://competitor.io/pricing"
EOF
```

Crie o orquestrador `run_radar.py`:

```python
import os, json, difflib, requests
import google.generativeai as genai

TARGET_URL = os.getenv("TARGET_URL", "https://competitor.io/pricing")
FIRECRAWL_URL = os.getenv("FIRECRAWL_API_URL", "http://localhost:3002")
SNAPSHOT_PATH = "data/latest_snapshot.md"

# 1. Scrape
res = requests.post(f"{FIRECRAWL_URL}/v1/scrape", json={
    "url": TARGET_URL,
    "pageOptions": {"onlyMainContent": True}
})
current_md = res.json().get("data", {}).get("markdown", "")

if not current_md:
    print("Falha no scrape ou conteúdo vazio.")
    exit(1)

# 2. Diff
previous_md = open(SNAPSHOT_PATH).read() if os.path.exists(SNAPSHOT_PATH) else ""
if current_md == previous_md:
    print("Nenhuma alteração detectada.")
    exit(0)

diff = "\n".join(difflib.unified_diff(previous_md.splitlines(), current_md.splitlines()))
with open(SNAPSHOT_PATH, "w") as f:
    f.write(current_md)

# 3. LLM Analysis
genai.configure(api_key=os.environ["GEMINI_API_KEY"])
model = genai.GenerativeModel("gemini-1.5-flash")

prompt = f"""
Analise o diff abaixo de uma página de preços de concorrente:
{diff}

Responda APENAS em JSON no formato:
{{
  "relevante": true,
  "impacto": 8,
  "titulo": "Mudança no plano Pro",
  "detalhes": ["Preço subiu de R$ 168 para R$ 226", "Limite de requisições reduzido"],
  "acao": "Avaliar campanha destacando nosso valor mais acessível."
}}
"""

llm_resp = model.generate_content(prompt)
clean_json = llm_resp.text.strip().removeprefix("```json").removesuffix("```")
analysis = json.loads(clean_json)

# 4. Telegram Notification
if analysis.get("relevante") and analysis.get("impacto", 0) >= 5:
    detalhes_str = "\n".join([f"• {d}" for d in analysis['detalhes']])
    card = (
        f"🚨 *RADAR ATIVADO: {analysis['titulo']}*\n\n"
        f"*Impacto:* {analysis['impacto']}/10\n\n"
        f"*Alterações:*\n{detalhes_str}\n\n"
        f"🎯 *Sugestão de Contra-Ataque:*\n_{analysis['acao']}_"
    )
    requests.post(
        f"https://api.telegram.org/bot{os.environ['TELEGRAM_BOT_TOKEN']}/sendMessage",
        json={"chat_id": os.environ["TELEGRAM_CHAT_ID"], "text": card, "parse_mode": "Markdown"}
    )
    print("Alerta enviado com sucesso!")
```

---

## 5. Agendando a Execução Diária via Cron

Execute o radar todo dia às 03:00 da manhã (horário com menor tráfego e taxa de bloqueio):

```bash
crontab -e
```

Adicione a seguinte linha:

```cron
0 3 * * * cd /home/ubuntu/radar && /usr/bin/python3 run_radar.py >> logs/radar.log 2>&1
```

---

## 6. Boas Práticas de Produção
- **Prevenção de Falsos Positivos**: Firecrawl `onlyMainContent: true` isola timestamps de rodapés e cookies dinâmicos.
- **Rate Limiting e Respeito aos Servidores**: Agende no mínimo 24h entre cada varredura por domínio para evitar flags em WAFs.
- **Segurança**: Nunca exponha a porta `3002` do Firecrawl publicamente no Firewall (`ufw deny 3002`).