---
title: "Route Handlers"
slug: "route-handlers"
topic: "nextjs"
updated_at: "2026-12-24T10:45:00Z"
suggested_topics:
  - { title: "Path Parameters", slug: "path-parameters", topic_slug: "fastapi" }
  - { title: "SEO & Metadata", slug: "seo-metadata", topic_slug: "nextjs" }
---
Next.js App Router route handlers live at `app/api/**/route.ts` and speak native Web `Request` and `Response` objects.

```ts
import { NextRequest, NextResponse } from "next/server"

export async function GET(
  _req: NextRequest,
  context: { params: Promise<{ topic: string }> }
) {
  const { topic } = await context.params
  if (!/^[a-z0-9-]+$/.test(topic)) {
    return NextResponse.json({ error: "Invalid topic" }, { status: 400 })
  }
  return NextResponse.json({ topic, status: "ok" })
}
```
