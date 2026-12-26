# DAY19-OF-FASTAPI

## Remaining Leftover FastAPI Topics (Modern Patterns, Integrations & Operations)

### 1. `Annotated` Parameter Syntax

FastAPI recommends Python's `typing.Annotated` to attach `Query`, `Path`, `Header`, `Cookie`, and `Depends` metadata directly to type hints—making reusable type aliases clean and IDE-friendly.

```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()

@app.get("/search")
def search(q: Annotated[str | None, Query(min_length=2, max_length=50)] = None):
    return {"query": q}
```

### 2. Cookies & Custom Response Headers

Read incoming cookies with `Cookie(...)` and set cookies or custom headers on the outgoing `Response` object.

```python
from fastapi import Cookie, Response

@app.get("/session")
def manage_session(response: Response, session_id: str | None = Cookie(default=None)):
    response.set_cookie(key="session_id", value="abc123", httponly=True)
    response.headers["X-App-Version"] = "1.0"
    return {"previous_session": session_id}
```

### 3. `jsonable_encoder` & Partial Updates (`exclude_unset=True`)

Use `jsonable_encoder` to convert Pydantic models, `datetime` objects, and UUIDs into JSON-compatible Python types, and `model_dump(exclude_unset=True)` for clean `PATCH` updates.

```python
from fastapi.encoders import jsonable_encoder
from pydantic import BaseModel

class ItemUpdate(BaseModel):
    name: str | None = None
    price: float | None = None

@app.patch("/items/{item_id}")
def patch_item(item_id: int, payload: ItemUpdate):
    updates = payload.model_dump(exclude_unset=True)
    return {"item_id": item_id, "updates": jsonable_encoder(updates)}
```

### 4. High-Speed & Alternative Response Classes

Switch the default JSON serializer to **`ORJSONResponse`** for faster JSON encoding, or return `HTMLResponse`, `PlainTextResponse`, or `RedirectResponse`.

```python
from fastapi import FastAPI
from fastapi.responses import ORJSONResponse, RedirectResponse

app = FastAPI(default_response_class=ORJSONResponse)

@app.get("/docs-redirect")
def go_to_docs():
    return RedirectResponse(url="/docs")
```

### 5. OpenAPI Examples & Schema Customization

Provide realistic sample payloads in Swagger UI using `json_schema_extra` / `examples`, and hide internal endpoints from public docs with `include_in_schema=False`.

```python
from pydantic import BaseModel, ConfigDict

class Order(BaseModel):
    item: str
    qty: int

    model_config = ConfigDict(
        json_schema_extra={"examples": [{"item": "Laptop", "qty": 1}]}
    )

@app.get("/internal", include_in_schema=False)
def internal_status():
    return {"ok": True}
```

### 6. Class-Based (Callable) Dependencies

Define dependencies as classes with `__init__` and `__call__` when you want configurable, reusable dependency objects.

```python
from fastapi import Depends

class RoleRequired:
    def __init__(self, role: str):
        self.role = role

    def __call__(self, user_role: str = "guest"):
        return user_role == self.role

@app.get("/admin")
def admin_panel(allowed: bool = Depends(RoleRequired("admin"))):
    return {"allowed": allowed}
```

### 7. Distributed Task Queues (Celery / ARQ)

While `BackgroundTasks` is great for lightweight work (like sending a single email), heavy or long-running jobs (video encoding, batch reports, ML inference) should be offloaded to a dedicated worker queue like **Celery** or **ARQ** backed by Redis/RabbitMQ.

### 8. GraphQL Integration (Strawberry)

FastAPI can serve GraphQL alongside REST routes by mounting a **Strawberry** `GraphQLRouter`.

```python
# pip install strawberry-graphql[fastapi]
import strawberry
from strawberry.fastapi import GraphQLRouter

@strawberry.type
class Query:
    @strawberry.field
    def hello(self) -> str:
        return "Hello from GraphQL!"

schema = strawberry.Schema(Query)
app.include_router(GraphQLRouter(schema), prefix="/graphql")
```

### 9. Metrics & Observability (Prometheus & OpenTelemetry)

Monitor request latency, throughput, and error rates in production by exposing a `/metrics` endpoint (e.g., `prometheus-fastapi-instrumentator`) and exporting traces via **OpenTelemetry**.

### 10. Reverse Proxy & `root_path` Behind Nginx/Caddy

When deploying FastAPI behind a reverse proxy (Nginx, Caddy, or an AWS ALB) at a subpath or with TLS termination:
- Run Uvicorn with `--proxy-headers` and `--forwarded-allow-ips='*'` (restricted to trusted proxy IPs in production).
- Set `root_path="/api/v1"` on `FastAPI(root_path=...)` so Swagger UI resolves OpenAPI URLs correctly behind path-rewriting proxies.
