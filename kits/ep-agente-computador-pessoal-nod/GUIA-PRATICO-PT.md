# Guia Prático: Agente com Sandbox e Navegador Próprio (Nod)

Neste guia, você vai configurar um agente autônomo baseado no **Nod** que cria um computador virtual isolado (display virtual Xvfb :99), abre um navegador real, enxerga os botões camuflados por dark patterns e executa o cancelamento de serviços chatos de telecom ou SaaS.

Data de referência: 10 de dezembro de 2026.

---

## 1. Repositórios Oficiais Estudados

- **n8n-io/nod**: https://github.com/n8n-io/nod
- **nightly-labs/openbot**: https://github.com/nightly-labs/openbot
- **paperclipai/paperclip**: https://github.com/paperclipai/paperclip
- **DeskLabs-OpenSource/DeskVoice**: https://github.com/DeskLabs-OpenSource/DeskVoice
- **melgarafael/DeskcommCRM**: https://github.com/melgarafael/DeskcommCRM
- **melgarafael/youtube-growth**: https://github.com/melgarafael/youtube-growth

---

## 2. Checklist de Custos Reais (Base Brasil 2026)

| Item | Custo Médio Estimado | Frequência |
| :--- | :--- | :--- |
| VPS Linux (2 vCPU / 4 GB RAM) | R$ 32,00 / mês | Mensal |
| Chamadas Multimodais de Visão (Gemini 2.5) | ~R$ 0,02 por cancelamento (10 telas) | Por Execução |
| Armazenamento Temporário de Comprovantes | R$ 0,00 (expurgo automático) | Por Execução |
| **Total Estimado por Operação** | **Menos de R$ 0,15 por caso resolvido** | Variável |

---

## 3. Passo a Passo de Instalação

### Passo 1: Instalação das Dependências do Sistema
No seu terminal Ubuntu 24.04 ou Debian 12:
```bash
sudo apt-get update && sudo apt-get install -y \
  xvfb \
  x11vnc \
  chromium-browser \
  imagemagick \
  jq
```

### Passo 2: Clonar o Motor do Agente
```bash
git clone https://github.com/n8n-io/nod.git nod-agent
cd nod-agent
npm install
```

### Passo 3: Configurar o Arquivo de Ambiente
Crie o arquivo `.env`:
```env
GEMINI_API_KEY="env:GEMINI_API_KEY"
SANDBOX_DISPLAY=":99"
HEADLESS=false
AUTO_PURGE=true
HUMAN_CONFIRMATION_REQUIRED=true
```

### Passo 4: Executar a Tarefa de Cancelamento
```bash
nod run --tarefa='cancelar-plano' --alvo='telecom'
```

O agente executará:
1. Abertura do display Xvfb no `:99`.
2. Leitura visual da página de retenção.
3. Identificação do link oculto cinza-claro *'Prosseguir Cancelamento'*.
4. Clique com coordenadas normalizadas `click(x: 842, y: 615)`.
5. Obtenção do código de protocolo e comprovante com hash SHA-256.
6. Destruição imediata da sandbox em menos de 400ms.