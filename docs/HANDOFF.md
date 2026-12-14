# Agent Handoff — FORGE AI

**Agent:** Google Antigravity  
**Branch:** `fix/isolated-tests-and-ci` (created via isolated `git worktree` from `origin/main` `ef58673`)  
**Date:** 2026-12-15  

## Summary of Changes
- Fixed `automation/tests/test_automation_service.py` failing at pytest collection time due to `FORGE_AUTOMATION_TOKEN` requirement in `src/config.py` and isolated `WORKSPACE_DIR` to a temp directory.
- Fixed `backend/tests/test-api.js` crashing with `EADDRINUSE` when local port `8000` or `3099` is busy; replaced with OS-assigned ephemeral ports (`0`), verified `X-FORGE-TOKEN` checking in the mock automation server, and isolated `SQLITE_DB_PATH` in `os.tmpdir()`.
- Isolated `SQLITE_DB_PATH` in `backend/tests/test-unit.js` so test runs never append test rows into `backend/data/forge.db`.
- Updated `.github/workflows/ci.yml` to run `npm test` (`test-api.js`) alongside unit tests and build validation.
- Added `AGENTS.md`, `docs/PROJECT_STATUS.md`, `docs/TASK_BOARD.md`.

## Note on Local Main Working Tree
- Preserved an existing uncommitted local modification on `main` (`backend/src/services/ollamaService.js`: `...(format ? { format } : {})` and `think: false`) untouched. Review and commit/discard that change separately on the main checkout when testing against local Ollama (`qwen3:4b`).
