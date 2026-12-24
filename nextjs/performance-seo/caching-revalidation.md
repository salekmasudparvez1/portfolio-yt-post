---
title: "Caching & Revalidation"
slug: "caching-revalidation"
topic: "nextjs"
updated_at: "2026-12-24T10:45:00Z"
suggested_topics:
  - { title: "Server Components", slug: "server-components", topic_slug: "nextjs" }
  - { title: "Indexing & EXPLAIN", slug: "indexing-explain", topic_slug: "postgresql" }
---
Use `Cache-Control` headers with `stale-while-revalidate` for fast global CDN hits on documentation APIs.

```ts
return NextResponse.json(payload, {
  headers: {
    "Cache-Control": "public, s-maxage=300, stale-while-revalidate=600",
  },
})
```
