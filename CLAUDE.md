# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Natural Language SQL Interface — a full-stack web app that converts natural language queries to SQL using AI (OpenAI/Anthropic). Users upload CSV/JSON files, ask questions in plain English, and get SQL + tabular results. Also includes an AI Developer Workflow (ADW) system for automated GitHub issue-to-PR pipelines.

## Tech Stack

- **Frontend:** Vite + TypeScript (vanilla, no framework) — `app/client/`
- **Backend:** FastAPI + Python 3.10+ — `app/server/`
- **Database:** SQLite (in-memory, file-based per session)
- **Package Managers:** npm (frontend), uv/Astral (backend)
- **AI:** OpenAI and Anthropic SDKs for LLM calls

## Common Commands

### Setup
```bash
# Backend dependencies
cd app/server && uv sync --all-extras

# Frontend dependencies
cd app/client && npm install
```

### Running the App
```bash
# Both services (backend :8000, frontend :5173)
./scripts/start.sh

# Or manually:
cd app/server && uv run python server.py
cd app/client && npm run dev
```

### Testing
```bash
# All backend tests
cd app/server && uv run pytest

# Single test file
cd app/server && uv run pytest tests/test_sql_injection.py -v

# Single test function
cd app/server && uv run pytest tests/test_sql_injection.py::TestClassName::test_name -v
```

### Build
```bash
cd app/client && npm run build    # tsc && vite build
```

### ADW (AI Developer Workflows)
```bash
uv run adws/adw_plan_build.py <issue_number>   # Process a GitHub issue
uv run adws/trigger_cron.py                     # Poll for new issues
uv run adws/trigger_webhook.py                  # Webhook server (port 8001)
```

## Architecture

### Backend (`app/server/`)

- `server.py` — FastAPI app, route definitions, CORS, SQLite connection management
- `main.py` — Entry point
- `core/sql_security.py` — SQL injection prevention (identifier validation, safe query execution, escaping). All DB operations must go through this module.
- `core/sql_processor.py` — Generates SQL from natural language via LLM
- `core/llm_processor.py` — LLM provider abstraction (OpenAI/Anthropic)
- `core/file_processor.py` — CSV/JSON parsing into SQLite tables
- `core/insights.py` — Data insights generation
- `core/data_models.py` — Pydantic request/response models

### Frontend (`app/client/`)

Vanilla TypeScript SPA. Vite dev server proxies `/api` requests to the backend at `localhost:8000` (configured in `vite.config.ts`).

### ADW System (`adws/`)

Automated development pipeline: GitHub issue → classify (chore/bug/feature) → plan → implement → PR.

- `adw_plan_build.py` — Main orchestrator
- `agent.py` — Claude Code CLI integration (programmatic mode)
- `github.py` — GitHub API via `gh` CLI
- `data_types.py` — Pydantic models for ADW

### Custom Claude Commands (`.claude/commands/`)

- `/feature` — Creates a feature plan in `specs/*.md`
- `/bug` — Creates a bug fix plan in `specs/*.md`
- `/implement` — Implements a plan from a spec file
- `/commit` — Generates conventional commit messages

## Key Conventions

- **SQL security:** Never concatenate user input into SQL. Use `sql_security.execute_query_safely()` and `sql_security.validate_identifier()` for all DB operations. Use `allow_ddl=True` explicitly for DDL.
- **Dependencies:** Use `uv add <package>` for Python, `npm install <package>` for frontend.
- **Plans before code:** Feature and bug work follows a plan-first workflow — specs go in `specs/*.md` using the templates in `.claude/commands/feature.md` and `.claude/commands/bug.md`.
- **Commit format:** `<agent_name>: <type>: <message>` — present tense, 50 chars max, no trailing period.
- **No decorators** in bug fixes — keep changes minimal and surgical.
- **Environment:** API keys live in `.env` files (see `.env.sample` at root and `app/server/.env.sample`). Never commit `.env` files.

## API Endpoints

- `POST /api/upload` — Upload CSV/JSON file
- `POST /api/query` — Natural language → SQL → results
- `GET /api/schema` — Current database schema
- `POST /api/insights` — Column-level data insights
- `GET /api/health` — Health check
