---
title: "Installation"
slug: "installation"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "First Steps", slug: "first-steps", topic_slug: "fastapi" }
  - { title: "Dockerfile Basics", slug: "dockerfile-basics", topic_slug: "docker" }
  - { title: "Type Hints", slug: "type-hints", topic_slug: "python" }
---
Set up an isolated virtual environment and install FastAPI with standard CLI and Uvicorn production extras.

## 1. Create a Virtual Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

## 2. Install FastAPI & Dependencies

```bash
pip install "fastapi[standard]" pydantic-settings asyncpg
```

| Package | Purpose | Recommended Version |
| --- | --- | --- |
| `fastapi[standard]` | Core framework, Uvicorn server, CLI | `>= 0.115.0` |
| `pydantic-settings` | Typed `.env` configuration loader | `>= 2.6.0` |
| `asyncpg` | High-speed async PostgreSQL driver | `>= 0.30.0` |
| `httpx` | Async client for integration tests | `>= 0.28.0` |

> [!NOTE]
> Use `uv pip install "fastapi[standard]"` for significantly faster lockfile resolution inside Docker CI builds.
