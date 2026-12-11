# InstaCLI — Terminal Instagram Client

> A distraction-free, terminal-based Instagram experience: a Textual TUI plus an optional FastAPI backend, with pluggable AI providers and a mock data source.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue?style=flat&logo=python" alt="Python" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="License" />
  <img src="https://img.shields.io/badge/TUI-Textual-5e5ce6?style=flat" alt="Textual" />
  <img src="https://img.shields.io/badge/API-FastAPI-009688?style=flat" alt="FastAPI" />
</p>

---

## Overview

InstaCLI re-renders Instagram as a keyboard-driven terminal app. Two front ends share one
service layer:

- **TUI** — a Textual app with Feed / Profile / Compose / Search / Notifications / Settings tabs.
- **Backend** — a FastAPI server exposing the same operations as REST plus a WebSocket.

Instagram access is abstracted behind an `InstagramClient` protocol. The shipped
implementation is `MockInstagramClient`, so the app runs out of the box with **no Instagram
credentials and no network calls**. A real client can be dropped in behind the same protocol.

## Features

| Feature | Description |
|:--------|:------------|
| **Textual TUI** | Tabbed panes with bindings: `f` feed, `p` profile, `c` compose, `s` search, `n` notifications, `t` settings, `q` quit |
| **FastAPI backend** | `/feed`, `/posts/{id}`, `/profile`, `/search`, `/notifications`, `/compose`, plus a WebSocket |
| **Pluggable AI** | Provider factory for OpenAI, Anthropic and Ollama (`none` by default) |
| **Mock data source** | `MockInstagramClient` — deterministic sample content, zero credentials |
| **Async SQLAlchemy** | `sqlite+aiosqlite` by default; PostgreSQL via the `postgres` extra |
| **Optional API key** | `INSTACLI_API_KEY` guards backend requests when set |

## Requirements

- Python 3.11+ (declared in `pyproject.toml`; verified on CPython 3.12)
- A terminal that supports Textual (any modern terminal)

## Installation

```bash
git clone https://github.com/alizafarbati/insta-CLI.git
cd insta-CLI
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
source .venv/bin/activate

pip install -e .
```

Optional extras:

```bash
pip install -e ".[openai]"      # OpenAI provider
pip install -e ".[anthropic]"   # Anthropic provider
pip install -e ".[ollama]"      # Ollama provider
pip install -e ".[postgres]"    # asyncpg driver
```

## Quick Start

```bash
# Launch the TUI
instacli

# Launch the FastAPI backend instead
instacli --backend
# → http://127.0.0.1:8000  (override with INSTACLI_API_HOST / INSTACLI_API_PORT)
```

Bindings inside the TUI: `f` `p` `c` `s` `n` `t` switch tabs, `q` quits.

Backend endpoints:

| Method | Path | Purpose |
|:-------|:-----|:--------|
| GET | `/feed?cursor=0` | Paginated feed |
| GET | `/posts/{post_id}` | Single post |
| GET | `/profile` | Profile summary |
| POST | `/search` | Search posts (`{"query": "..."}`) |
| GET | `/notifications` | Notification list |
| POST | `/compose` | Create a post (`{"caption": "...", "media_url": "..."}`) |

## Configuration

All configuration is environment-driven (`AppConfig.from_env()`; a `.env` file is loaded
automatically).

| Variable | Default | Purpose |
|:---------|:--------|:--------|
| `INSTACLI_DATABASE_URL` | `sqlite+aiosqlite:///./instacli.db` | SQLAlchemy async URL |
| `INSTACLI_AI_PROVIDER` | `none` | `none` \| `openai` \| `anthropic` \| `ollama` |
| `INSTACLI_INSTAGRAM_MODE` | `mock` | Data source selection |
| `INSTACLI_THEME` | `dark` | TUI theme |
| `INSTACLI_API_HOST` | `127.0.0.1` | Backend bind address |
| `INSTACLI_API_PORT` | `8000` | Backend port |
| `INSTACLI_API_KEY` | *(unset)* | When set, required on backend requests |
| `OPENAI_API_KEY` | *(unset)* | Read by the OpenAI provider |
| `ANTHROPIC_API_KEY` | *(unset)* | Read by the Anthropic provider |
| `OLLAMA_HOST` | `http://localhost:11434` | Read by the Ollama provider |

