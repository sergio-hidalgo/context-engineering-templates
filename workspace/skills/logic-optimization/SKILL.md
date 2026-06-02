# SKILL: Logic Optimization

> Performance · Algorithms · Render efficiency · RAG pipeline latency

## Purpose

Identify and fix performance bottlenecks in business logic, data transformations,
component rendering, and the AI generation pipeline — without altering visible behaviour.

---

## Thresholds that trigger this skill

- A page or component renders noticeably slowly
- A data transformation iterates over the same collection more than once unnecessarily
- A state store selector causes unnecessary re-renders
- The full RAG → LLM pipeline takes >5 seconds end-to-end
- An embedding is recomputed for identical input text
- A saved/deleted list query takes >200ms

---

## Steps

### 1 — Profile first

Never optimise without evidence. Document the baseline metric before making changes.

- **Client:** Browser DevTools Profiler, `console.time` markers, or framework profiler
- **Server pipeline:** `perf_counter` / `Date.now()` markers around each stage

### 2 — Classify the bottleneck

| Category                  | Symptoms                                           | Typical fix                                            |
|---------------------------|----------------------------------------------------|--------------------------------------------------------|
| Unnecessary re-renders    | Component re-renders on unrelated store update     | `memo`, split store selector, stable refs              |
| Expensive computation     | Heavy sort/filter on every render                  | `useMemo` / computed with correct dependencies         |
| Redundant API calls       | Same endpoint called multiple times per page load  | Store cache; deduplicate in the fetch wrapper          |
| Embedding redundancy      | Same query text embedded twice                     | Cache embedding by hash; reuse if text matches         |
| RAG over-retrieval        | Too many fragments passed to LLM (token waste)     | Tune K to 10–15; apply similarity threshold            |
| Slow vector search        | Knowledge base search >100ms                       | Check vector index; reduce K; verify threshold         |
| LLM call blocks UI        | Spinner with no feedback during generation         | Stream response via SSE; show tokens as they arrive    |
| List over-fetch           | `SELECT *` on large result table                   | Project only list-view fields; paginate                |

### 3 — Propose optimisations

For each bottleneck: describe the fix, estimated improvement, and any trade-offs.

### 4 — Execute (after plan approved)

Add a comment above each optimisation:

```
// PERF: <reason>   (client / TypeScript / JavaScript)
# PERF: <reason>    (server / Python / other)
```

### 5 — Validate

Re-run profiling and compare to baseline.
Run type-checks and tests. Confirm no visual regressions.

---

## Project-specific patterns

### Client — shallow state selector (example using Zustand)

```typescript
// ❌ Re-renders on every store change
const { items, filters } = useSearchStore()

// ✅ Re-renders only when these two fields change
import { useShallow } from 'zustand/react/shallow'
const { items, filters } = useSearchStore(
  useShallow(s => ({ items: s.items, filters: s.filters }))
)
```

### Client — avoid refetching saved results on every mount

```typescript
// ✅ Fetch once; cache in store; refetch only on explicit save event
useEffect(() => {
  if (!savedStore.loaded) savedStore.fetch()
}, [])
```

### Server — RAG pipeline latency budget

| Stage                      | Target    | Action if exceeded                                   |
|----------------------------|-----------|------------------------------------------------------|
| Build embedding query      | < 5ms     | Pure string concat — should never be a bottleneck    |
| Embedding API call         | < 400ms   | Cache by input hash; batch if multiple queries       |
| Vector similarity search   | < 100ms   | Verify vector index exists; lower K; raise threshold |
| LLM call                   | < 4000ms  | Stream tokens; tune `max_tokens` to actual need      |
| Total pipeline             | < 5000ms  | Add SSE streaming to show progress to the user       |
| Save to database           | < 200ms   | Run async after returning the result to the client   |

### Server — avoid N+1 in list endpoints

```python
# ❌ Querying related data in a loop
results = db.get_saved_list(user_id)
for r in results:
    r["source_count"] = db.count_sources(r["id"])  # N extra queries

# ✅ One query with a join or subquery
results = db.get_saved_list_with_source_count(user_id)
```

### Server — project only needed columns in list queries

```python
# ❌ Over-fetching: pulls full result JSONB on list view
rows = db.table("saved_results").select("*").execute()

# ✅ Project only what the list card needs
rows = (
    db.table("saved_results")
    .select("id, query, mode, saved_at, notes")
    .order("saved_at", desc=True)
    .range(offset, offset + limit - 1)
    .execute()
)
```
