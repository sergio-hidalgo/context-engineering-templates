# SKILL: DB Query Optimizer

> Database · Vector Search · Query Performance · Indexes · ORM / Query Builder

## Purpose

Analyse and optimise database queries and ORM/query-builder calls.
Load this skill when queries are slow, over-fetching, or missing indexes.

---

## Thresholds that trigger this skill

- A query takes >200ms in database monitoring logs
- A query is called inside a loop (N+1 pattern)
- A list view loads more columns than it displays
- The knowledge base vector search takes >100ms
- Multiple sequential queries could be replaced by one join or stored procedure

---

## Steps

### 1 — Collect queries to review

- All database calls are centralised in `server/app/db/` — start there
- Identify any stored procedures / RPC functions in the migrations folder
- Note which queries run on every request vs. once per session

### 2 — Analyse each query

| Dimension           | Question                                                               |
|---------------------|------------------------------------------------------------------------|
| **Select scope**    | Is `SELECT *` used where only 3–4 fields are needed?                  |
| **Joins**           | Are related records fetched in a second round-trip?                    |
| **Filters**         | Is filtering done in application code after fetching all rows?         |
| **Indexes**         | Are `WHERE` / `ORDER BY` columns indexed?                              |
| **Pagination**      | Is pagination applied on lists that can grow?                          |
| **N+1**             | Is a query inside a loop or `.map()`?                                  |
| **RPC opportunity** | Would a stored procedure reduce round-trips or enforce atomicity?      |
| **Vector index**    | Does the approximate nearest-neighbour index have the right parameters?|

### 3 — Propose optimisations

#### Over-fetching on saved results list

```python
# ❌ Over-fetching: pulls full result JSONB on list view
rows = db.table("saved_results").select("*").execute()

# ✅ Project only what the list card needs
rows = (
    db.table("saved_results")
    .select("id, query, mode, saved_at, notes")
    .eq("user_id", user_id)
    .is_("deleted_at", "null")
    .order("saved_at", desc=True)
    .range(offset, offset + limit - 1)
    .execute()
)
```

#### Vector search — use a stored procedure for combined filter + similarity

```sql
-- migrations/YYYYMMDD_fn_search_knowledge_base.sql
CREATE OR REPLACE FUNCTION search_knowledge_base(
  query_embedding   vector([DIM]),
  filter_values     text[],          -- domain-specific filter (adapt as needed)
  min_similarity    float DEFAULT 0.70,
  match_count       int   DEFAULT 12
)
RETURNS TABLE (
  id            bigint,
  content       text,
  metadata      jsonb,
  source_title  text,
  source_author text,
  is_reliable   boolean,
  chunk_index   integer,
  score         float
)
LANGUAGE sql STABLE AS $$
  SELECT
    id,
    content,
    metadata,
    source_title,
    source_author,
    is_reliable,
    chunk_index,
    1 - (embedding <=> query_embedding) AS score
  FROM knowledge_base
  WHERE
    ([filter_col] = ANY(filter_values) OR filter_values IS NULL)
    AND 1 - (embedding <=> query_embedding) >= min_similarity
  ORDER BY score DESC
  LIMIT match_count;
$$;

GRANT EXECUTE ON FUNCTION search_knowledge_base TO authenticated;
```

#### Indexes to verify

```sql
-- These must exist — verify in your database's index monitor
CREATE INDEX IF NOT EXISTS idx_knowledge_base_embedding
  ON knowledge_base USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);   -- tune: lists ≈ sqrt(row_count)

CREATE INDEX IF NOT EXISTS idx_knowledge_base_is_reliable
  ON knowledge_base (is_reliable) WHERE is_reliable = true;

CREATE INDEX IF NOT EXISTS idx_saved_results_user_saved
  ON saved_results(user_id, saved_at DESC)
  WHERE deleted_at IS NULL;

CREATE INDEX IF NOT EXISTS idx_saved_results_deleted
  ON saved_results(user_id, deleted_at DESC)
  WHERE deleted_at IS NOT NULL;

-- Add indexes for any additional filter columns
```

### 4 — Validate

- Proposed index changes → new migration file: `YYYYMMDD_add_idx_<table>_<col>.sql`
- NEVER modify already-applied migrations
- Run `EXPLAIN ANALYZE` (or equivalent) before and after to confirm improvement
- Run type-checks and tests after any query changes

---

## Table reference

```md
knowledge_base
  id (bigint), content (text), embedding (vector), metadata (jsonb),
  source_title (text), source_author (text), is_reliable (bool),
  chunk_index (int), [filter_col] (text), created_at (timestamptz)

catalogue_items
  id (bigint), name (text), category (text), summary (text),
  description (text), metadata (jsonb), image_url (text), created_at (timestamptz)

saved_results
  id (bigint), user_id (uuid), query (text), filters (jsonb), mode (text),
  result (jsonb), notes (text), saved_at (timestamptz), deleted_at (timestamptz)
```

> Keep this table reference in sync with `database_schema_root.md`.
> It exists here as a quick reference for writing optimised queries — the authoritative
> schema definition lives in the database-schema skill.
