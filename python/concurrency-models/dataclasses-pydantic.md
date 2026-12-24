---
title: "Dataclasses & Pydantic"
slug: "dataclasses-pydantic"
topic: "python"
updated_at: "2026-12-24T11:15:00Z"
suggested_topics:
  - { title: "Request Body", slug: "request-body", topic_slug: "fastapi" }
  - { title: "Schema Design", slug: "schema-design", topic_slug: "postgresql" }
---
Use `@dataclass(frozen=True, slots=True)` for internal domain objects and Pydantic `BaseModel` at external I/O boundaries.

```python
from dataclasses import dataclass
from pydantic import BaseModel, ConfigDict

@dataclass(frozen=True, slots=True)
class VectorRecord:
    doc_id: str
    score: float

class DocumentDTO(BaseModel):
    model_config = ConfigDict(from_attributes=True)
    id: str
    title: str
    similarity: float
```
