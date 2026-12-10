# Practical Guide: Nod Virtual Desktop Sandbox Agent

This guide demonstrates how to configure an autonomous computer-use agent using **Nod**. The agent provisions an ephemeral desktop sandbox (Xvfb virtual display :99), opens a secure Chromium instance, detects dark-pattern cancellation routes via multimodal visual decoding, confirms the contract termination, and purges all session artifacts.

Reference date: December 10, 2026.

---

## 1. Studied Repositories

- **n8n-io/nod**: https://github.com/n8n-io/nod
- **nightly-labs/openbot**: https://github.com/nightly-labs/openbot
- **paperclipai/paperclip**: https://github.com/paperclipai/paperclip
- **DeskLabs-OpenSource/DeskVoice**: https://github.com/DeskLabs-OpenSource/DeskVoice
- **melgarafael/DeskcommCRM**: https://github.com/melgarafael/DeskcommCRM
- **melgarafael/youtube-growth**: https://github.com/melgarafael/youtube-growth

---

## 2. Infrastructure & API Cost Breakdown (2026)

| Item | Estimated Cost | Cadence |
| :--- | :--- | :--- |
| Cloud VPS (2 vCPU / 4 GB RAM) | $6.00 / mo | Monthly |
| Gemini 2.5 Flash Visual Parsing | ~$0.003 per run (~10 screenshots) | Pay-as-you-go |
| Ephemeral Container Storage | $0.00 (instant purge) | Per Run |
| **Average Cost Per Cancelled Contract** | **Less than $0.04** | Per Run |

---

## 3. Step-by-Step Setup

### Step 1: System Level Prerequisites
On your Linux environment:
```bash
sudo apt-get update && sudo apt-get install -y \
  xvfb \
  x11vnc \
  chromium-browser \
  imagemagick \
  jq
```

### Step 2: Clone and Build
```bash
git clone https://github.com/n8n-io/nod.git nod-agent
cd nod-agent
npm install
```

### Step 3: Configure Environment
Create `.env`:
```env
GEMINI_API_KEY="env:GEMINI_API_KEY"
SANDBOX_DISPLAY=":99"
HEADLESS=false
AUTO_PURGE=true
HUMAN_CONFIRMATION_REQUIRED=true
```

### Step 4: Dispatch the Cancellation Command
```bash
nod run --task='cancel-subscription' --target='telecom'
```

The agent will:
1. Initialize Xvfb on display `:99`.
2. Visually parse the retention screen.
3. Detect the hidden grey-on-white "Proceed to Cancellation" link.
4. Dispatch a natural human-like click to `click(x: 842, y: 615)`.
5. Capture proof of termination with SHA-256 validation.
6. Purge the sandbox container in 380ms.