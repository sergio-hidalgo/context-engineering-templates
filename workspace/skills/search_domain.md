# SKILL: Search Domain

> Vector Search · RAG · Chunk Reassembly · Source Attribution · LLM Prompt

## Purpose

Defines the business rules governing how the app answers natural-language search queries
against the vector database knowledge base. Load this skill before any work involving
the search endpoint, the retrieval pipeline, chunk reassembly, source attribution, or
LLM prompts for search synthesis.

---

## Knowledge base taxonomy

> Replace this section with your actual domain taxonomy.
> Define the top-level classification dimensions users can filter on.

```md
Example dimensions:
  - Category:   [CategoryA, CategoryB, CategoryC, CategoryD]
  - Source type: [Verified, Community, Experimental]
  - Language:   [en, es, fr, ...]
```

A search may be filtered to one or more values per dimension.
When a filter is empty or omitted, retrieval runs across all values for that dimension.

---

## Search request fields (`SearchRequest`)

### Query

**`query`** — the natural-language question. [min]–[max] characters. This is the primary
semantic input embedded and matched against knowledge base chunks.

### Reliability filter

**`reliable_only`** — boolean.

| Value              | Behaviour                                                                |
|--------------------|--------------------------------------------------------------------------|
| `true` (default)   | Retrieval restricted to chunks where `is_reliable = true`               |
| `false`            | Retrieval spans all chunks regardless of reliability flag                |

When `reliable_only = false`, every retrieved fragment may be passed to the LLM regardless
of source reliability. When `true`, unreliable chunks are excluded at the SQL layer (not
in application code after fetching — that wastes the retrieval limit budget).

### Response mode

**`mode`** — `'summary'` or `'full'`.

| Mode      | Behaviour                                                                                          |
|-----------|----------------------------------------------------------------------------------------------------|
| `summary` | LLM produces a concise synthesised answer with inline source citations                             |
| `full`    | All relevant reassembled excerpts are returned verbatim, grouped by source, with no LLM synthesis  |

In `full` mode the LLM is **not** called. The pipeline selects and orders excerpts but
the text shown to the user is the corpus text directly.

### Optional filters

**`filters`** — key-value pairs for domain-specific filtering (e.g. category, language).
Empty or omitted = all values for that dimension.

---

## Database conventions

The knowledge base table MUST expose these columns to support this skill:

| Column        | Purpose                                                        |
|---------------|----------------------------------------------------------------|
| `id`          | Chunk identifier (integer or UUID)                             |
| `content`     | Raw chunk text (recommended ≈ 1000–2000 chars)                |
| `embedding`   | Vector embedding of `content`                                  |
| `metadata`    | JSON metadata (source, page, etc.)                             |
| `created_at`  | Timestamp of ingestion                                         |
| `source_title`| Title of the source document                                   |
| `source_author`| Author(s) of the source                                       |
| `is_reliable` | Boolean — true for vetted/verified source material             |
| `[filter_col]`| Any additional columns used as filter dimensions               |

> Add or rename columns to match your actual schema.
> All filter columns used in SQL WHERE clauses must be indexed.

---

## Chunk reassembly rules

Indexed chunks are produced with overlapping boundaries (e.g. 200-character overlap).
Adjacent chunks within a document repeat their last/first N characters. When the retrieval
set contains two or more consecutive chunks from the same source they MUST be reassembled
before being shown to the user or sent to the LLM.

### Algorithm

1. Group retrieved chunks by `source_title` (or a stable document ID).
2. Within each group, sort by `chunk_index` ascending.
3. Detect runs of consecutive chunks (`chunk_index` differs by exactly 1).
4. For each consecutive pair `(N, N+1)`: keep the overlap as it appears in chunk `N`
   and strip the first `OVERLAP` characters from chunk `N+1` before concatenating.
   **The first chunk's overlap is always preferred over the second's.**
5. Non-consecutive chunks within the same document are kept as separate excerpts joined
   by a visible gap marker (`\n\n[…]\n\n`).
6. Each reassembled span carries the source attribution of its parent document.

### Reference implementation

