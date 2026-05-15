# AGENTS.md

## Cursor Cloud specific instructions

### Overview

DoAi.Me is a multi-service Android device farm orchestration system. See `README.md` for architecture and `RUN_LOCAL.md` for the local dev guide.

### Services

| Service | Path | Runtime | Dev command | Port |
|---|---|---|---|---|
| Cloud Gateway | `services/cloud-gateway` | Python 3.11+ / FastAPI | `python main.py` | 8000 |
| Backend API | `services/api` | Python 3.11+ / FastAPI | `python -m uvicorn api.main:app` | 8001 |
| Local Gateway | `local/gateway` | Node.js 18+ / Express | `npm start` | 3100 |
| Admin Dashboard | `apps/web` | Next.js 15 | `npm run dev` | 3000 |
| Device Dashboard | `apps/dashboard` | Vite + React | `npm run dev` | 5173 |

### Running without external services

- **Cloud Gateway** works without Supabase (mock mode). Leave `SUPABASE_URL` empty in `services/cloud-gateway/.env` and set `VERIFY_SIGNATURE=false`.
- **Local Gateway** works without physical devices when `MOCK_DEVICES=true` is set in `local/gateway/.env`.
- The gateway connects to cloud-gateway at `ws://localhost:8000/ws/node` by default for local dev.

### Lint and test

- **Python lint:** `ruff check .` and `black --check .` (or `./scripts/lint.sh --check`). Config in `pyproject.toml`.
- **Python tests:** `pytest tests/` (or `./scripts/test.sh --quick`). Unit tests in `tests/unit/` need no DB; integration/e2e tests require Supabase.
- **Node lint (dashboard):** `npm run lint -w apps/dashboard`
- **Node lint (web):** `npm run lint -w apps/web`
- **Node tests (web):** `npm run test -w apps/web` (vitest)

### Package management

- **Python:** `pip install -e ".[dev]"` from workspace root (or per-service `pip install -r requirements.txt`).
- **Node:** `npm install` from workspace root (npm workspaces). Lock file is `package-lock.json`.
- Pre-commit hooks are configured in `.pre-commit-config.yaml` (ruff, black, yaml/json checks).

### Environment variables

- Copy `env.example` → `.env` at repo root and in each service directory.
- For cloud-gateway: `services/cloud-gateway/env.example` → `.env`.
- For local gateway: `local/gateway/env.example` → `.env`.
- Supabase credentials (`SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`) are needed for integration tests and full functionality but not for basic local dev (mock mode).

### Egress requirements

Package installation requires access to `pypi.org`, `files.pythonhosted.org`, and `registry.npmjs.org`. These must be in the network allowlist for the Cloud Agent environment.
