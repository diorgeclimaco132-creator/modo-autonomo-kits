# Agência de YouTube no Terminal: 11 Agentes Editando Vídeos por R$ 0,80

Neste guia prático, você aprenderá a configurar uma agência audiovisual autônoma completa dentro do seu terminal em 2026. Utilizando **Claude Code**, **Paperclip**, repositórios open-source consolidados e renderização headless via **Remotion**, seu canal passa a produzir vídeos com padrão cinematográfico, cortes automáticos de silêncio e revisão de privacidade rigorosa.

---

## Repositórios de Referência
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth): Métricas e calibração de audiência com base na API do YouTube.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip): Orquestrador de pipelines e portões de decisão para agentes CLI.
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): Automação de pipelines e despacho de tarefas assíncronas.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice): Tratamento de áudio, detecção de pausas e isolamento vocal.
- [n8n-io/nod](https://github.com/n8n-io/nod): Disparos de webhooks e conectividade distribuída.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot): Motor base de agentes autônomos para terminal.

---

## Tabela de Custos Operacionais (Base Dezembro/2026)

| Item | Custo Unitário por Vídeo | Custo Mensal Estimado (8 vídeos) |
| :--- | :--- | :--- |
| **Tokens de LLM (Claude + Gemini Flash)** | R$ 0,42 | R$ 3,36 |
| **Render Remotion Headless (VPS 4-Core)** | R$ 0,38 | R$ 3,04 |
| **API do YouTube Data v3** | Gratuito (Cota Diária Oficial) | R$ 0,00 |
| **Total Médio por Vídeo Finalizado** | **R$ 0,80** | **R$ 6,40** |

*Nota: Em comparação com uma ilha de edição tradicional humana (R$ 450 a R$ 1.200 por vídeo), a economia supera 99%.*

---

## Arquitetura dos 3 Portões de Revisão Humana

Para garantir que nenhum vídeo alucinado ou dado sensível vá ao ar, a pipeline possui 3 paradas obrigatórias:

1. **Portão 1: Roteiro e Gancho de Retenção** — O terminal pausa e abre o arquivo `.md` para você validar tom de voz e coerência técnica.
2. **Portão 2: Mapa de Cortes e Silêncios** — Validação do arquivo `cutlist.json`. O agente remove pausas maiores que 0,8 segundos, mantendo a cadência natural.
3. **Portão 3: Auditoria de Privacidade e Master** — Scanner de tela detecta chaves de API, senhas ou e-mails no vídeo gravado e aplica desfoque automático antes de aprovar o arquivo final em `./dist/final.mp4`.

---

## Passo a Passo de Instalação e Execução

### 1. Clonar a Estrutura e Instalar Dependências
```bash
git clone https://github.com/paperclipai/paperclip.git youtube-agency
cd youtube-agency
npm install
npm install -g @remotion/cli @anthropic-ai/claude-code
```

### 2. Configurar as Chaves de Ambiente
Crie o arquivo `.env` sem expor segredos reais:
```bash
ANTHROPIC_API_KEY="env:ANTHROPIC_API_KEY"
YOUTUBE_DATA_API_KEY="env:YOUTUBE_DATA_API_KEY"
GEMINI_API_KEY="env:GEMINI_API_KEY"
REMOTION_CONCURRENCY=4
```

### 3. Rodar o Pipeline Completo
```bash
paperclip run --pipeline=youtube-prod
```

Ao executar, você verá no terminal:
```text
$ paperclip run --pipeline=youtube-prod
⚡ Agente [04/11] carregou 700 presets gráficos Remotion
✓ Cortando silêncios: 41 pausas removidas no áudio
✓ Render headless iniciado: Ubuntu 24.04 VPS 4-Core
★ Vídeo master finalizado em 164s: /dist/final.mp4
```