---
name: nod-desktop-agent-n8n
description: Execute autonomous desktop browser workflows via n8n and Nod MCP server with computer-use vision, sandboxed isolation, and mandatory human approval gates for critical billing actions.
---

# Nod Desktop Agent for n8n: Automated Subscription Cancellation & Invoice Collection

This skill enables an autonomous agent to connect a self-hosted n8n instance to local desktop automation using Nod, Electron, and the Model Context Protocol (MCP). It features screen capture, element detection via computer vision, sandboxed Chromium execution, and mandatory authorization prompts before executing destructive actions (e.g., subscription cancellation or payment submission).

## Studied Architecture & Reference Repositories
- **n8n-io/nod**: https://github.com/n8n-io/nod — Desktop node runtime bridging n8n and OS execution.
- **paperclipai/paperclip**: https://github.com/paperclipai/paperclip — Sandboxed agent execution & computer-use primitives.
- **nightly-labs/openbot**: https://github.com/nightly-labs/openbot — Autonomous desktop navigation and visual anchor resolution.
- **DeskLabs-OpenSource/DeskVoice**: https://github.com/DeskLabs-OpenSource/DeskVoice — Lightweight desktop engine architecture.
- **melgarafael/DeskcommCRM**: https://github.com/melgarafael/DeskcommCRM — Invoice handling and CRM synchronization pipelines.
- **melgarafael/youtube-growth**: https://github.com/melgarafael/youtube-growth — Automation telemetry and workflow logging patterns.

## Prerequisites
1. Node.js 22 LTS or newer.
2. Running n8n instance (self-hosted or cloud-connected via tunnel).
3. Vision-capable LLM API Key (e.g., Gemini 2.5 Flash / Claude 3.7 Sonnet) configured in `~/.nod/config.json`.
4. Linux (X11/Wayland), macOS, or Windows with hardware acceleration enabled.

## CLI Quickstart

```bash
# 1. Connect Nod desktop node to self-hosted n8n
n8n-desktop-node --connect mcp://local.nod

# 2. Trigger task with domain constraint and isolated container
task: cancel_sub domain=predatory-tool.com
```

## Workflow Execution Flow

1. **Trigger Screen Capture (`trigger: Captura Tela`)**:
   Captures current viewport or sandboxed browser container frame without exposing system-wide private windows.
2. **Locate Button / Anchor (`agent: Acha Botão`)**:
   Analyzes the screenshot using computer vision to return exact Cartesian coordinates `[x, y]` for target UI elements (e.g., "Cancel Plan", "Download Invoice PDF").
3. **Human-in-the-Loop Gate**:
   Halts if the detected action modifies billing, cancels subscriptions, or submits credentials. Emits approval request to n8n webhook.
4. **Pixel Dispatch (`tool: Clica Pixel`)**:
   Dispatches mouse movement, click events, and keyboard inputs directly to the isolated Chromium session.
5. **Action Validation (`output: Valida Ação`)**:
   Re-inspects DOM and screenshot to confirm status change (e.g., "Subscription Canceled" confirmation banner) and pushes completion webhook to n8n.

## Environment Variables

```env
N8N_MCP_ENDPOINT=http://127.0.0.1:5678/mcp
NOD_WORKSPACE_ISOLATED=true
NOD_REQUIRE_APPROVAL=true
GEMINI_API_KEY=env:GEMINI_API_KEY
```
