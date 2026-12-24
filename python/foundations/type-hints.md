---
title: "Type Hints"
slug: "type-hints"
topic: "python"
updated_at: "2026-12-24T11:15:00Z"
suggested_topics:
  - { title: "Dataclasses & Pydantic", slug: "dataclasses-pydantic", topic_slug: "python" }
  - { title: "Request Body", slug: "request-body", topic_slug: "fastapi" }
---
Static typing catches shape, nullability, and contract bugs before production deploys.

```python
from typing import Protocol, Sequence

class Embedder(Protocol):
    def encode(self, texts: Sequence[str]) -> list[list[float]]: ...

def cosine_similarity(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b, strict=True))
    norm_a = sum(x * x for x in a) ** 0.5
    norm_b = sum(y * y for y in b) ** 0.5
    if norm_a == 0 or norm_b == 0:
        return 0.0
    return dot / (norm_a * norm_b)
```
