<div align="center">

# AEGIS ReliefMatch

**Turns free-text donation offers into a clear plan:<br>what's needed, what's over-pledged, and where to send it instead.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-3_tools-5B6CF9)
![LLM](https://img.shields.io/badge/LLM-Qwen_via_OpenRouter-8B5CF6)
![Render](https://img.shields.io/badge/Hosted_on-Render-000000?logo=render&logoColor=white)

[**Live demo**](https://nimbus-aegis.onrender.com/) · [**What it does**](#what-it-does) · [**How it works**](#how-it-works) · [**Quick start**](#quick-start) · [**API**](#api-and-mcp-tools)

<a href="https://nimbus-aegis.onrender.com/"><img src="docs/screenshots/console.jpg" width="820" alt="The triage console: a table of item gaps, and a warning that notebooks for Riverside are over-pledged by 50"></a>

</div>

---

## The problem

After a disaster, offers of help arrive as messages: *"Our team can donate 200 notebooks and 50 jackets."* Someone has to
read each one, check it against stock and needs, and reply. Without the full picture, three teams send notebooks to the
same town while the next town gets none.

## What it does

1. **Reads the offer.** Paste a message, and it picks out the items and quantities.
2. **Shows the gaps.** For each item: what's needed, pledged and in stock, and what's still missing.
3. **Catches clashes.** It flags communities that have been promised more than they need, and suggests where the extra
   should go.
4. **Reroutes the extra.** Move part of a pledge to another community, with the total kept the same.
5. **Drafts the reply** to the donor, for you to review and send. It never sends email itself.

## How it works

```mermaid
flowchart LR
  O["Donor's message"] --> T["Triage"]
  T -->|"extract quantities"| L["LLM"]
  T -.->|"if the LLM is unavailable"| R["Text rules"]
  L --> C["Core logic<br/>gaps, clashes, moves"]
  R --> C
  C <--> S[("state.json")]
  C --> UI["Web console"]
  C --> M["MCP tools"]
```

- **AI reads, code calculates.** The model only extracts quantities. Every gap, clash and move is worked out by plain,
  predictable Python in [`core.py`](core.py).
- **It keeps working without AI.** With no API key, or if a call fails, simple text rules take over.
- **One set of rules.** The web console and the MCP tools share the same logic, so they agree.

## Quick start

```bash
git clone https://github.com/Benjamin-G-Leo/NIMBUS_AEGIS_RELIEFMATCH.git
cd NIMBUS_AEGIS_RELIEFMATCH
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
./.venv/bin/python -m uvicorn app:app --port 8000
```

Open http://localhost:8000. To use the LLM, set these before you start it:

| Variable | Purpose |
|---|---|
| `OPENROUTER_API_KEY` | Your [OpenRouter](https://openrouter.ai) key. Optional. |
| `OPENROUTER_MODEL` | A different model. The default is `qwen/qwen-3-30b-a3b`. |

**Check the core logic:** `./.venv/bin/python core.py` runs a self-test on a temporary copy of the data.

## API and MCP tools

| Endpoint | What it does | MCP tool |
|---|---|---|
| `GET /api/grid_state` | Current needs, pledges, stock and clashes | `detect_clashes` (clashes only) |
| `POST /api/triage` | Read an offer and draft a reply | `evaluate_offer` |
| `POST /api/reallocate` | Move part of a pledge to another community | `apply_reallocation` |

```bash
./.venv/bin/python server.py                                                 # MCP over stdio
MCP_TRANSPORT=streamable-http MCP_PORT=8001 ./.venv/bin/python server.py     # MCP over HTTP
```

## Explore the code

| File | What's there |
|---|---|
| [`core.py`](core.py) | Gaps, clashes and reallocations |
| [`app.py`](app.py) | The API, LLM extraction and reply drafts |
| [`server.py`](server.py) | The MCP server |
| [`static/index.html`](static/index.html) | The web console |
| [`state.json`](state.json) | Sample stock, needs and pledges |

**Good to know:** this is a prototype with sample data. Reallocating rewrites `state.json`, so run
`git checkout state.json` to reset it.

## Team

A team project. See the [contributors](https://github.com/Benjamin-G-Leo/NIMBUS_AEGIS_RELIEFMATCH/graphs/contributors).
