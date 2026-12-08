# Autonomous Video Editing Pipeline with Claude and Remotion on VPS

*Updated for the current late 2026 technical landscape and pricing models.*

This guide shows you how to turn raw audio recordings into polished vertical Shorts/Reels with kinetic subtitles, automatic breath/pause cutting, and dynamic React-based motion graphics using **Claude Code** and **Remotion** on a remote Linux server.

---

## Reference Repositories
- **Channel Growth**: [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
- **CRM & Webhooks**: [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- **Autonomous Orchestration**: [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- **Voice & Audio AI**: [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- **Node Automation**: [n8n-io/nod](https://github.com/n8n-io/nod)
- **Bot Systems**: [nightly-labs/openbot](https://github.com/nightly-labs/openbot)

---

## 1. Cost Overview (US Rates 2026)

| Item | Recommended Service | Monthly / Per Unit Cost |
| :--- | :--- | :--- |
| **Linux VPS (4 vCPU, 8GB RAM)** | Hetzner / DigitalOcean | $7.50 to $12.00 / month |
| **Whisper Transcription** | Self-hosted or Whisper API | $0.015 per 60s video |
| **Claude Code MCP Calls** | Anthropic Claude 3.5 / 3.7 | $0.05 to $0.08 per script synthesis |
| **Average Cost per Rendered Video** | Fully consolidated | **$0.07 to $0.12 per final video** |

*Note: Traditional manual video editing agencies charge between $12.00 and $35.00 per short-form reel.*

---

## 2. Server Configuration Walkthrough

### Step 1: Install System Packages and Headless Chrome Dependencies
```bash
sudo apt update && sudo apt install -y curl ffmpeg libnss3 libatk1.0-0 libatk-bridge2.0-0 \
libcups2 libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 \
libgbm1 libpango-1.0-0 libcairo2 libasound2 python3-pip
```

### Step 2: Setup Node 22 LTS and Remotion Workspace
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

mkdir -p ~/studio-remotion && cd ~/studio-remotion
npx create-video@latest --template=blank .
npm install @remotion/cli @remotion/media-utils
```

### Step 3: Install Claude Code CLI
```bash
npm install -g @anthropic-ai/claude-code
export ANTHROPIC_API_KEY="env:ANTHROPIC_API_KEY"
```

### Step 4: Execute the Autonomous Render Workflow
Place your raw recording in `inputs/input.wav` and run:
```bash
claude-code run 'compile-short --source=input.wav'
```

The Claude Code agent will:
1. Detect silence segments and cut points via Whisper.
2. Write the TSX React composition in `src/ShortSequence.tsx`.
3. Execute Remotion render using headless hardware-accelerated Chromium:

```bash
npx remotion render src/index.ts ShortOut out/final.mp4
```

---

## 3. Production Best Practices
- Enforce a 3-minute hard timeout per render pass.
- Store output files on an S3-compatible bucket or CDN once rendering finishes.
- Use pre-warmed Chromium instances when processing batches.