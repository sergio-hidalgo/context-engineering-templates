# AGENTS.md — [Project Name] Server

This file extends the root `AGENTS.md`. **Read the root file first**, then apply the rules below.

---

## [READ FIRST] Key files

- `../../AGENTS.md`                              → root: project overview, access model, auth flow, domain vocab
- `../../workspace/skills/database-schema.md`    → full DB schema, access policies, vector config, storage
- `../../workspace/skills/api-contract.md`       → REST contract this server must implement exactly
- `../../workspace/skills/search-domain.md`      → intake logic, search rules, taxonomy, AI prompt templates

---

## Commands

```bash
# Replace with your actual dev commands
[runtime] [entrypoint] --reload   # Dev server with hot reload (e.g. localhost:8000)
[runtime] [entrypoint]            # Production-like local run
[runtime] pytest                  # Run test suite
[runtime] lint .                  # Lint
[runtime] format .                # Format
[runtime] typecheck app/          # Type checking
```

Dependency management uses **[package manager, e.g. uv / pip / poetry]** exclusively.
Never bypass it with a direct install command.

```bash
[pm] add <package>           # runtime dependency
[pm] add --dev <package>     # dev-only dependency
```

> Replace placeholders with your actual runtime (e.g. `uv run`), entrypoint
> (e.g. `uvicorn app.main:app`), and package manager commands.

---

## Architecture

**[Language + version, e.g. Python 3.12]** / **[Framework, e.g. FastAPI]** /
**[Server, e.g. Uvicorn]**, deployed on **[platform, e.g. Railway]**.

### Project layout

```md
server/
├── app/
│   ├── main.py                     ← App factory, CORS, lifespan, /health probe
│   ├── core/
│   │   ├── config.py               ← Settings (reads .env / environment variables)
│   │   ├── auth.py                 ← JWT validation + admin role assertion
│   │   └── db.py                   ← Database client singleton
│   ├── db/
│   │   ├── search_queries.py       ← Vector search queries (knowledge base — read-only)
│   │   ├── saved_queries.py        ← Insert + SELECT for saved results
│   │   ├── deleted_queries.py      ← Move, SELECT, restore, hard-delete for binned results
│   │   └── queries.py              ← Barrel re-export of all public query functions
│   ├── services/
│   │   ├── llm_client.py           ← LLM client singleton + call wrapper
│   │   ├── llm_parser.py           ← Response parsing + JSON validation
│   │   ├── embeddings.py           ← Embedding model wrapper
│   │   ├── prompt_builder.py       ← System prompt + user message builders
│   │   ├── rag.py                  ← Chunk reassembly (overlap dedup)
│   │   └── search_engine.py        ← RAG pipeline orchestrator
│   ├── models/
│   │   └── schemas.py              ← Request/response models (Pydantic or equivalent)
│   └── routers/
│       ├── search.py               ← POST /search
│       ├── saved.py                ← POST + GET /saved
│       └── deleted.py              ← POST /deleted/bin · GET + DELETE /deleted
├── pyproject.toml                  ← (or equivalent dependency manifest)
└── .env
```

> Rename files and modules to match your language and framework conventions.

### Authentication + admin assertion

Every router that accesses data must use the admin-assertion dependency/middleware.
This validates the JWT **and** asserts `role === 'admin'`.

```python
# app/core/auth.py — pseudocode, adapt to your auth provider

async def get_admin_user(token: str) -> User:
    """Validates JWT and asserts the caller is an admin."""
    try:
        user = auth_provider.verify_token(token)
    except Exception:
        raise Unauthorized("Token inválido o expirado")
    if not user:
        raise Unauthorized("Token inválido o expirado")
    role = user.metadata.get("role")
    if role != "admin":
        raise Forbidden("Acceso restringido")
    return user
```

- ALWAYS apply `get_admin_user` (or equivalent) to every router that reads or writes data
- NEVER trust a `user_id` or role from the request body — derive from the validated JWT only

### Core pipeline (RAG search)

```md
POST /search
  ├── validate SearchRequest
  ├── build embedding query
  ├── embed via [embedding model]
  ├── vector similarity search → knowledge base (read-only)
  ├── reassemble overlapping chunks
  ├── build prompts
  ├── call [LLM]
  ├── parse + validate JSON response
  └── return SearchResponse (NOT saved yet — user saves explicitly)

POST /saved
  ├── validate SaveRequest
  ├── insert into saved_results table
  └── return { status: "saved" }
```

The save step is **separate and explicit** — search results are only persisted when the
user actively chooses to save them. This is intentional UX design.

### Environment variables

```md
# Database
DB_URL
DB_SERVICE_KEY              # server only — never in client

# AI
LLM_API_KEY
EMBEDDING_API_KEY           # may be same as LLM_API_KEY if same provider
LLM_MODEL                   # pin the exact model string in config
EMBEDDING_MODEL             # pin the exact model string in config

# App
CLIENT_ORIGIN               # CORS allowed origin, exact value only
RETRIEVAL_LIMIT             # default 12, integer
SIMILARITY_THRESHOLD        # default 0.70, float
```

---

## Mandatory constraints

- NEVER expose `DB_SERVICE_KEY` or `LLM_API_KEY` outside server code
- NEVER write to the knowledge base table at runtime (read-only — populated by offline ingestion)
- NEVER write database calls outside the `app/db/` package
- NEVER skip admin assertion on any route that reads or writes data
- NEVER return full raw database rows — always project via response models
- NEVER let LLM API errors surface raw exception messages to the client — return 503
- ALWAYS paginate list endpoints with `limit` / `offset` (default limit 20, max 100)
- ALWAYS validate request bodies with schema models

---

## Expected workflow

1. Read root `AGENTS.md` and the [READ FIRST] files above
2. Load the relevant skill from `workspace/skills/` before writing code
3. Draft a written plan and share it before modifying files
4. Make atomic, single-responsibility commits
5. Propose (do not execute) the commit message for each completed task

---

## Available server skills

| Skill                                               | Trigger                                                          | Mode     |
|-----------------------------------------------------|------------------------------------------------------------------|----------|
| `workspace/skills/server-patterns/SKILL.md`         | New routers, middleware, schema models, error handling           | Callable |
| `workspace/skills/search-engine/SKILL.md`           | LLM prompting, RAG orchestration, embedding, output parsing      | Callable |

Plus all shared skills from `../../workspace/skills/`.
