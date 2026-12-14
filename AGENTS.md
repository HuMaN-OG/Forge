# Collaboration Guide (`AGENTS.md`)

Shared engineering rules for **FORGE AI** (`https://github.com/HuMaN-OG/Forge`).

## Coordination Rules
- Check `origin/main` before modifying code. Preserve local uncommitted edits or work inside isolated branches/worktrees (`git worktree`).
- Never relax `FORGE_AUTOMATION_TOKEN` runtime validation (`automation/src/config.py`) or `securityGate.js` shell-execution blocks.
- Keep tests isolated from developer SQLite databases (`SQLITE_DB_PATH` in `os.tmpdir()`) and avoid hardcoded loopback ports in automated test suites (`port 0`).
- Document individual contributor roles accurately (Bhuvan Batra — Backend & AI Lead; Priyanshu — Python Automation Lead; Vansh — Frontend Lead).
