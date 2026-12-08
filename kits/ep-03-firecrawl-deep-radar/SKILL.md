---
name: competitor-intelligence-radar
description: Autonomous competitor radar that scrapes competitor pricing pages via self-hosted Firecrawl, computes structured DOM/markdown diffs, evaluates business impact via LLM, and sends rich alerts to Telegram.
---

# Competitor Intelligence Radar (Firecrawl + LLM)

This skill enables an autonomous agent to monitor competitor pricing and product changes on a schedule, isolate high-signal diffs, summarize strategic moves, and dispatch instant Telegram alerts.

## Prerequisites & Environment

Ensure the following environment variables are set in your execution environment:

```bash
export FIRECRAWL_API_URL="http://localhost:3002"
export GEMINI_API_KEY="env:GEMINI_API_KEY"
export TELEGRAM_BOT_TOKEN="env:TELEGRAM_BOT_TOKEN"
export TELEGRAM_CHAT_ID="env:TELEGRAM_CHAT_ID"
export RADAR_STORAGE_DIR="./data/radar_snapshots"
```

## Execution Workflow

### Step 1: Scrape Competitor Target via Firecrawl
Invoke the local self-hosted Firecrawl instance to render JavaScript and return sanitized Markdown.

```bash
curl -s -X POST "${FIRECRAWL_API_URL}/v1/scrape" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://competitor.io/pricing",
    "pageOptions": {
      "onlyMainContent": true,
      "waitFor": 3000
    }
  }' > /tmp/current_scrape.json
```

### Step 2: Compute Structural Diff
Compare the newly acquired markdown content against the previous run snapshot stored in `$RADAR_STORAGE_DIR/competitor_pricing_latest.md`.

```python
import os, json, difflib

snapshot_file = "data/radar_snapshots/competitor_pricing_latest.md"
os.makedirs("data/radar_snapshots", exist_ok=True)

with open("/tmp/current_scrape.json") as f:
    data = json.load(f)

current_md = data.get("data", {}).get("markdown", "")

previous_md = ""
if os.path.exists(snapshot_file):
    with open(snapshot_file, "r") as f:
        previous_md = f.read()

diff = list(difflib.unified_diff(
    previous_md.splitlines(keepends=True),
    current_md.splitlines(keepends=True),
    fromfile="previous",
    tofile="current",
    n=3
))

if diff:
    with open("/tmp/diff_detected.patch", "w") as f:
        f.writelines(diff)
    with open(snapshot_file, "w") as f:
        f.write(current_md)
    print("DIFF_FOUND")
else:
    print("NO_DIFF")
```

### Step 3: LLM Strategic Impact Analysis
If `DIFF_FOUND` is triggered, process `/tmp/diff_detected.patch` using Gemini with structured JSON output.

```bash
python3 -c '
import os, json, google.generativeai as genai

genai.configure(api_key=os.environ["GEMINI_API_KEY"])
model = genai.GenerativeModel("gemini-1.5-flash")

with open("/tmp/diff_detected.patch") as f:
    diff_text = f.read()

prompt = f"""
Analyze the following markdown diff from a competitor pricing page.
Extract concrete business changes (pricing shifts, new tiers, limits removed).
Rate business impact from 1-10.

Diff:
{diff_text}

Respond ONLY with JSON:
{{
  "hasStrategicImpact": boolean,
  "impactScore": int,
  "headline": "string",
  "keyChanges": ["item 1", "item 2"],
  "counterAction": "recommended strategic move"
}}
"""

res = model.generate_content(prompt)
with open("/tmp/llm_analysis.json", "w") as out:
    out.write(res.text.strip().removeprefix("```json").removesuffix("```"))
'
```

### Step 4: Dispatch Telegram Alert
If `hasStrategicImpact` is `true` and `impactScore >= 5`, build and send a formatted markdown message.

```bash
python3 -c '
import os, json, requests

with open("/tmp/llm_analysis.json") as f:
    analysis = json.load(f)

if analysis.get("hasStrategicImpact") and analysis.get("impactScore", 0) >= 5:
    token = os.environ["TELEGRAM_BOT_TOKEN"]
    chat_id = os.environ["TELEGRAM_CHAT_ID"]
    
    bullets = "\n".join([f"• {k}" for k in analysis.get("keyChanges", [])])
    msg = (
        f"🚨 *RADAR CONCORRÊNCIA: {analysis.get(\"headline\")}*\n\n"
        f"*Score de Impacto:* {analysis.get(\"impactScore\")}/10\n\n"
        f"*Mudanças Detectadas:*\n{bullets}\n\n"
        f"💡 *Ação Recomendada:*\n_{analysis.get(\"counterAction\")}_"
    )
    
    requests.post(
        f"https://api.telegram.org/bot{token}/sendMessage",
        json={"chat_id": chat_id, "text": msg, "parse_mode": "Markdown"}
    )
'
```
