---
title: "Environment-Management"
slug: "env-lru"
topic: "fastapi"
updated_at: "2026-12-31T17:05:44.748Z"
---
Here is your updated, cleaned-up note—keeping your exact structure and style while integrating the **`DB_HOST` / `URL.create` / `DATABASE_URL` `@property`** pattern, **Alembic setup**, and **`asyncpg`** explanation cleanly throughout.

---

# Production-Level Secure `.env` Management with `@lru_cache` (FastAPI)

For FastAPI or Python projects, there is a very common use case of handling environment variables. In this part, we will talk about how to manage `.env` in a project securely and efficiently, especially for Python.

In production, managing environment variables isn't just about keeping secrets out of Git—it's about **failing fast on misconfiguration**, **avoiding repeated disk I/O**, **never leaking secrets in logs or tracebacks**, and **making testing effortless**.

Combining `pydantic-settings` with `@lru_cache` is the standard production pattern in FastAPI.

### Install Dependencies

```bash
uv add pydantic-settings asyncpg

```

or

```bash
pip install pydantic-settings asyncpg

```

*(Note: `asyncpg` is the async PostgreSQL driver. Do **not** use `psycopg2` with async FastAPI—it is synchronous and blocks the event loop on every query.)*

---

## 1. The Production-Ready Config (`app/core/config.py`)

```python
# Standard library decorator to cache function results in memory (avoids re-reading .env on every request)
from functools import lru_cache

# Restricts a field to an exact fixed set of allowed string values
from typing import Literal

# Field: adds validation rules (like min_length)
# SecretStr: masks sensitive strings so they never leak in logs, prints, or tracebacks
# computed_field: creates a read-only dynamic property derived from other settings
# field_validator: lets you write custom validation logic for a specific field
from pydantic import Field, SecretStr, computed_field, field_validator

# BaseSettings: automatically loads and validates variables from OS env vars and .env files
# SettingsConfigDict: configures how BaseSettings reads and handles those variables
from pydantic_settings import BaseSettings, SettingsConfigDict

# URL: safely builds a database connection URL and escapes special characters automatically
from sqlalchemy.engine import URL


class Settings(BaseSettings):
    # Only allows these 3 exact values; fails at startup if someone types e.g. "prod" by mistake
    # Defaults to "development" for safe local coding
    ENVIRONMENT: Literal["development", "staging", "production"] = "development"

    # Non-sensitive display name for the API (e.g., shown in FastAPI /docs title)
    APP_NAME: str = "My FastAPI Service"

    # Controls debug mode/verbose error details; defaults to False for safety
    DEBUG: bool = False

    # Individual DB parts (single source of truth instead of duplicating a full URL in .env)
    # Defaults match Docker/Podman Compose setup so a missing var still points at the DB service
    DB_HOST: str = "db"
    DB_PORT: int = 5432
    DB_USER: str = "postgres"
    DB_NAME: str = "sales_agent"
    DB_SCHEMA: str = "public"

    # Wrapped in SecretStr so the password prints as SecretStr('**********') in logs/tracebacks
    # In production, override this via platform env vars (or remove the default to fail fast)
    DB_PASSWORD: SecretStr

    # Required secret for signing JWTs; min_length=32 blocks weak secrets like "1234" or "secret"
    # Wrapped in SecretStr so it never leaks in logs or errors
    JWT_SECRET_KEY: SecretStr = Field(min_length=32)

    # Allowed frontend origins for CORS; automatically parses JSON arrays from .env
    # Example in .env: CORS_ORIGINS=["https://yourdomain.com","http://localhost:3000"]
    CORS_ORIGINS: list[str] = ["http://localhost:3000"]

    # Configuration rules telling pydantic-settings how to load the .env file
    model_config = SettingsConfigDict(
        # Path to the local .env file (ignored automatically if missing, e.g., on Render/Docker)
        env_file=".env",
        # Ensures special characters in passwords/URLs are read properly
        env_file_encoding="utf-8",
        # Forces exact uppercase match (ENVIRONMENT != environment) to avoid accidental overrides
        case_sensitive=True,
        # Silently ignores unrelated OS/container env vars (like PATH, PORT, HOME) instead of crashing
        extra="ignore",
    )

    # Runs custom validation on the DEBUG field after earlier fields (like ENVIRONMENT) are parsed
    @field_validator("DEBUG")
    @classmethod
    def forbid_debug_in_production(cls, v: bool, info) -> bool:
        # Safety net: stops the app from booting if someone leaves DEBUG=true in production
        if info.data.get("ENVIRONMENT") == "production" and v:
            raise ValueError("DEBUG cannot be True in production!")
        return v

    # Exposes a clean boolean flag (settings.is_production) without needing to store an extra env var
    @computed_field
    @property
    def is_production(self) -> bool:
        # Use case: toggle HTTPS-only cookies, disable /docs, or change logging format cleanly
        return self.ENVIRONMENT == "production"

    # Computed property (not @computed_field) so it is NOT exposed in model_dump() / JSON
    # Builds the SQLAlchemy URL dynamically from the individual DB fields above
    @property
    def DATABASE_URL(self) -> URL:
        # URL.create escapes special characters (e.g., p@ss/word) that would break an f-string
        return URL.create(
            drivername="postgresql+asyncpg",  # Async driver so queries don't block the event loop
            username=self.DB_USER,
            password=self.DB_PASSWORD.get_secret_value(),
            host=self.DB_HOST,
            port=self.DB_PORT,
            database=self.DB_NAME,
        )


# Caches the single Settings object in RAM (maxsize=1 because the function takes no arguments)
# Use case: .env is read and validated ONCE per worker process instead of on every API request
@lru_cache(maxsize=1)
def get_settings() -> Settings:
    """Loads and validates environment settings once per worker."""
    return Settings()

```

