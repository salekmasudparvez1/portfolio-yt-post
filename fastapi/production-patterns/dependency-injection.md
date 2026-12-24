---
title: "Dependency Injection"
slug: "dependency-injection"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "Async ML Serving", slug: "async-ml-serving", topic_slug: "fastapi" }
  - { title: "Transactions & Locking", slug: "transactions-locking", topic_slug: "postgresql" }
  - { title: "Docker Compose", slug: "docker-compose", topic_slug: "docker" }
---
FastAPI's `Depends` system lets you share database sessions, authentication guards, rate limiters, and feature flags cleanly across routes.

## Reusable Database Session Dependency

```python
from collections.abc import AsyncGenerator
from typing import Annotated
from fastapi import Depends, FastAPI
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        yield session

DbDep = Annotated[AsyncSession, Depends(get_db)]

@app.get("/users")
async def list_users(db: DbDep):
    result = await db.execute(select(User).limit(25))
    return result.scalars().all()
```

## Auth Guard Composition

```python
from fastapi import Header, HTTPException, status

async def require_api_key(x_api_key: Annotated[str | None, Header()] = None):
    if not x_api_key or not secrets.compare_digest(x_api_key, settings.api_key):
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid API credentials",
        )
```
