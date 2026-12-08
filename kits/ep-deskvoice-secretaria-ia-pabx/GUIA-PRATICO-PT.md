# Guia Prático: Central Telefônica PABX Asterisk com IA de Voz em Tempo Real

Construa um atendente telefônico autônomo que atende ligações no seu número fixo ou 0800, conversa com linguagem natural humana, responde dúvidas da sua empresa, coleta dados do cliente e envia a transcrição com link direto para o WhatsApp da sua equipe comercial por apenas **R$ 0,08 o minuto**.

---

## 1. Tabela de Custos Reais (Base Dezembro/2026)

| Item | Custo Estimado | Observações |
| :--- | :--- | :--- |
| **Servidor VPS (4 vCPU, 8GB RAM)** | R$ 45,00 a R$ 65,00/mês | Hetzner, Contabo ou Linode (Latência < 35ms) |
| **Número Virtual DID (Fixo ou 0800)** | R$ 19,00 a R$ 35,00/mês | Tarifação receptiva ilimitada em provedores VoIP BR |
| **IA de Voz em Tempo Real (Tokens + Voz)** | R$ 0,06 a R$ 0,08/minuto | Modelos nativos de áudio (Gemini 2.5 Flash Native Voice) |
| **Disparo de Resumo no WhatsApp** | R$ 0,00 | Webhook direto para Deskcomm CRM ou Evolution API |
| **Custo Total Médio por Ligação (2 min)** | **~R$ 0,16** | Comparado a R$ 3,50 de um atendente humano terceirizado |

---

## 2. Repositórios de Referência Recomendados

Estude e utilize as bases de código abertas para acelerar seu ecossistema:
1. **DeskVoice Core**: [https://github.com/DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice) (Orquestrador Asterisk + AudioSocket)
2. **Deskcomm CRM**: [https://github.com/melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) (CRM omnichannel com automação WhatsApp)
3. **YouTube Growth Toolkit**: [https://github.com/melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth)
4. **Paperclip Agent Orchestrator**: [https://github.com/paperclipai/paperclip](https://github.com/paperclipai/paperclip)
5. **n8n NOD CLI**: [https://github.com/n8n-io/nod](https://github.com/n8n-io/nod)
6. **Nightly Labs OpenBot**: [https://github.com/nightly-labs/openbot](https://github.com/nightly-labs/openbot)

---

## 3. Passo a Passo de Instalação no Servidor

### Passo 1: Preparar o ambiente e clonar o projeto
Abra o terminal da sua VPS Ubuntu 24.04/26.04:

```bash
git clone https://github.com/DeskLabs-OpenSource/DeskVoice.git
cd DeskVoice
cp .env.example .env
```

### Passo 2: Configurar variáveis no `.env`
Edite o arquivo `.env` com o nano ou vim:

```ini
# Configurações do Provedor VoIP / SIP Trunk
SIP_PROVIDER_DOMAIN=sip.voipbrasil.com.br
SIP_USERNAME=sua_conta_voip
SIP_PASSWORD=sua_senha_segura
SIP_DID_NUMBER=1140042026

# Inteligência Artificial e Speech Worker
AI_PROVIDER=gemini-native-audio
GEMINI_API_KEY=SUA_CHAVE_AQUI
VOICE_NAME=Puck
SYSTEM_PROMPT="Você é a Clara, recepcionista virtual da DeskLabs. Seja simpática, concisa e qualifique o cliente."

# Notificação WhatsApp
WHATSAPP_WEBHOOK=http://localhost:5678/webhook/novo-lead-telefone
```

### Passo 3: Subir os containers Docker

```bash
docker compose up -d asterisk-sip speech-worker
```

Ao executar, o terminal validará o registro SIP e o canal de áudio bidirecional:
```text
✓ Tronco SIP registrado com sucesso (Latência: 18ms)
✓ Ponte de áudio ativa em ws://localhost:8088/voz
✓ Agente de voz pronto pra atender chamadas
```

---

## 4. O Segredo da Baixa Latência (AudioSocket)

Em vez de pipelines lentos tradicionais (Gravar Áudio -> Transcrever com Whisper -> Chamar LLM -> Sintetizar com TTS), o DeskVoice utiliza o canal **Asterisk AudioSocket** conectado diretamente via streaming WebSocket aos modelos de áudio nativos. 
- **Latência média de resposta:** 380ms a 550ms (sensação de conversa humana instantânea).
- **Barge-in automático:** Se o cliente interromper a fala da IA, o Asterisk cancela a reprodução do áudio imediatamente.

---

## 5. Checklist de Produção e Segurança

- [ ] Configure regras de firewall (`ufw`) bloqueando a porta SIP `5060/udp` exceto para os IPs do seu provedor VoIP.
- [ ] Ative fail2ban para evitar tentativas de força bruta SIP.
- [ ] Cadastre o prompt de segurança para nunca fornecer senhas ou confirmar dados bancários por telefone.
- [ ] Teste a chamada de ferramenta (`function calling`) com números com DDD para certificar que o link do WhatsApp recebe o formato E.164 (`5511999999999`).
