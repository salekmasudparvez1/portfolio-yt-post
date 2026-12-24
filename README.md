# Parvez.dev Technical Documentation

This repository stores Markdown documentation and docs-only diagrams/images for [salekmasudparvez.vercel.app/docs](https://salekmasudparvez.vercel.app/docs).

## Structure

Each top-level folder represents a documentation topic:

- `fastapi/` — **FastAPI**: High-performance async Python APIs, Pydantic validation, and OpenAPI docs.
- `python/` — **Python**: Typed Python patterns, async concurrency, and Pydantic data modeling.
- `postgresql/` — **PostgreSQL**: Relational schema modeling, indexing, transactions, and pgvector AI search.
- `nextjs/` — **Next.js**: App Router Server Components, streaming APIs, caching, and technical SEO.
- `docker/` — **Docker**: Multi-stage container builds, Compose stacks, and production security.
- `pytorch/` — **PyTorch**: Tensors, autograd training loops, CNN/YOLO vision models, and ONNX export.
- `mlops/` — **MLOps**: Reproducible experiment tracking, containerized model serving, and drift alerts.

Inside every topic folder:
- `_sidebar.json` — nested folder and page navigation tree
- `<folder>/<page>.md` — Markdown content with YAML frontmatter
- `assets/` — docs-only images uploaded via the admin console
