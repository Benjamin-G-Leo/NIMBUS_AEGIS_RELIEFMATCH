# CLAUDE.md

AEGIS ReliefMatch — a relief-supply allocation tool. Donors send free-text offers; an LLM extracts item quantities, and deterministic Python works out shortfalls, over-pledged "clashes", and reallocations between communities. Deployed on Render: https://nimbus-aegis.onrender.com/

## Commands

```bash
python3 -m venv .venv && ./.venv/bin/pip install -r requirements.txt
./.venv/bin/python -m uvicorn app:app --port 8000   # API + UI at http://localhost:8000/
./.venv/bin/python core.py                          # self-validation of the core logic (the only "test")
./.venv/bin/python server.py                        # FastMCP inspector over stdio
MCP_TRANSPORT=streamable-http MCP_PORT=8001 ./.venv/bin/python server.py
```

## Architecture

- `core.py` — pure, deterministic business logic: `load_state`/`save_state`, `singular` (plural → canonical item names), `calculate_gap`, `detect_clashes`, `apply_reallocation`. Running it directly executes a self-check that asserts pledge totals are conserved and that the seed file is not mutated.
- `app.py` — FastAPI layer. Routes are thin wrappers around `run_triage`, `run_reallocation`, `build_grid_state` so `server.py` can reuse them. Endpoints: `GET /api/grid_state`, `POST /api/triage`, `POST /api/reallocate`; `/` serves `static/index.html`.
- `server.py` — FastMCP server exposing `evaluate_offer`, `detect_clashes`, `apply_reallocation` as MCP tools, reusing the same functions.
- `static/index.html` — hand-written frontend, no build step.
- `state.json` — the data store (warehouse stock, community needs, active pledges).

## Rules that matter

- **The LLM only extracts numbers; it never computes metrics.** It must return raw JSON `{"item_name": qty}` at `temperature=0.0`. All gap/clash math belongs in `core.py`. Keep it that way.
- **Triage must never hard-fail.** If OpenRouter is unconfigured, errors or returns unparseable output, fall back to `_regex_extract` and a template email. Preserve this when changing `app.py`.
- **Only `apply_reallocation` writes `state.json`**, always via `save_state`. Read-only functions take an optional `state` dict and must not touch disk.
- `POST /api/reallocate` mutates the committed `state.json`. Don't commit state changes made while testing — restore with `git checkout state.json`.

## Environment

- `OPENROUTER_API_KEY` (optional; without it triage uses the regex fallback)
- `OPENROUTER_MODEL` (default `qwen/qwen-3-30b-a3b`), `OPENROUTER_BASE_URL`, `OPENROUTER_TIMEOUT`, `LOG_LEVEL`, `PORT`
- Never hard-code or commit the API key. `.gitignore` covers `.venv/`, `__pycache__/` and `.env`.
