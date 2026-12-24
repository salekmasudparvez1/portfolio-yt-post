---
title: "Transactions & Locking"
slug: "transactions-locking"
topic: "postgresql"
updated_at: "2026-12-24T11:00:00Z"
suggested_topics:
  - { title: "Dependency Injection", slug: "dependency-injection", topic_slug: "fastapi" }
  - { title: "Route Handlers", slug: "route-handlers", topic_slug: "nextjs" }
---
Wrap multi-step balance updates or rate-limit increments inside atomic SQL statements using `ON CONFLICT DO UPDATE` or explicit transactions.

```sql
BEGIN;

UPDATE wallets
SET balance_cents = balance_cents - 500
WHERE user_id = $1 AND balance_cents >= 500
RETURNING balance_cents;

INSERT INTO ledger_entries (user_id, delta_cents, reason)
VALUES ($1, -500, 'course_enrollment');

COMMIT;
```
