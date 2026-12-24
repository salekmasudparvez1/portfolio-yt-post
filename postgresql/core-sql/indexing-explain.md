---
title: "Indexing & EXPLAIN"
slug: "indexing-explain"
topic: "postgresql"
updated_at: "2026-12-24T11:00:00Z"
suggested_topics:
  - { title: "pgvector Search", slug: "pgvector-search", topic_slug: "postgresql" }
  - { title: "Transactions & Locking", slug: "transactions-locking", topic_slug: "postgresql" }
---
Inspect slow queries with `EXPLAIN (ANALYZE, BUFFERS)` before guessing indexes.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, slug, title
FROM projects
WHERE category = 'AI & LLMs'
ORDER BY created_at DESC
LIMIT 20;
```

| Index Type | Best For | Example |
| --- | --- | --- |
| `B-Tree` | Equality & range sorting | `(category, created_at DESC)` |
| `GIN` | JSONB containment & arrays | `tags` column |
| `HNSW` | Approximate vector cosine search | `embedding vector_cosine_ops` |
