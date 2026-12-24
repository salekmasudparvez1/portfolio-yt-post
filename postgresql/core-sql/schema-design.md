---
title: "Schema Design"
slug: "schema-design"
topic: "postgresql"
updated_at: "2026-12-24T11:00:00Z"
suggested_topics:
  - { title: "Indexing & EXPLAIN", slug: "indexing-explain", topic_slug: "postgresql" }
  - { title: "pgvector Search", slug: "pgvector-search", topic_slug: "postgresql" }
---
Normalize core entities first, enforce foreign keys and unique constraints at the database layer, and use `TIMESTAMPTZ` everywhere.

```sql
CREATE TABLE projects (
  id          SERIAL PRIMARY KEY,
  slug        TEXT NOT NULL UNIQUE,
  title       TEXT NOT NULL,
  embedding   vector(64),
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_projects_created_at ON projects (created_at DESC);
```