### Why these choices matter in production:

* **`SecretStr`**: If an error happens or someone runs `print(settings)`, Pydantic masks the value as `SecretStr('**********')`. To access the raw string in code, you must explicitly call `.get_secret_value()` (e.g., `settings.JWT_SECRET_KEY.get_secret_value()`).
* **`@property def DATABASE_URL` + `URL.create(...)`**: Keeps a **single source of truth** for DB credentials and automatically escapes special characters (like `@`, `/`, `:`, `?`) in passwords. Using plain `@property` (instead of `@computed_field`) also keeps the URL object out of `settings.model_dump()`.
* **`postgresql+asyncpg`**: Ensures non-blocking async database queries inside FastAPI's event loop.
* **`Field(min_length=32)`**: Forces a strong secret key at startup. If someone accidentally puts `"secret"` in production, the app refuses to boot.
* **`extra="ignore"`**: Hosting platforms (Render, Docker, Kubernetes) inject extra system variables. Without this, Pydantic will crash on startup.
* **`@lru_cache(maxsize=1)`**: Parses `.env` and validates all rules **once** per worker process, keeping request latency near zero.

---

## 2. How to Use It Across Your App

### A. Inside FastAPI routes (Dependency Injection)

Use `Depends(get_settings)` instead of importing a global variable directly. This keeps your routes decoupled and easy to test.

```python
from typing import Annotated
from fastapi import Depends, FastAPI
from app.core.config import Settings, get_settings

app = FastAPI()

@app.get("/health")
def health_check(settings: Annotated[Settings, Depends(get_settings)]):
    return {
        "app": settings.APP_NAME,
        "env": settings.ENVIRONMENT,
    }

```

### B. Outside routes (Database engine)

For module-level setup like SQLAlchemy, call `get_settings()` directly—it still hits the cache. SQLAlchemy's `create_async_engine` accepts the `URL` object directly:

```python
from sqlalchemy.ext.asyncio import create_async_engine
from app.core.config import get_settings

settings = get_settings()

engine = create_async_engine(
    settings.DATABASE_URL,
    pool_pre_ping=True,
)

```

### C. In Alembic (`alembic/env.py`)

Alembic expects a **plain string**, not a SQLAlchemy `URL` object. Convert it with `render_as_string(hide_password=False)`:

```python
from app.core.config import get_settings

settings = get_settings()

config.set_main_option(
    "sqlalchemy.url",
    settings.DATABASE_URL.render_as_string(hide_password=False),
)

```

---

## 3. Production & Container Security Rules

1. **Never bake `.env` into Docker / Podman images:**
Add `.env` to both **`.gitignore`** and **`.dockerignore`**. If you copy `.env` into an image, anyone with access to the image registry can extract your secrets.
2. **Inject variables at runtime:**
* **Local container:** `podman run --env-file .env -p 8000:8000 localhost/my-app`
* **Cloud (Render / Railway / Fly.io):** Set variables directly in the platform's dashboard. `pydantic-settings` automatically prioritizes **real OS environment variables** over the `.env` file, so it works seamlessly even when no `.env` file exists on the server.


3. **Validate at startup:**
Calling `get_settings()` inside `main.py` (or a lifespan event) ensures the container crashes immediately with a clear `ValidationError` if a secret is missing, rather than silently deploying a broken app.
4. **Remember worker isolation:**
`@lru_cache` is stored in RAM **per worker**. If you run 4 Uvicorn/Gunicorn workers, each worker caches its own `Settings` instance. If you change an environment variable on your server, you must **restart the container/workers** for the new value to take effect.

---

## 4. Testing with `@lru_cache` (The Clean Way)

Because `get_settings()` is cached, changing `os.environ` inside a test won't automatically update it. You have two clean ways to handle this in `pytest`:

**Option 1: FastAPI Dependency Override (Best for route tests)**

```python
from app.main import app
from app.core.config import Settings, get_settings

def get_test_settings():
    return Settings(
        ENVIRONMENT="development",
        DB_HOST="localhost",
        DB_NAME="test_db",
        DB_PASSWORD="test_password",
        JWT_SECRET_KEY="a" * 32,
    )

app.dependency_overrides[get_settings] = get_test_settings

```

**Option 2: Clear the cache (Best for unit tests)**

```python
get_settings.cache_clear()

```

---

## 5. Quick Pre-Deploy Checklist

* `.env` is listed in both `.gitignore` and `.dockerignore`
* `.env.example` exists in Git with dummy values only
* All secrets (`DB_PASSWORD`, `JWT_SECRET_KEY`, API keys) use `SecretStr`
* Critical secrets have **no default values** (fail fast if missing)
* `DATABASE_URL` uses `@property` + `URL.create(drivername="postgresql+asyncpg", ...)`
* Alembic uses `settings.DATABASE_URL.render_as_string(hide_password=False)`
* `ENVIRONMENT=production` explicitly blocks `DEBUG=True`
* Secrets are passed via platform env vars or `--env-file`, never copied into the image
