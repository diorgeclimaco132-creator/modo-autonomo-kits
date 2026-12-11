# Agente Desktop do n8n: Cancela Assinaturas e Cobra Faturas Sozinho

Neste guia prático atualizado para dezembro de **2026**, você aprenderá a configurar um agente de PC open-source com **n8n** e a engine **Nod** (baseada em Electron e MCP). O agente roda tarefas de visualização e clique de forma isolada, impedindo o vazamento de senhas locais e exigindo aprovação no WhatsApp ou Telegram antes de qualquer ação financeira irreversível.

---

## 1. Repositórios de Referência Analisados
- [n8n-io/nod](https://github.com/n8n-io/nod): Motor oficial de nós desktop e integração MCP local.
- [paperclipai/paperclip](https://github.com/paperclipai/paperclip): Sandboxing de navegador para agentes autônomos.
- [nightly-labs/openbot](https://github.com/nightly-labs/openbot): Mapeamento de cliques e visão computacional em tela.
- [DeskLabs-OpenSource/DeskVoice](https://github.com/DeskLabs-OpenSource/DeskVoice): Arquitetura de cliente Electron enxuto.
- [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): Automação de cobranças e faturas via CRM.
- [melgarafael/youtube-growth](https://github.com/melgarafael/youtube-growth): Métricas de monitoramento e logs estruturados.

---

## 2. Estimativa de Custos (Dezembro de 2026)

| Item | Custo Médio Estimado | Frequência |
| :--- | :--- | :--- |
| VPS Host (2 vCPU, 4GB RAM) para o n8n | R$ 32,00 a R$ 48,00 | Mensal |
| API de Visão (Gemini 2.5 Flash / Claude) | R$ 0,02 a R$ 0,05 por tarefa | Por execução |
| Engine Nod + Electron | R$ 0,00 (Open-Source) | Grátis |
| **Custo Total Estimado** | **Aprox. R$ 38,00/mês** | Para ~200 cancelamentos/mês |

---

## 3. Passo a Passo de Instalação e Execução

### Passo 1: Instalação da CLI Nod Desktop
No terminal do seu computador (Linux, Mac ou WSL2):

```bash
# Instale o pacote global do nod runtime
npm install -g @n8n/desktop-node

# Crie a pasta de trabalho segura
mkdir -p ~/nod-workspace && cd ~/nod-workspace
```

### Passo 2: Conectar ao Servidor MCP do n8n
Inicie a ponte local autenticada com seu n8n:

```bash
$ n8n-desktop-node --connect mcp://local.nod
# Resposta esperada:
# ✓ Enclave autenticado com n8n self-hosted
```

### Passo 3: Executar a Tarefa de Cancelamento com Sandbox
Ao solicitar o cancelamento, o Nod sobe um Chromium em container efêmero em menos de 1 segundo:

```bash
$ tarefa: cancelar_plano url=ferramenta.com
# Saídas do terminal:
# ✓ Chromium isolado iniciado em 420ms
# ⚠️ Ação crítica detectada: Cancelamento de cobrança recorrente.
# Solicitando autorização do operador humano via webhook...
```

### Passo 4: Aprovação e Validação de Pixels
Após aprovação no n8n:

```bash
# ✓ Coordenada clicada com sucesso: [x:842, y:310]
# ✓ Cancelamento confirmado via webhook
```

---

## 4. Boas Práticas e Regras de Segurança
1. **Isolamento de Sessão**: Nunca rode o agente com o perfil padrão do seu Chrome. Use sempre o container efêmero gerado pelo Nod (`NOD_WORKSPACE_ISOLATED=true`).
2. **Human-in-the-Loop Obrigatório**: Sempre coloque uma trava de confirmação no n8n antes dos nós `Clica Pixel` que contenham palavras-chave como `Confirm`, `Delete`, `Cancel` ou `Pay`.
3. **Limitação de Taxa**: Defina no n8n um limitador de no máximo 5 tarefas financeiras simultâneas para evitar bloqueios de IP.
