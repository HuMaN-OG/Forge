# Task Board

| Task ID | Title | Responsible Agent | Branch | Status | Acceptance Criteria |
| --- | --- | --- | --- | --- | --- |
| `FG-01` | Windows local launcher, viva smoke, UUID task IDs & desktop app normalization | Codex / Owner | `main` | Completed | Verified on `main` (`ef58673`) |
| `FG-02` | Fix test isolation (`SQLITE_DB_PATH` in tmpdir), fix `EADDRINUSE` in `test-api.js` (ephemeral port 0), inject isolated test `FORGE_AUTOMATION_TOKEN` in `test_automation_service.py`, add `npm test` to CI, add `AGENTS.md` | Antigravity | `fix/isolated-tests-and-ci` | In Progress | `node tests/test-unit.js`, `npm test`, and `pytest automation/tests/test_automation_service.py` pass cleanly |
