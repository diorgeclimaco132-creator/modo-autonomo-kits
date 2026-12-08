# Practical Guide: Autonomous 11-Agent Video Production Studio on a $7.99/mo VPS

This guide shows you how to deploy a deterministic, code-driven autonomous video production pipeline powered by 11 specialized AI agents using Claude Code, Paperclip, and Remotion on an affordable Linux VPS.

## 1. Architecture & Monthly Cost Breakdown (December 2026)

| Component | Role | Estimated Cost |
| :--- | :--- | :--- |
| Entry VPS (2 vCPU / 4GB RAM) | Agent execution runtime & Remotion rendering | $7.99 / month |
| Claude Code / Gemini API | Codebase mining, facts summarization, screenplay | ~$0.02 per video |
| DeskVoice TTS Engine | Voice generation with timestamped phoneme cues | ~$0.01 per video |
| Paperclip Governance | Budget ceiling enforcement & safety aborts | $0.00 (Open Source) |
| **Total Cost Per 4K 60fps Video** | **Amortized compute + API usage** | **~$0.03 per video** |

## 2. Connected Reference Repositories

- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth) — Remotion motion templates and build scripts.
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) — CRM pipelines and trigger handlers.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Autonomous spend guardrails.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) — Sub-frame audio alignment.
- [n8n-io/nod](https://github.com/n8n-io/nod) — Webhook dispatch and cron triggers.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) — CLI agent workflow orchestrator.

## 3. Server Setup & Optimization

Install Node.js 22 LTS, headless Chromium, and required system tools on Ubuntu 24.04/26.04:

```bash
sudo apt update && sudo apt install -y curl git ffmpeg chromium-browser
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g @anthropic-ai/claude-code @remotion/cli paperclip-cli
```

Enable a 4GB swap space to sustain multi-worker Chromium rendering under 4GB physical RAM:
```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## 4. Paperclip Safety Rule Definition

Save the following guardrail configuration as `paperclip.config.json`:

```json
{
  "currency": "USD",
  "maxSpendPerRun": 0.03,
  "alertWebhook": "http://localhost:5678/webhook/budget-alert",
  "dryRun": false
}
```

## 5. Running the Pipeline

Run the production workflow using Claude Code:

```bash
$ claude-code run pipeline:render --spec ep-youtube-growth
```

Expected console logs:
```text
⚡ Paperclip: verified budget authorization ($0.03 limit)
✓ Agent-04: Audio cues synchronized with 12ms precision
✓ Remotion: 48 React compositions bundled in 1.4s
🚀 Rendering 14,400 frames across 4 Chromium workers...
✨ Output: /dist/final_4k60.mp4 (4m 12s | 0 warnings)
```