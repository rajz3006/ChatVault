# ChatVault — Setup Guide

## Prerequisites

- **Python 3.10–3.12** — use `python3.12` specifically if multiple versions are installed. Python 3.14 is **not** compatible with `chromadb`.
- **Node.js 18+** and npm — required to build the React frontend.
- **Ollama** (optional) — required for local RAG chat unless you provide an `ANTHROPIC_API_KEY`. Install from https://ollama.com and pull a model, e.g. `ollama pull llama3.2:3b`.

## Quick Start

```bash
./run.sh
```

This single script handles everything: creates a virtualenv, installs Python and frontend dependencies, builds the frontend, ingests any new export data under `data/`, generates embeddings, and launches the server at http://localhost:8000.

Use `./run.sh --reset` to wipe the database, vector store, and config for a clean first-run experience (triggers the setup wizard).

## What `run.sh` Does, Step by Step

1. **Python detection** — picks the first available interpreter from `python3.12`, `python3.11`, `python3.10`, `python3` that satisfies `>=3.10`.
2. **Virtualenv** — creates `.venv/` if missing, activates it.
3. **Python dependencies** — `pip install -r requirements.txt` then `pip install -e .`, gated by a `.venv/.deps_installed` marker (only reinstalls when `requirements.txt` is newer than the marker).
4. **Frontend** — `npm install` + `npm run build` in `frontend/`, gated similarly by file mtimes.
5. **Data ingestion** — if `chatvault.db` exists and files under `data/` are newer than it, runs `python -m chatvault.ingest --append` then `python -m chatvault.embeddings`.
6. **Embedding model prefetch** — downloads `sentence-transformers/all-MiniLM-L6-v2` once so the UI doesn't hang on first load.
7. **Launch** — starts `uvicorn chatvault.api:app` on `localhost:8000`, which also serves the built frontend from `frontend/dist/`.

## Manual Setup (equivalent steps)

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .

cd frontend && npm install && npm run build && cd ..

python -m chatvault.ingest       # ingest data/ into chatvault.db
python -m chatvault.embeddings   # generate ChromaDB vectors

uvicorn chatvault.api:app --host localhost --port 8000
```

## Servers

| Service | Port | Purpose |
|---|---|---|
| ChatVault (FastAPI + built React UI) | `8000` | Main app — http://localhost:8000 |
| Ollama | `11434` | Local LLM backend for RAG chat (`ollama serve`) |

If neither Ollama is running nor `ANTHROPIC_API_KEY` is set, ingestion/search/browse still work but RAG chat will not.

## Data Directory Structure

`chatvault/ingest.py` scans `data/` and each of its immediate subdirectories, running every registered connector's `detect()` against them. Place a Claude export (or any future connector's export) in its own subfolder under `data/`, e.g. `data/<export-name>/`.

The **Claude connector** (`chatvault/connectors/claude.py`) expects, inside that export folder:

```
data/<export-name>/
├── conversations.json      # required — array of conversation objects
├── users.json               # optional — array with account/user info
├── projects.json            # optional — legacy: array of all projects in one file
│   OR
├── projects/                 # optional — newer format: one JSON file per project
│   ├── <project-uuid-1>.json
│   ├── <project-uuid-2>.json
│   └── ...
└── memories.json            # optional — array of memory objects
```

Detection (`detect()`) requires `conversations.json` to be a non-empty JSON array whose first element has a `chat_messages` key.

**`conversations.json`** — each entry:
- `uuid`, `name`, `summary`, `created_at`, `updated_at`
- `account` — `{"uuid": ...}`
- `project` — optional link to a project `uuid` (rarely populated in real exports)
- `chat_messages` — array of message objects, each with `uuid`, `sender` (`"human"` or `"assistant"`; anything else is skipped), `created_at`, `content` (list of blocks: `text`, `code`, `image`), optional `attachments`/`files`

**`projects.json`** (legacy) or **`projects/*.json`** (current) — each project object:
- `uuid`, `name`, `description`, `is_private`, `is_starter_project`, `prompt_template`, `created_at`, `updated_at`
- `creator` — `{"uuid": ..., "full_name": ...}`
- `docs` — array of project knowledge files: `{"uuid", "filename", "content", "created_at"}`

The connector accepts either the single-file or the per-file `projects/` layout automatically — no configuration needed.

**`users.json`** — array of `{"uuid", "full_name", "email_address", "verified_phone_number"}`.

**`memories.json`** — array of `{"uuid", "content"}` (Claude's saved-memory feature). Optional; omit if not present in your export.

## Environment Variables (`.env`)

```
ANTHROPIC_API_KEY=       # optional — enables the Claude API LLM backend
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3
```

`run.sh` additionally exports these at launch to avoid network stalls when running fully offline:
```
CHROMA_TELEMETRY=False
HF_HUB_OFFLINE=1
TRANSFORMERS_OFFLINE=1
```

## Troubleshooting

- **Server process starts but never binds to port 8000 (hangs indefinitely, 0% CPU)**: usually a corrupted `numpy` install in `.venv` left over from an interrupted `pip` upgrade — look for stray `~<pkgname>` / `~<pkgname>-<version>.dist-info` directories under `.venv/lib/python3.12/site-packages/`. Fix:
  ```bash
  rm -rf .venv/lib/python3.12/site-packages/~numpy*
  pip install --force-reinstall --no-deps numpy
  ```
- **First launch or first embedding run is slow (a minute or more)**: expected — `sentence-transformers` / `torch` are large and get imported and loaded into memory on first use. This is worse under low system memory (heavy swapping). Subsequent runs are fast because the OS file cache and `.venv/.deps_installed` / build markers are warm. It's not stuck as long as you eventually see `Uvicorn running on http://localhost:8000` or `[embeddings] Done.` in the log.
- **`chromadb` import errors**: confirm you're on Python 3.10–3.12, not 3.14 (`python3.12 --version`).
- **Duplicate/stale data**: `data/` may accumulate backup export folders over time (e.g. old exports kept for reference). Since ingestion scans *every* subdirectory of `data/`, either remove old export folders you don't want merged in, or run `python -m chatvault.ingest data/<specific-export-folder>` to target one folder explicitly.

## Dependencies Reference

Python (`requirements.txt` / `pyproject.toml`, kept in sync):
- `fastapi`, `uvicorn` — API server
- `python-multipart` — required by FastAPI for form/file upload parsing
- `httpx` — HTTP client
- `chromadb` — vector store
- `sentence-transformers` — embedding model (`all-MiniLM-L6-v2`)
- `anthropic` — Claude API LLM backend
- `requests` — general HTTP
- `pyyaml` — config file parsing

Frontend (`frontend/package.json`):
- `react`, `react-dom`, `react-markdown` — UI
- `vite`, `typescript`, `@vitejs/plugin-react` — build tooling

Dev-only (`pyproject.toml` `[project.optional-dependencies].dev`):
- `pytest`, `pytest-cov`, `ruff`, `mypy`
