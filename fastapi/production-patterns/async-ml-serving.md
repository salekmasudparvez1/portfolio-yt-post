---
title: "Async ML Serving"
slug: "async-ml-serving"
topic: "fastapi"
updated_at: "2026-12-24T11:30:00Z"
suggested_topics:
  - { title: "Inference Export", slug: "inference-export", topic_slug: "pytorch" }
  - { title: "Model Serving", slug: "model-serving", topic_slug: "mlops" }
  - { title: "Multi-Stage Builds", slug: "multi-stage-builds", topic_slug: "docker" }
---
Loading a PyTorch or ONNX model once inside FastAPI's `lifespan` context prevents cold reloads per request and keeps tail latency predictable.

## Lifespan Model Preloading

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.model = load_onnx_session("models/classifier.onnx")
    yield
    del app.state.model

app = FastAPI(lifespan=lifespan)

@app.post("/classify")
async def classify(payload: TextPayload, request: Request):
    session = request.app.state.model
    score = run_inference(session, payload.text)
    return {"score": float(score)}
```

```chart
{
  "title": "p95 Inference Latency by Serving Strategy (ms, lower is better)",
  "type": "bar",
  "unit": "ms",
  "data": [
    { "label": "Per-request Load", "value": 890 },
    { "label": "Lifespan PyTorch", "value": 64 },
    { "label": "Lifespan + Batching", "value": 29 },
    { "label": "ONNX Runtime INT8", "value": 16 }
  ]
}
```
