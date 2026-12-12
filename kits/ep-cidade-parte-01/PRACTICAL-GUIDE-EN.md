# Build Our AI City — Part 1: Starting With Zero Citizens

Welcome to Episode 1 of the autonomous AI City simulation series in 2026. In this guide, we bootstrap the **Ground Zero state**: establishing our immutable civic ledger, foundational bylaws, resource pools, and ensuring the simulation begins in a deterministic state before spawning autonomous citizens.

---

## 1. Architecture & Estimated Costs (December 2026)

- **Host Server / Laptop:** Free to run on localhost, or lightweight cloud VPS (2 vCPU, 4GB RAM) for **$5.00 to $7.50/month**.
- **LLM Token Ingestion (Gemini 2.5 Flash):** Constitution synthesis and integrity tests cost less than **$0.02** for the initial setup.

---

## 2. Hands-on Execution

### Step 2.1: Initialize Working Directory
Open your terminal and scaffold the project:
```bash
mkdir -p ~/ai-city/data
cd ~/ai-city
npm init -y
npm install better-sqlite3 dotenv
```

### Step 2.2: Define the SQLite Civic Ledger
Save the following schema to `schema.sql`:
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

Apply the schema:
```bash
sqlite3 data/city.db < schema.sql
```

### Step 2.3: Seed Ground Zero State
Create `init_genesis.js`:
```javascript
import Database from 'better-sqlite3';
const db = new Database('data/city.db');

const stmt = db.prepare('INSERT OR REPLACE INTO city_constitution (article_number, title, rule_content) VALUES (?, ?, ?)');
stmt.run(1, 'Zero Citizens Mandate', 'The municipal engine operates at exactly 0 citizens until foundational power and water grids pass automated audit.');
stmt.run(2, 'Ledger Primacy', 'No civic balance may be altered without cryptographically timestamped ledger entries.');

db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('active_population', '0')").run();
db.prepare("INSERT OR REPLACE INTO city_state (key, value) VALUES ('treasury_usd', '200.00')").run();

console.log('AI City Ground Zero initialized. Citizens: 0.');
```

Run the seed file:
```bash
node init_genesis.js
```

---

## 3. Verification Checklist
- [ ] Database file `data/city.db` exists and has permissions `644`.
- [ ] `active_population` verified as `0` via SQLite CLI query.
- [ ] Constitution articles confirmed with zero duplicate entries.
- [ ] `.env` template configured with clean placeholder `GEMINI_API_KEY=YOUR_GEMINI_API_KEY`.

Next episode: Spawning our first autonomous municipal agent, the Grid Engineer!