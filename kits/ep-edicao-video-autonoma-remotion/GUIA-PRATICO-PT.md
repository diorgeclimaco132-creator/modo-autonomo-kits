# Pipeline de Edição Autônoma de Vídeo com Claude e Remotion na VPS

*Atualizado para a realidade técnica e de custos de dezembro de 2026.*

Este guia ensina você a transformar gravações de áudio cru em vídeos verticais (Shorts/Reels) com legendas dinâmicas, cortes de respiração automáticos e motion graphics programáticos utilizando **Claude Code** e **Remotion** rodando direto numa VPS Linux.

---

## Repositórios de Referência e Inspiração
- **Automação de Canal**: [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
- **CRM & Gatilhos**: [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- **Automação Agentic**: [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- **Processamento de Voz**: [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- **Workflows Declarativos**: [n8n-io/nod](https://github.com/n8n-io/nod)
- **Bot Runners**: [nightly-labs/openbot](https://github.com/nightly-labs/openbot)

---

## 1. Estrutura de Custos Estimados (Tabela Brasil 2026)

| Item | Serviço Recomendado | Custo Mensal / Unitário |
| :--- | :--- | :--- |
| **VPS Linux (4 vCPU, 8GB RAM)** | Hetzner Cloud / Contabo | R$ 42,00 a R$ 68,00 / mês |
| **Whisper Transcription** | Whisper local (grátis) ou API | R$ 0,08 por vídeo de 60s |
| **Claude Code (MCP / Anthropic)** | Claude 3.5 Sonnet / Claude 3.7 | R$ 0,25 a R$ 0,45 por script |
| **Custo Final por Vídeo Renderizado** | Total consolidado | **R$ 0,42 a R$ 0,85 por Short finalizado** |

*Nota: Em softwares de edição tradicionais com contratação humana, o custo médio por vídeo gira em torno de R$ 60,00 a R$ 150,00.*

---

## 2. Passo a Passo de Instalação na VPS

### Passo 1: Atualizar pacotes e dependências do Chromium
```bash
sudo apt update && sudo apt install -y curl ffmpeg libnss3 libatk1.0-0 libatk-bridge2.0-0 \
libcups2 libdrm2 libxkbcommon0 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 \
libgbm1 libpango-1.0-0 libcairo2 libasound2 python3-pip
```

### Passo 2: Configurar o Node.js 22 LTS e Remotion
```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

mkdir -p ~/studio-remotion && cd ~/studio-remotion
npx create-video@latest --template=blank .
npm install @remotion/cli @remotion/media-utils
```

### Passo 3: Configurar o Claude Code CLI
```bash
npm install -g @anthropic-ai/claude-code
export ANTHROPIC_API_KEY="sua_chave_aqui"
```

### Passo 4: Executar o Workflow Autônomo
Coloque seu áudio bruto em `inputs/entrada.wav` e rode:
```bash
claude-code run 'compilar-short --audio=entrada.wav'
```

O Claude Code irá:
1. Invocar o extrator de silêncios do Whisper.
2. Montar a timeline em `src/ShortSequence.tsx`.
3. Renderizar o vídeo 1080x1920 a 60fps usando o Chromium em background.

```bash
npx remotion render src/index.ts ShortOut out/final.mp4
```

---

## 3. Checklist de Produção Segura
- [ ] Ativar limite de timeout de 180 segundos no renderizador Remotion.
- [ ] Garantir que o diretório `out/` tenha permissões de escrita sem `sudo`.
- [ ] Manter backups das fontes tipográficas TTF em `public/fonts`.