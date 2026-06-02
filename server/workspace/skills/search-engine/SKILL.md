# SKILL: Search Engine

> LLM · Embedding Model · Prompt Assembly · Structured Output · Chunk Reassembly · RAG

## Purpose

Guide correct implementation of the natural-language search engine.
This service combines an embedding model for semantic search over the knowledge base and an
LLM for synthesising structured responses. Load this skill for any work involving embeddings,
LLM calls, prompt templates, chunk reassembly, or JSON output parsing.

---

## Service location

`app/services/search_engine.py`

Public functions:

- `search(request: SearchRequest) -> dict` — retrieve, reassemble, and structure fragments.

---

## Request schema — `SearchRequest`

```python
class SearchRequest(BaseModel):
    query: str = Field(min_length=3, max_length=2000)
    reliable_only: bool = Field(default=True)
    mode: Literal["summary", "full"] = Field(default="summary")
    filters: dict[str, list[str]] | None = Field(default=None)
    max_chunks: int | None = Field(default=None, ge=1, le=30)
```

Filter values must be validated against your domain's whitelist
(see `server_patterns_callable_server.md`).

---

## Pipeline overview

```md
POST /search
  ↓
SearchRequest validated
  ↓
build_embedding_query()    →  "query text | Filters: filter-a, filter-b"
  ↓
get_embedding()            →  [DIM]-dimensional vector (embedding model)
  ↓
vector_search()            →  cosine similarity search on knowledge_base table
                              - Filter: is_reliable = true  (if reliable_only)
                              - Optional: domain-specific column filters
  ↓
reassemble_chunks()        →  merge consecutive chunks from same document
  ↓
[if mode == 'full']        →  return excerpts verbatim — no LLM call
  ↓
_build_system_prompt()     →  uses filters/categories for LLM framing
_build_user_message()      →  includes query + filter labels
  ↓
_call_llm()                →  LLM → strict JSON response
  ↓
_parse_and_validate()      →  validate JSON structure
  ↓
SearchSummaryResponse      →  { mode, answer, coverage, sources_used, excerpts, model_used }
```

---

## `search()` implementation

```python
# app/services/search_engine.py

async def search(request: SearchRequest) -> dict:
    # 1. Build enriched embedding query
    embedding_query = build_embedding_query(request)
    embedding = await get_embedding(embedding_query)

    # 2. Retrieve chunks from the knowledge base
    chunks = db.vector_search(
        embedding=embedding,
        reliable_only=request.reliable_only,
        filters=request.filters or {},
        limit=request.max_chunks or settings.RETRIEVAL_LIMIT,
        threshold=settings.SIMILARITY_THRESHOLD,
    )

    if not chunks:
        raise HTTPException(
            status_code=422,
            detail="No relevant references found. Try broadening your query or adjusting filters."
        )

    # 3. Reassemble consecutive chunks
    excerpts = reassemble_chunks(chunks)
    excerpts.sort(key=lambda e: e["score"], reverse=True)

    # 4. Full mode: return excerpts verbatim (no LLM)
    if request.mode == "full":
        return SearchFullResponse(mode="full", excerpts=excerpts).model_dump()

    # 5. Summary mode: call LLM for synthesis
    system_prompt = _build_system_prompt(request)
    user_message = _build_user_message(request, excerpts)
    raw_response = await _call_llm(system_prompt, user_message)

    # 6. Parse and validate JSON output
    parsed = _parse_and_validate(raw_response)

    return SearchSummaryResponse(
        mode="summary",
        answer=parsed["answer"],
        coverage=parsed["coverage"],
        sources_used=parsed["sources_used"],
        excerpts=excerpts,
        model_used=settings.LLM_MODEL,
    ).model_dump()
```

---

## Embedding query builder

```python
# app/services/embeddings.py

def build_embedding_query(request: SearchRequest) -> str:
    """
    Combine the natural-language query with filter labels to produce a richer
    embedding query. The combined string is embedded — not the query alone.

    Filter values enrich the semantic search; they are not used as SQL column filters
    unless explicitly needed (see vector_search() below).
    """
    parts = [request.query.strip()]
    for key, values in (request.filters or {}).items():
        if values:
            parts.append(f"{key.capitalize()}: {', '.join(values)}")
    return " | ".join(parts)
```

---

## Vector search

```python
# app/db/search_queries.py

def vector_search(
    embedding: list[float],
    reliable_only: bool,
    filters: dict[str, list[str]],
    limit: int,
    threshold: float,
) -> list[Row]:
    """
    Cosine similarity search against the knowledge base.
    Apply is_reliable filter at the SQL layer (not after fetching).
    Apply any domain-specific column filters required.
    """
    query = db_client.table("knowledge_base").select(
        "id, content, source_title, source_author, is_reliable, chunk_index, embedding"
    )
    if reliable_only:
        query = query.eq("is_reliable", True)
    # Add domain-specific filters:
    # if filters.get("category"):
    #     query = query.in_("category", filters["category"])
    # ...
    # Execute with cosine similarity ordering (adapt to your vector extension)
    ...
```

