# Guia Completo: Automatizando o Navegador com Claude Code e Playwright MCP (2026)

Se a sua empresa ainda perde horas semanais baixando faturas de portais de fornecedores, preenchendo formulários do governo ou extraindo relatórios de sistemas sem API, você não precisa escrever scripts frágeis de scraping em Python. 

Com o **Playwright MCP**, o Claude Code enxerga a página, entende botões dinâmicos e clica nos lugares certos por conta própria.

---

## 1. O que é o Playwright MCP?

O **Model Context Protocol (MCP)** é o padrão aberto que permite conectar IAs a ferramentas externas. O servidor `@modelcontextprotocol/server-playwright` entrega ao Claude primitivas de navegação real (`browser_navigate`, `browser_click`, `browser_fill`, `browser_download`), permitindo que a IA raciocine sobre o DOM e lide com páginas ricas em JavaScript.

### Arquitetura de Referência da Comunidade
Para entender padrões de produção de agentes integrados a sistemas empresariais, explore os projetos de referência:
- [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM): Automação de pipelines de clientes e contratos.
- [Paperclip](https://github.com/paperclipai/paperclip): Execução de tarefas em navegadores com agentes inteligentes.
- [OpenBot](https://github.com/nightly-labs/openbot): Bots de automação autônoma.
- [n8n NOD](https://github.com/n8n-io/nod): Conexão de gatilhos e orquestração de webhooks.

---

## 2. Custos e Requisitos (Base Dezembro/2026)

| Item | Custo Estimado | Observação |
| :--- | :--- | :--- |
| **Claude Code CLI** | R$ 0,08 a R$ 0,25 por execução | Depende do número de passos visuais |
| **Playwright MCP Server** | R$ 0,00 (Open Source) | Pacote oficial gratuito |
| **Servidor VPS (opcional)** | R$ 29,00 a R$ 45,00/mês | Para rodar em segundo plano (2 vCPU / 4GB RAM) |
| **Total para iniciar** | **Menos de R$ 35,00** | Roda tranquilamente no seu computador local |

---

## 3. Passo a Passo de Instalação

### Passo 1: Instalar dependências do sistema
Certifique-se de ter o Node.js v22 ou superior instalado:
```bash
node -v
```
Instale os binários do Chromium com dependências do sistema operacional:
```bash
npx -y playwright install --with-deps chromium
```

### Passo 2: Conectar o servidor Playwright ao Claude Code
Execute o comando de registro do MCP:
```bash
claude mcp add playwright npx -y @modelcontextprotocol/server-playwright
```
Você verá a mensagem de confirmação:
```text
✓ Servidor 'playwright' conectado ao workspace do Claude
> Ferramentas ativas: browser_navigate, browser_click, browser_fill, browser_download
```

### Passo 3: Executar a primeira automação
Crie uma pasta de destino segura e dispare a tarefa:
```bash
mkdir -p ./downloads/notas_fiscais
claude "Abra o portal de notas fiscais em 'https://fornecedores.empresa.local', navegue até o menu Faturas, aplique o filtro deste mês e baixe os PDFs na pasta ./downloads/notas_fiscais/"
```

---

## 4. Melhores Práticas e Segurança
1. **Sessões Salvas**: Nunca passe senhas puras em prompts. Faça login uma vez manualmente salvando o estado em um arquivo `storageState.json` ou diretório de perfil.
2. **Aprovação Humana**: Mantenha a confirmação ativada para ações que enviem pagamentos ou excluam registros.
3. **Logs Auditáveis**: Salve screenshots automáticos (`browser_screenshot`) após cada download para fins de auditoria fiscal.
