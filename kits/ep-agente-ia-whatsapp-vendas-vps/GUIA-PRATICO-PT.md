# Agente de Vendas no WhatsApp Rodando em VPS Própria (Guia Definitivo 2026)

Chega de pagar R$ 497/mês em plataformas de automação de WhatsApp que cobram por contato ativo e travam suas mensagens. Neste guia, você vai subir uma infraestrutura própria de atendimento inteligente com **Evolution API**, banco **PostgreSQL com pgvector** e um worker autônomo com LLM que escuta áudios, confere o estoque em tempo real e emite cobrança PIX automática.

---

## 1. Tabela Realista de Custos (2026)

| Item | Provedor / Tecnologia | Custo Mensal (R$) |
|---|---|---||
| VPS Linux (2 vCPU / 4 GB RAM) | Hetzner / Hostinger / Contabo | R$ 28,00 a R$ 45,00 |
| Gateway WhatsApp | Evolution API (Open Source) | R$ 0,00 (Gratuito) |
| Banco Vetorial | PostgreSQL + pgvector (Docker) | R$ 0,00 (Self-hosted) |
| Transcrição de Áudio + LLM | Gemini 2.5 Flash / Groq Whisper | ~R$ 0,02 por venda fechada |
| **Total Médio Mensal** | **Infraestrutura Completa Própria** | **~R$ 35,00 / mês** |

> *Economia de mais de R$ 450,00 por mês comparado a soluções SaaS fechadas.*

---

## 2. Pré-requisitos

- Uma VPS rodando Ubuntu 24.04 LTS ou Debian 12 limpa.
- Domínio apontado com registro A para o IP da sua VPS (`vps.seudominio.com.br`).
- Docker e Docker Compose instalados.
- Um número de WhatsApp comercial ou chip reserva para validação inicial.

---

## 3. Repositórios de Estudo Recomendados

Antes de codificar, analise a arquitetura destes projetos abertos:
- [DeskcommCRM (CRM & Pipelines)](https://github.com/melgarafael/DeskcommCRM)
- [YouTube Growth Automations](https://github.com/melgarafael/youtube-growth)
- [Paperclip (Agent Orchestrator)](https://github.com/paperclipai/paperclip)
- [DeskVoice (Tratamento de Áudio & Voz)](https://github.com/DeskLabs-OpenSource/DeskVoice)
- [NOD (Bridges e Workflows)](https://github.com/n8n-io/nod)
- [OpenBot (Conectores de Mensageria)](https://github.com/nightly-labs/openbot)

---

## 4. Passo a Passo de Instalação

### Passo 1: Acessar a VPS e Criar o Projeto
```bash
ssh root@SEU_IP_VPS
mkdir -p ~/agente-whatsapp && cd ~/agente-whatsapp
```

### Passo 2: Executar o Assistente via Claude Code
Com o CLI configurado na sua máquina ou VPS, execute:
```bash
claude code 'subir agente de vendas whatsapp com evolution-api'
```
O agente executará:
1. Clonagem e estruturação do worker.
2. Inicialização do Docker Compose com Evolution API e PostgreSQL com pgvector.
3. Configuração do Nginx reverso com certificado SSL Let's Encrypt automático.
4. Renderização do QR Code no terminal para conexão imediata do WhatsApp.

### Passo 3: Conectar o WhatsApp
Quando aparecer o QR Code no terminal:
1. Abra o WhatsApp no celular.
2. Vá em **Aparelhos Conectados** > **Conectar Aparelho**.
3. Aponte a câmera para o QR Code exibido pelo terminal da VPS.
4. Status esperado: `✓ Status do agente: ATIVO E ESCUTANDO 24/7`.

### Passo 4: Teste de Conversão e Segurança
- Envie um áudio perguntando: *"Tem camiseta preta tamanho G disponível? Quanto fica o frete para o CEP 01310-100?"*
- O agente transcreve o áudio, executa a tool `Consulta Estoque`, responde em texto humanizado e gera a chave PIX copia-e-cola com valor exato.

---

## 5. Boas Práticas Contra Bloqueio

- **Aquecimento de Chip**: Nunca dispare mensagens ativas em massa para contatos frios. Use o agente apenas para responder quem chamou primeiro (*inbound*).
- **Intervalo Humano**: Configure delay de digitação de 1 a 3 segundos entre mensagens.
- **Transbordo Humano**: Caso o cliente diga "quero falar com atendente", o agente pausa a automação e notifica sua equipe.