---

## System prompt builder

```python
def _build_system_prompt(request: SearchRequest) -> str:
    # Build a domain context string from filters (adapt to your taxonomy)
    filter_context = ""
    for key, values in (request.filters or {}).items():
        if values:
            filter_context += f" in {key}: {', '.join(values)}"

    return f"""You are an expert assistant in [domain description]{filter_context}.
Your task is to answer the user's query using ONLY the reference fragments provided below.

STRICT RULES:
- Do not invent information.
- If the fragments do not cover the question, say so and set "coverage" to "insufficient".
- Do not mention sources, authors, or concepts not present in the fragments.
- Synthesise the answer in 1–3 paragraphs with a clear, readable tone.
- Cite sources inline using the format [Source Title — Author].
- If a fragment comes from an unverified source (is_reliable = false), add "(unverified source)" after the citation.
- Respond EXCLUSIVELY in the JSON format below. No additional text.

RESPONSE FORMAT (strict JSON):
{{
  "answer": "<synthesised answer with inline citations>",
  "sources_used": [
    {{
      "source_title": "<exact title>",
      "source_author": "<exact author>",
      "is_reliable": <bool>
    }}
  ],
  "coverage": "<'complete' | 'partial' | 'insufficient'>"
}}"""
```

---

## User message builder

```python
def _build_user_message(request: SearchRequest, excerpts: list[dict]) -> str:
    fragment_blocks = []
    for i, exc in enumerate(excerpts, 1):
        block = f"--- Fragment {i} ---\n"
        block += f"Source: {exc['source_title']} — {exc['source_author']}\n"
        block += f"Verified: {exc['is_reliable']}\n"
        block += f"Text:\n{exc['text']}\n"
        fragment_blocks.append(block)

    filter_line = ""
    for key, values in (request.filters or {}).items():
        if values:
            filter_line += f"\n[{key.capitalize()}]: {', '.join(values)}"

    return f"""REFERENCE FRAGMENTS:
{chr(10).join(fragment_blocks)}

USER QUERY:
[Query]: {request.query}{filter_line}"""
```

---

## LLM API call

```python
async def _call_llm(system_prompt: str, user_message: str) -> str:
    """Adapt to your LLM provider's SDK."""
    try:
        response = await llm_client.messages.create(
            model=settings.LLM_MODEL,
            max_tokens=2000,
            system=system_prompt,
            messages=[{"role": "user", "content": user_message}],
        )
        return response.content[0].text
    except LLMConnectionError as e:
        logger.error("LLM connection error: %s", e)
        raise
    except LLMRateLimitError as e:
        logger.warning("LLM rate limit: %s", e)
        raise
    except LLMAuthError as e:
        logger.critical("LLM auth error — check LLM_API_KEY: %s", e)
        raise
```

---

## Output parsing and validation

```python
def _parse_and_validate(raw: str) -> dict:
    """Parse LLM JSON response and validate structure."""
    try:
        clean = raw.strip()
        # Strip markdown code fences if present
        if clean.startswith("```"):
            clean = clean.split("```")[1]
            if clean.startswith("json"):
                clean = clean[4:]
        data = json.loads(clean.strip())
    except json.JSONDecodeError as e:
        logger.error("LLM returned invalid JSON: %s\nRaw: %s", e, raw[:500])
        raise ValueError("LLM returned invalid JSON") from e

    required_keys = {"answer", "sources_used", "coverage"}
    if not isinstance(data, dict) or not required_keys.issubset(data.keys()):
        raise ValueError(f"LLM response missing required keys: {required_keys}")

    valid_coverage = {"complete", "partial", "insufficient"}
    if data["coverage"] not in valid_coverage:
        raise ValueError(f"Invalid coverage value: {data['coverage']}")

    return data
```

---

## Error handling matrix

| Failure                       | Action                                          |
|-------------------------------|-------------------------------------------------|
| LLM connection error          | Log + raise HTTPException 503                   |
| LLM rate limit                | Log + raise HTTPException 503                   |
| LLM auth error                | Log CRITICAL + raise HTTPException 503          |
| JSON parse failure            | Log error + raise HTTPException 503             |
| No RAG results                | Raise HTTPException 422 (ask user to expand)    |
| Invalid filter value          | Pydantic 422 from field validator               |
| `query` too short / too long  | Pydantic 422 from Field constraints             |

All 503 errors return a generic user-facing message — never expose raw SDK error details.
