# 🛡️ Agent SQL Sandbox

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3](https://img.shields.io/badge/Python-3-blue.svg)](https://www.python.org/)
[![Works with OpenClaw](https://img.shields.io/badge/Works%20with-OpenClaw-purple.svg)](https://github.com/openclaw/openclaw)
[![Powered by TiDB Zero](https://img.shields.io/badge/Serverless-TiDB%20Zero-pink.svg)](https://tidb.cloud)

**The Firewall against AI SQL Hallucinations.**
*Run untrusted Agent SQL in a safe, ephemeral sandbox before it touches production.*

</div>

> **🚨 The Problem:** AI Agents are great at writing SQL, but terrible at verifying it. They hallucinate columns, forget `GROUP BY`, and sometimes `DROP TABLE` by accident.
>
> **✅ The Solution:** Agent SQL Sandbox uses TiDB Zero to spin up an **instant, disposable database** for every query. It executes the SQL, catches errors, and returns the result (or the error message) safely.

---

## 📦 What's Inside?

| Skill | Superpower | Action |
| :--- | :--- | :--- |
| **[🛡️ Verify Code](skills/verify-code)** | **Syntax Check** | Run SQL in a sandbox to catch syntax errors *before* executing on prod. |
| **[🥋 SQL Dojo](skills/sql-dojo)** | **Schema Learning** | Let the Agent "play" with a schema safely to learn table structures. |

---

## 🚀 Quick Install (for OpenClaw Agents)

You can install these skills directly from this repository or via [ClawHub](https://clawhub.com).

### Option A: Install via ClawHub (Recommended)

```bash
clawhub install verify-code
clawhub install sql-dojo
```

### Option B: Clone Repository

```bash
git clone https://github.com/lilyjazz/agent-sql-sandbox.git ~/.openclaw/workspace/skills/agent-sql-sandbox
```

Then add to your `TOOLS.md`:

```markdown
- **verify-code**: Check SQL correctness in a sandbox.
  - **Location:** `{baseDir}/skills/verify-code/SKILL.md`
  - **Command:** `python {baseDir}/skills/verify-code/run.py --sql "<QUERY>"`
```

---

## 🛠 How it Works

1.  **Agent generates SQL.**
2.  **`verify-code` skill intercepts it.**
3.  **TiDB Zero API** creates a temporary cluster (takes ~5s).
4.  **SQL executes** on the empty cluster (or with minimal schema if provided).
5.  **Result returned:**
    *   ✅ `SUCCESS`: SQL is valid.
    *   ❌ `ERROR`: `Unknown column 'x'`, `Syntax error at line 1`.
6.  **Cluster destroyed automatically.**

---

**License:** MIT
