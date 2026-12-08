---
name: autonomous-video-studio
description: Orquestração de 11 agentes autônomos para mineração de código, geração de roteiro e renderização 4K via Remotion controlada por Paperclip e Claude Code em VPS Linux.
---

# Autonomous Video Studio Skill (11-Agent Mesh)

Esta skill capacita agentes de CLI (Claude Code, Gemini CLI, OpenCode) a operar uma produtora de vídeo autônoma orientada a código em ambiente de baixa alocação de hardware (2 vCPU / 4GB RAM), assegurando governança de orçamento e validação determinística de quadros.

## Repositórios de Referência Conectados
- Pipeline Base: [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
- Integração CRM: [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM)
- Governança de Custos: [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- Síntese de Voz e Cues: [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice)
- Automação de Eventos: [n8n-io/nod](https://github.com/n8n-io/nod)
- Orquestrador de Agentes: [nightly-labs/openbot](https://github.com/nightly-labs/openbot)

## Matriz de Agentes
1. **Agente-01 (Minerador de Repositórios)**: Varre árvores git e extrai diffs semânticos e commits relevantes.
2. **Agente-02 (Compilador de Dossiê)**: Sintetiza changelogs técnicos em fatos brutos com fontes auditáveis.
3. **Agente-03 (Validador de Esquema)**: Aplica JSON Schema rigoroso antes de autorizar avanço de etapa.
4. **Agente-04 (Roteirista Narrativo)**: Gera narrativa técnica em blocos temporizados por segundo.
5. **Agente-05 (Sintetizador DeskVoice)**: Executa TTS local/API e extrai fonemas/timestamps (12ms de precisão).
6. **Agente-06 (Diretor de Arte Remotion)**: Converte texto e cues em composições React e propriedades dinâmicas.
7. **Agente-07 (Governador Paperclip)**: Trava execuções que excedam limites de custo por frame ou pipeline.
8. **Agente-08 (Auditor de Legibilidade)**: Avalia contraste, área de respiro e sobreposição de legendas.
9. **Agente-09 (Gerenciador de Render Chromium)**: Controla paralelismo de instâncias do Chromium headless.
10. **Agente-10 (Controlador de Qualidade)**: Inspeciona vídeo gerado em busca de frames pretos ou descompasso de áudio.
11. **Agente-11 (Distribuidor e CRM)**: Publica artefatos e notifica endpoints configurados no DeskcommCRM.

## Instruções de Execução (Passo a Passo)

### 1. Verificação de Governança Orçamentária
Antes de qualquer inferência de modelo generativo ou alocação de worker Chromium, o CLI deve checar com o Agente-07 (Paperclip):
```bash
paperclip check --limit-local 0.18 --currency BRL
```
Se o status retornado for diferente de `ALLOWED`, a esteira aborta imediatamente.

### 2. Mineração e Dossiê Estruturado
Dispare a extração passando o repositório-alvo:
```bash
openbot run miner --repo "https://github.com/melgarafael/youtube-growth" --out ./workspace/dossie.json
```
O `Validador de Esquema` deve certificar que o arquivo cumpre `dossie.schema.json`.

### 3. Geração de Roteiro e Cues Fonéticos
Gere o roteiro e sincronize os blocos de áudio via DeskVoice:
```bash
claude-code run pipeline:script --input ./workspace/dossie.json --out ./workspace/script.json
deskvoice generate --input ./workspace/script.json --out-cues ./remotion/public/audio-cues.json
```

### 4. Empacotamento e Renderização Remotion 4K
Execute o render distribuído com workers adaptados aos limites da VPS:
```bash
claude-code run pipeline:render --spec ep-youtube-growth
```
O comando roda o bundle de 48 composições e renderiza 14.400 quadros usando 4 workers Chromium concorrentes sem estourar o limite de swap da VPS.