```python
OVERLAP = 200   # match the overlap used during ingestion

def reassemble(chunks: list[dict]) -> list[dict]:
    """
    chunks: [{id, content, source_title, source_author, is_reliable, score}, ...]
    returns: list of reassembled excerpts, one per contiguous run.
    """
    by_doc: dict[str, list[dict]] = {}
    for c in chunks:
        by_doc.setdefault(c["source_title"], []).append(c)

    excerpts: list[dict] = []
    for items in by_doc.values():
        items.sort(key=lambda c: c["chunk_index"])
        run = [items[0]]
        for prev, curr in zip(items, items[1:]):
            if curr["chunk_index"] == prev["chunk_index"] + 1:
                run.append(curr)
            else:
                excerpts.append(_join(run))
                run = [curr]
        excerpts.append(_join(run))
    return excerpts


def _join(run: list[dict]) -> dict:
    text = run[0]["content"]
    for nxt in run[1:]:
        text += nxt["content"][OVERLAP:]
    head = run[0]
    return {
        "source_title":  head["source_title"],
        "source_author": head["source_author"],
        "is_reliable":   all(c["is_reliable"] for c in run),
        "chunk_index_start": head["chunk_index"],
        "chunk_index_end":   run[-1]["chunk_index"],
        "score":         max(c["score"] for c in run),
        "text":          text,
    }
```

---

## Retrieval pipeline

```python
def search(req: SearchRequest) -> SearchResponse:
    embedding_query = build_embedding_query(req)
    chunks = vector_search(
        embedding=embed(embedding_query),
        filters=req.filters or {},
        reliable_only=req.reliable_only,
        limit=req.max_chunks or settings.RETRIEVAL_LIMIT,
        threshold=settings.SIMILARITY_THRESHOLD,
    )
    excerpts = reassemble(chunks)
    excerpts.sort(key=lambda e: e["score"], reverse=True)

    if req.mode == "full":
        return SearchResponse(mode="full", excerpts=excerpts)

    answer = call_llm_summary(req.query, req.filters, excerpts)
    return SearchResponse(mode="summary", answer=answer, excerpts=excerpts)
```

### Embedding query construction

```python
def build_embedding_query(req: SearchRequest) -> str:
    """
    Combine the natural-language query with any auxiliary filter labels to produce
    a richer embedding query. Adjust to your domain's filter dimensions.
    """
    parts = [req.query.strip()]
    for key, values in (req.filters or {}).items():
        if values:
            parts.append(f"{key.capitalize()}: {', '.join(values)}")
    return ". ".join(parts)
```

### Reliability filter at the SQL layer

When `reliable_only = true`, apply `AND is_reliable = true` directly in the vector
search query — never filter in application code after retrieval.

---

## LLM system prompt — `summary` mode

```md
You are an expert assistant in [domain description]. Your task is to answer the user's
query using ONLY the reference fragments provided below.

STRICT RULES:
- Do not invent information. If the fragments do not cover the question, say so
  explicitly and set "coverage" to "insufficient".
- Do not mention sources, authors, books, or concepts not present in the fragments.
- Synthesise the answer in 1–3 paragraphs with an empathetic, readable tone.
- Cite sources inline using the format [Source Title — Author] immediately after
  the supporting claim.
- If content from multiple sources is combined, cite all of them.
- If a fragment comes from an unverified source (is_reliable = false), add the note
  "(unverified source)" after that citation.
- Respond EXCLUSIVELY in the JSON format below. No additional text.

RESPONSE FORMAT (strict JSON):
{
  "answer": "<synthesised answer with inline citations>",
  "sources_used": [
    {
      "source_title": "<exact title>",
      "source_author": "<exact author>",
      "is_reliable": <bool>
    }
  ],
  "coverage": "<'complete' | 'partial' | 'insufficient'>"
}

REFERENCE FRAGMENTS:
{excerpts_block}

USER QUERY:
{query}
```

`{excerpts_block}` is rendered as:

```md
--- Fragment 1 ---
Source: {source_title} — {source_author}
Verified: {is_reliable}
Text:
{text}

--- Fragment 2 ---
...
```

> Translate the prompt to your project's language and adjust field names to match your
> domain vocabulary.

---

## `full` mode response shape

No LLM call. The endpoint returns the reassembled excerpts ordered by descending score:

```json
{
  "mode": "full",
  "excerpts": [
    {
      "source_title": "<title>",
      "source_author": "<author>",
      "is_reliable": true,
      "text": "<full reassembled text>",
      "chunk_index_start": 4,
      "chunk_index_end": 6,
      "score": 0.87
    }
  ]
}
```

---

## Domain vocabulary enforcement

> Define a mapping from generic English identifiers to your domain-specific terms.
> Once defined here, enforce these in all code, comments, UI strings, and database column names.

| Generic term        | Your domain term |
|---------------------|------------------|
| `item`              | `[your term]`    |
| `fragment` / `chunk`| `[your term]`    |
| `source`            | `[your term]`    |
| `query`             | `[your term]`    |
| `result`            | `[your term]`    |
| `reliable`          | `[your term]`    |
| `catalogue`         | `[your term]`    |
| `saved`             | `[your term]`    |
| `deleted`           | `[your term]`    |