Default behaviour is deliberately inert: `INSTACLI_INSTAGRAM_MODE=mock` and
`INSTACLI_AI_PROVIDER=none` mean **no Instagram login and no LLM calls** unless you opt in.

## Architecture

```
instacli/
├── main.py              argparse entry → TUI or backend
├── config.py            AppConfig.from_env()
├── cli.py               Textual App: AppState, panes, bindings
├── ai/                  base.py (protocol) · factory.py · providers.py
├── instagram/client.py  InstagramClient protocol + MockInstagramClient
├── services/            insta_service.py — single orchestration layer
├── data/                models.py (SQLAlchemy) · database.py (async engine/session)
└── backend/             app.py (FastAPI factory) · routes.py · websocket.py
```

The TUI and the API are thin shells over `InstaService`, which depends only on the
`InstagramClient` and `AIProvider` protocols. Swapping either implementation is a config
change, not a code change.

## Project Structure

```
insta-CLI/
├── pyproject.toml         # packaging, deps, optional extras, console script
├── src/instacli/          # package (src layout)
│   ├── cli.py  main.py  config.py
│   ├── ai/  backend/  data/  instagram/  services/
│   └── py.typed
├── SECURITY.md · LICENSE
├── .github/workflows/cross-platform-ci.yml
└── README.md
```

## Verification

On CPython 3.12 with the pinned dependency set:

- `pip install -e .` builds and installs `instacli-0.1.0` (and pulls `greenlet` via `sqlalchemy[asyncio]`)
- `instacli --help` prints usage and exits cleanly
- all subpackages import (`instacli.cli`, `instacli.backend.*`, `instacli.data.*`, `instacli.ai.*`, `instacli.instagram`, `instacli.services`)
- `build_app()` returns a FastAPI app and every route answers, driven through `TestClient`:

| Request | Result |
|:--------|:-------|
| `GET /api/feed` | `200`, 5 mock posts |
| `GET /api/profile` | `200` |
| `POST /api/search` | `200`, 3 results |
| `GET /api/notifications` | `200` |
| `POST /api/compose` (empty caption) | `422` |
| `POST /api/compose` (valid) | `200` |
| `GET /api/feed` with no `X-API-Key` | `401` |

The interactive TUI is not driven by an automated test suite; there is no `tests/` directory
in this repository.

## Troubleshooting

| Symptom | Cause / Fix |
|:--------|:------------|
| `ImportError: SQLAlchemy asyncio requires greenlet` | The dependency is `sqlalchemy[asyncio]`, not bare `sqlalchemy`. Reinstall: `pip install -e .` |
| `No module named instacli` | Run from an activated venv after `pip install -e .` |
| TUI renders at the wrong size | Resize the terminal; Textual reflows on resize |
| `INSTACLI_API_KEY` rejects requests | Send the same value in the `X-API-Key` header, or unset the variable |
| Backend returns `500 API key not configured` | `INSTACLI_API_KEY` is unset — the auth dependency treats that as a misconfiguration. Set the variable and send `X-API-Key`, or run without the backend |
| `Address already in use` on `--backend` | Change `INSTACLI_API_PORT` or stop the process holding port 8000 |
| Empty feed | The default mode is `mock`; it returns sample data, not your real account |

## Security

See [SECURITY.md](SECURITY.md). The default configuration performs **no** Instagram
authentication and makes **no** outbound social-media requests. Any real client you add is
your responsibility to secure; backend traffic is plain HTTP unless you front it with TLS.

## License

MIT — see [LICENSE](LICENSE).

---

*Instagram in your terminal.*
