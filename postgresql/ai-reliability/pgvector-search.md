---
title: "pgvector Search"
slug: "pgvector-search"
topic: "postgresql"
updated_at: "2026-12-24T11:00:00Z"
suggested_topics:
  - { title: "Async ML Serving", slug: "async-ml-serving", topic_slug: "fastapi" }
  - { title: "Model Serving", slug: "model-serving", topic_slug: "mlops" }
---
PostgreSQL with `pgvector` powers hybrid relational + semantic retrieval right beside your application tables.

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE INDEX idx_projects_embedding_hnsw
  ON projects
  USING hnsw (embedding vector_cosine_ops);

SELECT
  slug,
  title,
  1 - (embedding <=> $1::vector) AS similarity
FROM projects
ORDER BY embedding <=> $1::vector
LIMIT 6;
```

```mermaid
User Query -> Embedding Vector -> HNSW Index Scan -> Cosine Distance Sort -> Top-K Results
```

> [!TIP]
> Omit raw floating-point embedding columns from public API projections to cut network payload size by over 80%.
