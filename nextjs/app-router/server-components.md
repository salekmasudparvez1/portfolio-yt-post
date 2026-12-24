---
title: "Server Components"
slug: "server-components"
topic: "nextjs"
updated_at: "2026-12-24T10:45:00Z"
suggested_topics:
  - { title: "Route Handlers", slug: "route-handlers", topic_slug: "nextjs" }
  - { title: "Caching & Revalidation", slug: "caching-revalidation", topic_slug: "nextjs" }
  - { title: "Multi-Stage Builds", slug: "multi-stage-builds", topic_slug: "docker" }
---
React Server Components render data-heavy markup on the server with zero client bundle cost for markdown parsers, database drivers, or secrets.

```tsx
import { getDocPage } from "@/src/server/services/docs.service"

export default async function DocPage({
  params,
}: {
  params: Promise<{ topic: string; node: string }>
}) {
  const { topic, node } = await params
  const doc = await getDocPage(topic, node)
  return (
    <article>
      <h1>{doc.title}</h1>
    </article>
  )
}
```

> [!NOTE]
> Add `"use client"` only on interactive leaf components like collapsible trees, copy-code buttons, and search inputs.
