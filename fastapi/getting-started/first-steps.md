---
title: "First Steps"
slug: "first-steps"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "Path Parameters", slug: "path-parameters", topic_slug: "fastapi" }
  - { title: "Query Parameters", slug: "query-parameters", topic_slug: "fastapi" }
  - { title: "Server Components", slug: "server-components", topic_slug: "nextjs" }
---
Create your first FastAPI application inside `main.py` and run it with hot reload.

## Minimal Application

```python
from fastapi import FastAPI

app = FastAPI(
    title="Parvez Portfolio API",
    version="1.0.0",
)

@app.get("/health")
async def health_check() -> dict[str, str]:
    return {"status": "ok", "service": "inference-api"}

@app.get("/")
async def read_root() -> dict[str, str]:
    return {"message": "Hello from FastAPI"}
```

## Start the Development Server

```bash
fastapi dev main.py
```

Open `http://127.0.0.1:8000/docs` in your browser to inspect the generated Swagger UI schema immediately.

> [!IMPORTANT]
> Always return explicit typed response models in production so accidental internal database fields never leak in JSON payloads.
