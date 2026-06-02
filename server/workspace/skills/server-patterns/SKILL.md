# SKILL: Server Patterns

> API Framework · Schema Models · Admin Dependency · Error Handling · Dependency Management

## Purpose

Guide correct implementation of server-side patterns.
Load this skill when creating new routers/controllers, schema models, middleware,
or error-handling logic.

---

## App factory

```python
# app/main.py — pseudocode, adapt to your framework (FastAPI, Express, etc.)

from contextlib import asynccontextmanager
from [framework] import App, CORSMiddleware
from app.core.config import settings
from app.routers import search, saved, deleted, catalogue

@asynccontextmanager
async def lifespan(app):
    # Startup: verify database connection
    yield
    # Shutdown: release resources

def create_app() -> App:
    app = App(
        title="[Project Name] API",
        version="0.1.0",
        lifespan=lifespan,
        docs_url="/docs" if settings.DEBUG else None,
    )
    app.add_middleware(
        CORSMiddleware,
        allow_origins=[settings.CLIENT_ORIGIN],  # exact origin — NEVER ["*"]
        allow_credentials=True,
        allow_methods=["GET", "POST", "PATCH", "DELETE"],
        allow_headers=["Authorization", "Content-Type"],
    )
    app.include_router(search.router,    prefix="/search",    tags=["search"])
    app.include_router(saved.router,     prefix="/saved",     tags=["saved"])
    app.include_router(deleted.router,   prefix="/deleted",   tags=["deleted"])
    app.include_router(catalogue.router, prefix="/catalogue", tags=["catalogue"])
    return app

app = create_app()
```

---

## Settings

```python
# app/core/config.py — using pydantic-settings or equivalent

class Settings(BaseSettings):
    # Database
    DB_URL: str
    DB_SERVICE_KEY: str          # server only — NEVER in client

    # AI
    LLM_API_KEY: str
    EMBEDDING_API_KEY: str       # may be same as LLM_API_KEY
    LLM_MODEL: str               # pin exact model string
    EMBEDDING_MODEL: str

    # App
    CLIENT_ORIGIN: str           # exact CORS allowed origin
    DEBUG: bool = False
    RETRIEVAL_LIMIT: int = 12
    SIMILARITY_THRESHOLD: float = 0.70

settings = Settings()
```

---

## Admin user dependency/middleware

```python
# app/core/auth.py

async def get_admin_user(token: str = Depends(bearer)) -> User:
    """
    Validates the JWT from the auth provider.
    Returns the user if valid and role == 'admin'.
    Raises 401 for invalid token, 403 for non-admin role.
    """
    try:
        user = auth_provider.verify_token(token)
    except Exception as e:
        logger.warning("JWT validation error: %s", e)
        raise HTTPException(status_code=401, detail="Invalid or expired token")
    if not user:
        raise HTTPException(status_code=401, detail="Invalid or expired token")
    role = (user.metadata or {}).get("role")
    if role != "admin":
        raise HTTPException(status_code=403, detail="Admin access required")
    return user
```

---

## Router pattern (thin layer)

### Search

```python
# app/routers/search.py

router = APIRouter()

@router.post("/")
async def perform_search(
    body: SearchRequest,
    user=Depends(get_admin_user),
):
    """
    Execute a RAG-powered natural language search.
    Results are NOT automatically saved to the database.
    """
    return await search_engine.search(body)
```

### Saved

```python
# app/routers/saved.py

router = APIRouter()

@router.post("/", status_code=201)
async def save_result(
    body: SaveRequest,
    user=Depends(get_admin_user),
):
    """Save a search result explicitly chosen by the user."""
    record = await db.insert_saved_result(
        user_id=str(user.id),
        request=body,
    )
    return {"id": str(record.id)}

@router.get("/")
async def list_saved(
    q: str | None = None,
    limit: int = Query(default=20, le=100),
    offset: int = Query(default=0, ge=0),
    user=Depends(get_admin_user),
):
    """List saved results, excluding soft-deleted rows."""
    return await db.get_saved_results(
        user_id=str(user.id),
        search_text=q,
        limit=limit,
        offset=offset,
    )

@router.delete("/{id}")
async def soft_delete_result(
    id: str,
    user=Depends(get_admin_user),
):
    """Move a saved result to the trash (soft-delete)."""
    record = await db.soft_delete_saved_result(id, user_id=str(user.id))
    if not record:
        raise HTTPException(status_code=404, detail="Result not found")
    return {"id": id, "deleted_at": record.deleted_at.isoformat()}
```

