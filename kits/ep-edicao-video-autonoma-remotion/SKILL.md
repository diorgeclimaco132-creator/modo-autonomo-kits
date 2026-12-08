---
name: autonomous-video-editor-remotion
description: Autonomous video editing pipeline driven by Claude Code MCP, Whisper silence trimming, and programmatic Remotion TSX rendering on a Linux VPS.
version: 2.1.0
author: Studio Automation Stack (2026)
reference_repositories:
  - https://github.com/melgarafael/youtube-growth
  - https://github.com/melgarafael/DeskcommCRM
  - https://github.com/paperclipai/paperclip
  - https://github.com/DeskLabs-OpenSource/DeskVoice
  - https://github.com/n8n-io/nod
  - https://github.com/nightly-labs/openbot
---

# Autonomous Video Editing Pipeline with Claude Code & Remotion

This skill enables an autonomous agent (Claude Code, Gemini CLI, or OpenCode) to ingest raw audio/video files, detect silence segments using OpenAI Whisper or local `silence-detect`, synthesize structured Remotion TSX compositions, and trigger hardware-accelerated headless video renders on an Ubuntu VPS.

## System Architecture

1. **Trigger**: Incoming raw media placed in `inputs/` (`.wav`, `.mp3`, or `.mp4`).
2. **Agent / MCP Tool**: Claude Code invokes local transcription and silence extraction via the CLI tool `deskvoice-cli` or `whisper-timestamped`.
3. **Composition Synthesis**: Claude Code generates dynamic, frame-accurate Remotion layouts (`src/ShortSequence.tsx`) containing motion graphics, dynamic subtitles, and zoom cuts.
4. **Renderer**: Headless Chromium via `npx remotion render` outputs high-bitrate vertical (1080x1920) or 4K videos to `out/`.

## Prerequisites

- Node.js 22 LTS or newer
- FFmpeg 6.0+ with libx264/nvenc support
- Chromium dependencies for headless Remotion (`libnss3`, `libasound2`, `libgbm1`)
- Python 3.11+ (for Whisper/DeskVoice utilities)
- Claude Code CLI installed globally (`npm install -g @anthropic-ai/claude-code`)

## Agent Execution Steps

### Step 1: Detect and Trim Silence
When triggered with an input audio/video file:
```bash
claude-code run "compilar-short --audio=inputs/entrada.wav"
```
The internal MCP runner triggers Whisper timestamp detection:
```bash
python3 -m deskvoice.silence_detector \
  --input inputs/entrada.wav \
  --threshold -32dB \
  --min-silence 0.4 \
  --output-metadata metadata/cutpoints.json
```

### Step 2: Generate Remotion Composition Code
The agent reads `metadata/cutpoints.json` and updates `src/ShortSequence.tsx`.
- Generates `<Series>` blocks for audio segments.
- Maps transcript words to dynamic kinetic text animations using `<Spring>`.
- Adds subtle Ken Burns zoom transitions every 3-5 seconds.

### Step 3: Headless Rendering
Trigger the Remotion bundle render:
```bash
npx remotion render src/index.ts ShortOut out/final.mp4 \
  --gl=angle \
  --concurrency=4 \
  --codec=h264 \
  --crf=18
```

### Step 4: Verification and Quality Gate
- Verify `out/final.mp4` file size > 5MB.
- Check audio/video synchronization offset (< 30ms).
- Generate a 3-frame thumbnail contact sheet using FFmpeg:
```bash
ffmpeg -i out/final.mp4 -vf "fps=1/5,scale=360:-1" metadata/preview_%02d.jpg
```

## Safety and Guardrails
- **No Secret Leaks**: All LLM calls run through localized environment variables (`ANTHROPIC_API_KEY`).
- **Render Quota Timeout**: Rendering tasks kill automatically after 180 seconds to avoid hung headless Chromium instances.
- **Human Approval**: The final deployment to YouTube or storage requires explicit operator confirmation.