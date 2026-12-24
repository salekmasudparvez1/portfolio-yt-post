---
title: "Async & Await"
slug: "async-await"
topic: "python"
updated_at: "2026-12-24T11:15:00Z"
suggested_topics:
  - { title: "Async ML Serving", slug: "async-ml-serving", topic_slug: "fastapi" }
  - { title: "Dependency Injection", slug: "dependency-injection", topic_slug: "fastapi" }
---
Use `asyncio.gather` for independent I/O calls like fetching metadata and embeddings concurrently.

```python
import asyncio
import httpx

async def fetch_dashboard(client: httpx.AsyncClient, user_id: str) -> dict:
    profile, metrics = await asyncio.gather(
        client.get(f"/api/users/{user_id}"),
        client.get(f"/api/metrics/{user_id}"),
    )
    return {
        "profile": profile.json(),
        "metrics": metrics.json(),
    }
```

> [!CAUTION]
> Avoid CPU-heavy loops or synchronous `time.sleep()` inside `async def` endpoints—they block the entire event loop.