### Deleted / Trash

```python
# app/routers/deleted.py

router = APIRouter()

@router.get("/")
async def list_deleted(
    limit: int = Query(default=20, le=100),
    offset: int = Query(default=0, ge=0),
    user=Depends(get_admin_user),
):
    """List trashed results. Optionally auto-purge old entries."""
    await db.purge_expired_deleted_results()  # TTL cleanup (optional)
    return await db.get_deleted_results(
        user_id=str(user.id),
        limit=limit,
        offset=offset,
    )

@router.post("/{id}/restore")
async def restore_result(
    id: str,
    user=Depends(get_admin_user),
):
    """Restore a trashed result back to saved."""
    record = await db.restore_deleted_result(id, user_id=str(user.id))
    if not record:
        raise HTTPException(status_code=404, detail="Result not found in trash")
    return {"id": id, "saved_at": record.saved_at.isoformat()}

@router.delete("/{id}", status_code=204)
async def hard_delete_result(
    id: str,
    user=Depends(get_admin_user),
):
    """Permanently destroy a trashed result. Requires it to be in the trash first."""
    deleted = await db.hard_delete_result(id, user_id=str(user.id))
    if not deleted:
        raise HTTPException(status_code=404, detail="Result not found in trash")
```

---

## Schema models (key patterns)

```python
# app/models/schemas.py

VALID_FILTER_VALUES = {
    "category": {"CategoryA", "CategoryB", "CategoryC"},
    # Add your domain-specific filter dimensions here
}

class SearchRequest(BaseModel):
    query: str = Field(min_length=3, max_length=2000)
    reliable_only: bool = Field(default=True)
    mode: Literal["summary", "full"] = Field(default="summary")
    filters: dict[str, list[str]] | None = Field(default=None)
    max_chunks: int | None = Field(default=None, ge=1, le=30)

    @field_validator("filters")
    @classmethod
    def validate_filters(cls, v):
        if v:
            for key, values in v.items():
                valid = VALID_FILTER_VALUES.get(key, set())
                invalid = set(values) - valid
                if invalid:
                    raise ValueError(f"Invalid values for '{key}': {invalid}")
        return v

class SaveRequest(BaseModel):
    query: str
    reliable_only: bool
    mode: Literal["summary", "full"]
    filters: dict[str, list[str]]
    result: dict                    # full SearchResponse snapshot
    notes: str | None = None
```

---

## Error handling conventions

```python
# ❌ Never leak raw exception messages to the client
raise HTTPException(status_code=503, detail=str(llm_error))

# ✅ Generic message to client; full error to server logs
logger.error("LLM API error: %s", e, exc_info=True)
raise HTTPException(
    status_code=503,
    detail="AI service temporarily unavailable. Please try again in a moment."
)

# ✅ Business logic validation (422)
if not chunks:
    raise HTTPException(
        status_code=422,
        detail="No relevant references found. Try broadening your query."
    )

# ✅ Not found (404)
if not record:
    raise HTTPException(status_code=404, detail="Result not found")
```

---

## Dependency management

```bash
# Adapt to your package manager (uv, poetry, pip, npm, etc.)
[pm] add [framework] [db-client] [auth-client] [llm-sdk] [embedding-sdk]
[pm] add --dev pytest httpx mypy ruff   # or equivalent test/lint tools
```

The dependency manifest (`pyproject.toml`, `package.json`, etc.) is the single source of
truth. Never bypass the package manager with a direct install command.
