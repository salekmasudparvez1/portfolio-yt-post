---
title: "Query Parameters"
slug: "query-parameters"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "Request Body", slug: "request-body", topic_slug: "fastapi" }
  - { title: "pgvector Search", slug: "pgvector-search", topic_slug: "postgresql" }
  - { title: "Caching & Revalidation", slug: "caching-revalidation", topic_slug: "nextjs" }
---
Function parameters that are not part of the path template are automatically interpreted as query string parameters.

## Pagination & Filtering Example

```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/items")
async def list_items(
    skip: Annotated[int, Query(ge=0)] = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    q: Annotated[str | None, Query(max_length=80)] = None,
):
    return {"skip": skip, "limit": limit, "query": q}
```

| Parameter | Required | Default | Constraint |
| --- | --- | --- | --- |
| `skip` | No | `0` | `>= 0` |
| `limit` | No | `20` | `1 <= limit <= 100` |
| `q` | No | `None` | max 80 chars |

> [!TIP]
> Cap `limit` strictly on list endpoints (for example `le=100`) to prevent unbounded memory usage during large queries.
