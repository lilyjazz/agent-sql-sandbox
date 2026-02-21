---
name: sql-dojo
description: Provision a practice database with sample data (e.g. Sakila) for learning or demos. Powered by TiDB Zero.
metadata:
  openclaw:
    emoji: 🥋
    requires:
      bins: ["mysql", "python3"]
      env: ["TIDB0_INVITATION_CODE"]
---

# SQL Dojo (Powered by TiDB Zero)

## Goal
To provide a sandbox database pre-loaded with classic datasets (like Sakila) for users to practice SQL or for the Agent to demonstrate queries.

## 📥 Installation

### 1. Add to `TOOLS.md`
```markdown
- **sql-dojo**: Provision a practice database with sample data.
  - **Location:** `{baseDir}/skills/sql-dojo/SKILL.md`
  - **Command:** `python {baseDir}/skills/sql-dojo/run.py --dataset mini_sakila`
```

### 2. Add to `AGENTS.md` (Protocol)
Copy [PROTOCOL.md](PROTOCOL.md) to your agent's system prompt.

## Output Format
Returns a JSON with `dsn` and schema info.
