# Monte Sua Cidade IA — Parte 1: Começando com Zero Moradores

Bem-vindo ao primeiro episódio prático da série de simulação autônoma de cidades usando agentes de Inteligência Artificial em 2026. Neste guia, montamos o **Grau Zero**: o banco de dados que guarda as leis fundamentais, os recursos iniciais e a garantia de que a cidade não começa com caos ou alucinações de agentes não supervisionados.

---

## 1. Visão Geral e Custos Estimados (Dezembro/2026)

Você não precisa gastar fortunas para rodar esta infraestrutura:
- **Computador/VPS:** Pode rodar no seu notebook local (custo zero) ou numa VPS modesta (2 vCPU, 4GB RAM) por cerca de **R$ 28,00 a R$ 42,00/mês**.
- **Tokens de API (Gemini 2.5 Flash):** Para a fase de bootstrap e regras constitucionais, o consumo fica abaixo de **R$ 0,15** por rodada de validação.

---

## 2. Passo a Passo de Execução

### Passo 2.1: Criar o Ambiente Isolado
Abra o terminal e monte a pasta estruturada do projeto:
```bash
mkdir -p ~/cidade-ia/data
cd ~/cidade-ia
npm init -y
npm install better-sqlite3 dotenv
```

### Passo 2.2: Criar o Esquema Imutável
Crie o arquivo `schema.sql` com as tabelas de estado e registro cronológico:
```sql
-- schema.sql
CREATE TABLE IF NOT EXISTS city_constitution (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  article_number INTEGER NOT NULL UNIQUE,
  title TEXT NOT NULL,
  rule_content TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS city_ledger (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  tick INTEGER NOT NULL,
  event_type TEXT NOT NULL,
  actor_id TEXT,
  payload_json TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS city_state (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL
);
```

Inicie o banco SQLite:
```bash
sqlite3 data/city.db < schema.sql
```

### Passo 2.3: Configurar as Leis Fundamentais e Meta 0
Crie o arquivo de inicialização da constituição (`init_genesis.js`):
```javascript
import Database from 'better-sqlite3';
const db = new Database('data/city.db');

const stmt = db.prepare('INSERT OR REPLACE INTO city_constitution (article_number, title, rule_content) VALUES (?, ?, ?)');
stmt.run(1, 'Gênese Populacional', 'A cidade opera estritamente com zero residentes autônomos até que as redes de energia e água atinjam redundância.');
stmt.run(2, 'Transparência de Caixa', 'Nenhum centavo pode ser alocado por agentes sem assinatura no ledger municipal.');

db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('populacao_ativa', '0')").run();
db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('tesouro_municipal_reais', '1000.00')").run();

console.log('Estado inicial da Cidade IA gravado com sucesso.');
```

Execute:
```bash
node init_genesis.js
```

---

## 3. Checklist de Validação do Episódio
- [ ] Banco `city.db` criado dentro da pasta `data/`.
- [ ] `populacao_ativa` igual a `0` confirmado no banco.
- [ ] Leis fundamentais gravadas sem duplicidade de artigos.
- [ ] Arquivo `.env` configurado com `GEMINI_API_KEY=env:GEMINI_API_KEY` (nunca commitar chaves reais no GitHub!).

No próximo episódio, ativaremos o primeiro agente: o Engenheiro Chefe de Infraestrutura!