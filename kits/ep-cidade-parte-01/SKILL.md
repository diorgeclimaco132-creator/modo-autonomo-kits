---
name: ai-city-genesis-protocol
description: Bootstrap a deterministic multi-agent municipal simulation engine from ground zero with ledger auditing, constitution validation, and citizen zero constraints.
---

# AI City Genesis Protocol (Ep. 01)

This skill configures the municipal architecture for an autonomous simulated town using local state machines and verifiable agent constraints.

## Prerequisites
- Node.js v22+ or Bun v1.2+
- SQLite 3.45+ or libSQL
- Gemini API Key with access to Gemini 2.5 Flash / Pro (`GEMINI_API_KEY`)
- Local working directory: `~/cidade-ia`

## Step 1: Initialize Municipal Storage Engine
Initialize the transactional ledger to ensure every event, resource transfer, and administrative rule is immutable.

```bash
mkdir -p ~/cidade-ia/data
cd ~/cidade-ia
cat << 'EOF' > schema.sql
CREATE TABLE IF NOT EXISTS city_constitution (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  article_number INTEGER NOT NULL UNIQUE,
  title TEXT NOT NULL,
  rule_content TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS city_ledger (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  tick INTEGER NOT NULL,
  event_type TEXT NOT NULL,
  actor_id TEXT,
  payload_json TEXT NOT NULL,
  hash TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS city_state (
  key TEXT PRIMARY KEY,
  value TEXT NOT NULL,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
EOF
sqlite3 data/city.db < schema.sql
```

## Step 2: Establish Constitution & Ground Zero Rules
Execute the initial seed script declaring population zero, municipal treasury, and core survival heuristics.

```bash
cat << 'EOF' > seed_constitution.js
import Database from 'better-sqlite3';
const db = new Database('data/city.db');

const articles = [
  { article: 1, title: 'Soberania Operacional', rule: 'A cidade inicia com 0 habitantes biológicos e 0 agentes ativos até a aprovação de cada persona.' },
  { article: 2, title: 'Lastro Econômico', rule: 'Nenhum valor fiscal ou de energia pode ser criado sem registro auditável em bloco no city_ledger.' },
  { article: 3, title: 'Meta Inicial de Sobrevivência', rule: 'A cidade deve atingir estabilidade de infraestrutura (água, energia, computação) antes de acolher o primeiro morador.' }
];

const insert = db.prepare('INSERT OR REPLACE INTO city_constitution (article_number, title, rule_content) VALUES (?, ?, ?)');
for (const a of articles) {
  insert.run(a.article, a.title, a.rule);
}

db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('population', '0')").run();
db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('treasury_cents', '100000')").run(); // R$ 1.000,00 base capital
db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('power_grid_mw', '0')").run();

console.log('Constituição municipal registrada. Moradores: 0.');
EOF
node seed_constitution.js
```

## Step 3: Run the Genesis Sanity Verification
Verify that the database integrity is intact and ready for autonomous clock cycles.

```bash
sqlite3 data/city.db "SELECT key, value FROM city_state;"
sqlite3 data/city.db "SELECT article_number, title FROM city_constitution;"
```