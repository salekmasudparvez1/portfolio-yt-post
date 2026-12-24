---
title: "Path Parameters"
slug: "path-parameters"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "Query Parameters", slug: "query-parameters", topic_slug: "fastapi" }
  - { title: "Request Body", slug: "request-body", topic_slug: "fastapi" }
  - { title: "Route Handlers", slug: "route-handlers", topic_slug: "nextjs" }
---
You can declare path parameters with standard Python format syntax and enforce strong validation via type annotations and `Annotated`.

## Typed Path Parameters

```python
from typing import Annotated
from fastapi import FastAPI, Path

app = FastAPI()

@app.get("/projects/{project_id}")
async def get_project(
    project_id: Annotated[int, Path(title="Numeric project identifier", ge=1, le=100000)]
):
    return {"project_id": project_id, "verified": True}
```

## Route Ordering Matters

Declare static routes **before** dynamic catch-all routes so FastAPI matches the specific path first:

```python
@app.get("/users/me")
async def read_current_user():
    return {"user_id": "current"}

@app.get("/users/{user_id}")
async def read_user(user_id: str):
    return {"user_id": user_id}
```

## Validation Decision Flow

```mermaid
Incoming /projects/{id} -> Is Integer? -> Check ge=1 & le=100000 -> Execute Handler -> 200 OK
```

<div class="doc-card">
  <h4>Predefined Enum Paths</h4>
  <p>Subclass <code>str</code> and <code>Enum</code> to restrict path values to known model names like <code>cnn</code>, <code>lstm</code>, or <code>yolo</code>. FastAPI documents valid options automatically inside OpenAPI.</p>
</div>
