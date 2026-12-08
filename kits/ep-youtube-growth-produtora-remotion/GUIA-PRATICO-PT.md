# Guia Prático: Produtora Autônoma com 11 Agentes de IA em VPS de R$ 45,49/mês

Neste guia, você aprenderá a configurar do zero uma esteira de produção de vídeo 4K totalmente autônoma, operada por 11 agentes de inteligência artificial, utilizando Claude Code, Paperclip e Remotion dentro de uma VPS Linux básica.

## 1. Arquitetura e Tabela de Custos (Dezembro de 2026)

| Item | Finalidade | Custo Médio Estimado |
| :--- | :--- | :--- |
| VPS Linux (2 vCPU / 4GB RAM) | Hospedagem dos agentes e renderização | R$ 45,49 / mês |
| Inferência Claude Code / Gemini | Mineração de código e geração de roteiro | ~R$ 0,11 por episódio |
| DeskVoice TTS | Síntese de voz com cues de milissegundos | ~R$ 0,04 por episódio |
| Paperclip Governance | Monitoramento e travas orçamentárias | Gratuito (Open-Source) |
| **Total Médio por Vídeo 4K Renderizado** | **Infraestrutura proporcional + APIs** | **~R$ 0,18 por vídeo** |

## 2. Repositórios Oficiais do Ecossistema

Clone as referências necessárias para o ambiente local:
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth) — Pipeline de automação e templates Remotion.
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) — Disparo de webhooks e controle de status.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip) — Camada de corte de gastos e governança.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) — Geração de voz ultra-sincronizada.
- [n8n-io/nod](https://github.com/n8n-io/nod) — Automação de triggers e orquestração leve.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot) — Agentes de CLI e manipulação de arquivos.

## 3. Preparando o Ambiente na VPS

Instale Node.js 22 LTS, Chromium headless e dependências de sistema:

```bash
sudo apt update && sudo apt install -y curl git ffmpeg chromium-browser
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g @anthropic-ai/claude-code @remotion/cli paperclip-cli
```

Configure swap de 4GB para evitar que o render de Chromium esgote a memória RAM da VPS:
```bash
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

## 4. Configuração do Guardião Paperclip

Crie o arquivo `paperclip.config.json` para travar gastos no valor teto de R$ 0,18 por renderização:

```json
{
  "currency": "BRL",
  "maxSpendPerRun": 0.18,
  "alertWebhook": "http://localhost:5678/webhook/budget-alert",
  "dryRun": false
}
```

## 5. Execução do Pipeline Ponta a Ponta

Com as variáveis de ambiente carregadas (`ANTHROPIC_API_KEY` ou `GEMINI_API_KEY`), dispare o pipeline com o comando do episódio:

```bash
$ claude-code run pipeline:render --spec ep-youtube-growth
```

**O que acontece nos bastidores:**
1. O Agente-07 (Paperclip) valida se há saldo e aprova a transação.
2. O Agente-01 e o Agente-02 analisam os commits mais recentes dos repositórios.
3. O Agente-03 valida o esquema de dados do dossiê técnico.
4. O Agente-05 sintetiza o áudio gerando marcadores com precisão milimétrica (12ms).
5. O Agente-09 inicia 4 workers de Chromium para renderizar 14.400 quadros.
6. O resultado final é entregue compilado em `/dist/final_4k60.mp4` sem nenhum aviso de frame corrompido.