---
title: "Request Body"
slug: "request-body"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "Dependency Injection", slug: "dependency-injection", topic_slug: "fastapi" }
  - { title: "Dataclasses & Pydantic", slug: "dataclasses-pydantic", topic_slug: "python" }
  - { title: "Schema Design", slug: "schema-design", topic_slug: "postgresql" }
---
Use Pydantic v2 `BaseModel` classes to declare JSON request bodies with automatic coercion, field constraints, and clear 422 validation errors.

## Defining an Inference Payload

```python
from pydantic import BaseModel, Field

class PredictionRequest(BaseModel):
    prompt: str = Field(min_length=3, max_length=2000)
    temperature: float = Field(default=0.2, ge=0.0, le=1.5)
    top_k: int = Field(default=5, ge=1, le=20)

class PredictionResponse(BaseModel):
    label: str
    confidence: float
    latency_ms: int

@app.post("/predict", response_model=PredictionResponse)
async def predict(payload: PredictionRequest) -> PredictionResponse:
    return PredictionResponse(
        label="full-stack-ai",
        confidence=0.94,
        latency_ms=18,
    )
```

> [!WARNING]
> Never accept raw `dict[str, Any]` on public write endpoints. Explicit schemas eliminate unexpected field injection and keep API docs accurate.
