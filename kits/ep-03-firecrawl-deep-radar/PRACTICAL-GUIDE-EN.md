# Autonomous Competitor Intelligence Radar for $5/Month

Build a continuous competitor monitoring system using self-hosted **Firecrawl**, git-like markdown diff computation, and structured strategic extraction via Gemini 1.5 Flash dispatched directly to Telegram.

---

## 1. Budget Breakdown

- **VPS Host**: 2 vCPUs, 4GB RAM ($4 to $5/month on Hetzner or DigitalOcean droplet).
- **Scraping Engine**: Firecrawl Open Source (Self-Hosted on Docker) – $0.00.
- **LLM Extraction**: Google Gemini 1.5 Flash (Free Tier: up to 15 RPM) – $0.00.
- **Notifications**: Telegram Bot API – $0.00.
- **Estimated Running Cost**: **~$5.00/month**.

---

## 2. Server Provisioning & Firecrawl Setup

SSH into your cloud server (Ubuntu 22.04 LTS recommended):

```bash
sudo apt update && sudo apt install -y curl git python3-pip
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docker

# Clone & start Firecrawl container stack
git clone https://github.com/mendableai/firecrawl.git
cd firecrawl
docker compose up -d
```

Verify containers are running:

```bash
docker ps
# Ensure redis, playwright-pool, and api-worker are healthy
```

Test scraping locally:

```bash
curl -X POST http://localhost:3002/v1/scrape \
  -H "Content-Type: application/json" \
  -d '{"url":"https://news.ycombinator.com"}'
```

---

## 3. Automation Setup

Install dependencies on your host machine:

```bash
mkdir -p ~/radar/data
cd ~/radar
pip3 install requests google-generativeai python-dotenv
```

Create your configuration file `~/radar/.env`:

```bash
FIRECRAWL_API_URL="http://localhost:3002"
GEMINI_API_KEY="env:GEMINI_API_KEY"
TELEGRAM_BOT_TOKEN="env:TELEGRAM_BOT_TOKEN"
TELEGRAM_CHAT_ID="env:TELEGRAM_CHAT_ID"
COMPETITOR_URL="https://rival.com/pricing"
```

Implement the pipeline runner `engine.py`:

```python
import os, json, difflib, requests
import google.generativeai as genai

URL = os.environ["COMPETITOR_URL"]
FIRECRAWL = os.environ.get("FIRECRAWL_API_URL", "http://localhost:3002")
STORAGE_FILE = "data/pricing_snapshot.md"

# 1. Scrape to Markdown
res = requests.post(f"{FIRECRAWL}/v1/scrape", json={
    "url": URL,
    "pageOptions": {"onlyMainContent": True, "waitFor": 2500}
})
new_content = res.json().get("data", {}).get("markdown", "")

if not new_content:
    print("Error: Scrape output was empty.")
    exit(1)

old_content = open(STORAGE_FILE).read() if os.path.exists(STORAGE_FILE) else ""

if new_content == old_content:
    print("No DOM/Markdown changes detected.")
    exit(0)

# 2. Diffing
diff = "\n".join(difflib.unified_diff(old_content.splitlines(), new_content.splitlines()))
with open(STORAGE_FILE, "w") as f:
    f.write(new_content)

# 3. LLM Semantic Filtering
genai.configure(api_key=os.environ["GEMINI_API_KEY"])
model = genai.GenerativeModel("gemini-1.5-flash")

prompt = f"""
Evaluate this markdown pricing page diff:
{diff}

Return strict JSON:
{{
  "isSignificant": true,
  "impactScore": 8,
  "headline": "Summary of change",
  "bulletPoints": ["Details"],
  "strategicCounter": "Recommended business response"
}}
"""

resp = model.generate_content(prompt)
clean_json = resp.text.strip().removeprefix("```json").removesuffix("```")
output = json.loads(clean_json)

# 4. Telegram Rich Card Notification
if output.get("isSignificant") and output.get("impactScore", 0) >= 5:
    bullets = "\n".join([f"• {b}" for b in output["bulletPoints"]])
    msg = (
        f"🚨 *COMPETITOR RADAR ALERT: {output['headline']}*\n\n"
        f"*Business Impact:* {output['impactScore']}/10\n\n"
        f"*Key Modifications:*\n{bullets}\n\n"
        f"💡 *Strategic Counter-Action:*\n_{output['strategicCounter']}_"
    )
    requests.post(
        f"https://api.telegram.org/bot{os.environ['TELEGRAM_BOT_TOKEN']}/sendMessage",
        json={"chat_id": os.environ["TELEGRAM_CHAT_ID"], "text": msg, "parse_mode": "Markdown"}
    )
    print("Notification sent.")
```

---

## 4. Cron Scheduling

Run the agent daily at 03:00 AM:

```bash
crontab -e
# Add line:
0 3 * * * cd /home/ubuntu/radar && /usr/bin/python3 engine.py >> /var/log/radar.log 2>&1
```