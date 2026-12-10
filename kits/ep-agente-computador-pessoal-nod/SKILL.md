---
name: nod-sandbox-desktop-canceler
description: Operates an isolated virtual desktop sandbox with a visual agent to navigate complex portals, bypass dark patterns, cancel subscriptions, and purge credentials safely.
---

# Nod Virtual Desktop Agent Skill

This skill enables an autonomous agent to spawn an ephemeral micro-sandbox running Xvfb (virtual display :99), launch a headless-aware browser, decode visual elements via multimodal vision, and execute human-like mouse/keyboard interactions to cancel unwanted subscriptions or automate portal workflows.

## Reference Repositories
- n8n-io/nod: https://github.com/n8n-io/nod
- nightly-labs/openbot: https://github.com/nightly-labs/openbot
- paperclipai/paperclip: https://github.com/paperclipai/paperclip
- DeskLabs-OpenSource/DeskVoice: https://github.com/DeskLabs-OpenSource/DeskVoice
- melgarafael/DeskcommCRM: https://github.com/melgarafael/DeskcommCRM
- melgarafael/youtube-growth: https://github.com/melgarafael/youtube-growth

## Environment Variables
Ensure the following environment variables are exported before execution:
```bash
export GEMINI_API_KEY="env:GEMINI_API_KEY"
export SANDBOX_DISPLAY=":99"
export SANDBOX_TIMEOUT_SEC="300"
export ARTIFACTS_DIR="./artifacts"
```

## CLI Workflow

### 1. Initialize Micro-Sandbox
Launch the isolated Xvfb server and browser session inside an ephemeral Docker container or local sandbox:
```bash
nod run --tarefa='cancelar-plano' --alvo='telecom'
```
Expected runtime output:
```text
⚙ Subindo sandbox isolada no display :99 [xvfb]
👁 Leitura visual: detectado link oculto 'Prosseguir Cancelamento'
🖱 Executando clique natural -> click(x: 842, y: 615)
✓ Cancelamento confirmado. Comprovante sha256: 8f9a2b
🛡 Contêiner destruído. Sessão expurgada em 380ms
```

### 2. Visual Navigation Loop
1. Take screenshot of `SANDBOX_DISPLAY`.
2. Pass base64 screenshot to Gemini 2.5 Flash / Pro visual parser.
3. Request coordinates `[ymin, xmin, ymax, xmax]` for the cancellation flow, anti-retention dialogs, and 'Confirm' buttons.
4. Execute smooth Bezier curve mouse movement and natural click dispatch.
5. Capture snapshot receipt and hash confirmation.
6. Terminate process and zero-fill temporary storage.

## Safety Guards
- Never reuse the same container profile across different runs.
- Enforce Human-In-The-Loop approval when monetary values or final penalty waivers exceed safety threshold.
- Redact OTPs, passwords, and billing credit card numbers from stored screenshots.