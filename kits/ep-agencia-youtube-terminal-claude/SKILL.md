---
name: youtube-terminal-agency
description: Complete Claude Code and Paperclip agent pipeline orchestrating 11 autonomous agents for YouTube scriptwriting, retention audits, Remotion automated editing, and privacy gatekeeping.
version: 2.1.0
author: Studio Agency Automation
updated: 2026-12-11
---

# YouTube Terminal Agency (11 Agents Pipeline)

Run an end-to-end autonomous YouTube production suite natively from your CLI. Calibrated on your actual YouTube channel metrics via official API, executing automated Remotion video compositing across 700+ graphic presets with mandatory human-in-the-loop review checkpoints.

## Reference Repositories
- [Paperclip Automation Engine](https://github.com/paperclipai/paperclip)
- [YouTube Growth Analytics](https://github.com/melgarafael/youtube-growth)
- [DeskcommCRM Engine](https://github.com/melgarafael/DeskcommCRM)
- [DeskVoice Audio Suite](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [Nod Automation Library](https://github.com/n8n-io/nod)
- [OpenBot Agent CLI](https://github.com/nightly-labs/openbot)

---

## Agent Architecture (11 Roles)

1. **Auditor Agent**: Pulls channel historical analytics via YouTube Data API v3 and calculates median retention dropoff.
2. **Topic Arbitrage Agent**: Scans technical niche trends and scores topic difficulty against subscriber baseline.
3. **Narrative Architect Agent**: Drafts high-retention 3-act scripts using hook templates.
4. **Gatekeeper 1 (Human Gate)**: Interactive CLI review for script approval.
5. **Silence & Pacing Cutter Agent**: Strips audio dead time (threshold: 800ms) with `ffmpeg` + `DeskVoice`.
6. **B-Roll & Asset Collector Agent**: Matches script timestamps to local asset library.
7. **Remotion Motion Designer Agent**: Applies programmatic layout presets from 700+ Remotion modules.
8. **Gatekeeper 2 (Human Gate)**: Reviews rough-cut timestamp manifest before headless GPU/CPU render.
9. **Privacy & Redaction Agent**: Runs screen privacy scanner over raw clips to blur API tokens, IP addresses, and emails.
10. **Headless Render Dispatcher**: Executes Remotion render workers inside headless Ubuntu VPS instances.
11. **Gatekeeper 3 (Master Gate)**: Validates compliance, visual integrity, and generates description/tags.

---

## Environment Variables

```bash
export YOUTUBE_API_KEY="env:YOUTUBE_API_KEY"
export ANTHROPIC_API_KEY="env:ANTHROPIC_API_KEY"
export GEMINI_API_KEY="env:GEMINI_API_KEY"
export REMOTION_CONCURRENCY=4
export OUTPUT_DIR="./dist"
```

---

## Execution Workflow

### Step 1: Initialize Project & Pull Metrics
```bash
paperclip init --template=youtube-agency-2026
paperclip run --agent=auditor --channel-id="YOUR_CHANNEL_ID"
```

### Step 2: Generate Script & Trigger Gate 1
```bash
paperclip run --agent=scriptwriter --topic="Terminal Agents in 2026"
# Gate 1 pauses pipeline for user markdown review
paperclip gate approve --gate=1
```

### Step 3: Run Silence Stripper & Rough Cut
```bash
paperclip run --agent=silence-cutter --input=./raw/recording.mp4 --threshold=0.8s
# Output cuts manifest into ./manifests/cutlist.json
```

### Step 4: Privacy Screen Scan & Graphic Injection
```bash
paperclip run --agent=privacy-redaction --input=./raw/recording.mp4
paperclip run --agent=remotion-composer --presets=700
```

### Step 5: Gate 2 Cutlist Approval & Headless Render
```bash
paperclip gate approve --gate=2
paperclip run --pipeline=youtube-prod
```

### Step 6: Master Output & Gate 3 Final Signoff
```bash
paperclip gate verify --gate=3 --file=./dist/final.mp4
```