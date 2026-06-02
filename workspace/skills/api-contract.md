# SKILL: API Contract

> REST · Client ↔ Server · Request & Response Shapes · Auth Headers

## Purpose

Defines the complete HTTP contract between the client and the API server.
Both client and server agents load this skill before implementing or consuming any endpoint.
This is the integration boundary — changes here require coordinated updates on both sides.

---

## Base URL

```md
Development:   http://localhost:[PORT]
Production:    https://api.[your-domain].[tld]
```

---

## Authentication header (required on every request except /health)

```md
Authorization: Bearer <jwt>
Content-Type: application/json
```

The server returns `401` for missing/expired tokens, `403` if the token is valid but the user
is not an admin. The client must handle both cases by redirecting to the appropriate page.

---

## Endpoints

### Health

```md
GET /health
→ 200  { "status": "ok", "version": "x.y.z" }
```

No auth required.

---

### Search (core feature)

```md
POST /search
  Body:  SearchRequest
  → 200  SearchResponse           (transient — NOT persisted automatically)
  → 422  { "detail": "..." }      validation failure (query too short, etc.)
  → 503  { "detail": "..." }      LLM or database temporarily unavailable
```

The search endpoint is stateless. Results are returned to the client and discarded
server-side unless the client explicitly calls `POST /saved`.

---

### Saved (saved results)

```md
POST /saved
  Body:  SaveRequest
  → 201  { "id": "<uuid>" }
  → 422  { "detail": "..." }

GET /saved
  Query: ?q=<text>&limit=20&offset=0
  → 200  { "items": SavedItem[], "total": int }

GET /saved/{id}
  → 200  SavedDetail
  → 404  { "detail": "Not found" }

PATCH /saved/{id}/notes
  Body:  { "notes": string }
  → 200  { "id": "<uuid>", "notes": string }
  → 404  { "detail": "Not found" }

DELETE /saved/{id}
  → 200  { "id": "<uuid>", "deleted_at": "<iso>" }   (soft-delete → trash)
  → 404  { "detail": "Not found" }
```

`DELETE /saved/{id}` does **not** destroy the record. It sets `deleted_at` and the row
becomes visible under `/deleted`. The `GET /saved` listing MUST exclude rows where
`deleted_at IS NOT NULL`.

---

### Deleted / Trash (soft-deleted results)

```md
GET /deleted
  Query: ?limit=20&offset=0
  → 200  { "items": DeletedItem[], "total": int }

GET /deleted/{id}
  → 200  DeletedDetail
  → 404  { "detail": "Not found in trash" }

POST /deleted/{id}/restore
  → 200  { "id": "<uuid>", "saved_at": "<iso>" }   (clears deleted_at)
  → 404  { "detail": "Not found in trash" }

DELETE /deleted/{id}
  → 204  (no body — permanent destruction)
  → 404  { "detail": "Not found in trash" }
```

**Permanent destruction is only possible via `DELETE /deleted/{id}`.**
A row must first transit through the trash before it can be hard-deleted.
There is no single-step endpoint that permanently destroys a saved result — this is
intentional and protects against accidental data loss.

`GET /deleted` lists ONLY rows where `deleted_at IS NOT NULL`.
Expose `deleted_at` so the client can display "deleted 3 days ago".

Optional: rows in the trash older than a configured TTL (e.g. 30 days) MAY be
auto-purged by a scheduled job. If enabled, surface the remaining lifetime as
`days_remaining` in the list response.

---

### Catalogue

```md
GET /catalogue
  Query: ?q=<text>&limit=20&offset=0
  → 200  { "items": CatalogueItem[], "total": int }

GET /catalogue/{id}
  → 200  CatalogueDetail
  → 404  { "detail": "Not found" }
```

The catalogue is read-only from the application layer.

---

## Request schemas

### `SearchRequest`

```typescript
interface SearchRequest {
  query: string               // natural-language input, e.g. 3–2000 chars
  reliable_only: boolean      // restrict retrieval to verified/trusted sources; default true
  mode: 'summary' | 'full'    // synthesis mode; default 'summary'
  filters?: Record<string, string[]>  // optional domain-specific filter fields
  max_chunks?: number         // retrieval tuning; default 12, range 1–30
}
```

### `SaveRequest`

```typescript
interface SaveRequest {
  // Snapshot of the original request
  query: string
  reliable_only: boolean
  mode: 'summary' | 'full'
  filters: Record<string, string[]>

  // Snapshot of the returned result
  result: SearchResponse

  // Optional user annotation
  notes?: string
}
```

The full result is persisted so the saved record remains reproducible even if the
underlying corpus or model later changes.

---

## Response schemas

### `SearchResponse`

Discriminated union on `mode`:

```typescript
type SearchResponse = SearchSummaryResponse | SearchFullResponse

interface SearchSummaryResponse {
  mode: 'summary'
  answer: string                    // synthesised answer, citations inline
  coverage: 'complete' | 'partial' | 'insufficient'
  sources_used: CitedSource[]
  excerpts: ReassembledFragment[]   // raw evidence backing the answer
  model_used: string                // e.g. "claude-sonnet-4"
}

interface SearchFullResponse {
  mode: 'full'
  excerpts: ReassembledFragment[]   // returned verbatim, no synthesis
}

interface ReassembledFragment {
  document_id: string
  source_title: string
  source_author: string
  is_reliable: boolean
  chunk_index_start: number
  chunk_index_end: number
  score: number                     // max similarity score across constituents
  text: string                      // reassembled, overlap-deduplicated
}

interface CitedSource {
  source_title: string
  source_author: string
  is_reliable: boolean
}
```

### `SavedItem` (list view)

```typescript
interface SavedItem {
  id: string
  query: string                     // truncated for list display (e.g. 200 chars)
  mode: 'summary' | 'full'
  reliable_only: boolean
  num_sources: number
  saved_at: string                  // ISO datetime
  notes?: string
}
```

### `SavedDetail`

```typescript
interface SavedDetail extends SavedItem {
  query: string                     // full, not truncated
  filters: Record<string, string[]>
  result: SearchResponse
}
```

### `DeletedItem`

```typescript
interface DeletedItem extends SavedItem {
  deleted_at: string                // ISO datetime
  days_remaining?: number           // present only if auto-purge TTL is configured
}
```

### `DeletedDetail`

```typescript
interface DeletedDetail extends SavedDetail {
  deleted_at: string
  days_remaining?: number
}
```

---

## Result lifecycle

```md
       POST /search                          (transient — in memory only)
              │
              ▼
         POST /saved                         saved_at set
              │
   ┌──────────┴──────────┐
   ▼                     ▼
PATCH /saved/{id}/notes  DELETE /saved/{id}
                              │
                              ▼
                          trash (deleted_at set)
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
  POST /deleted/{id}/restore         DELETE /deleted/{id}
  (deleted_at cleared)               (permanent destruction)
                │                           │
                ▼                           ▼
            saved                    row removed from DB
```

A row's state is fully determined by two nullable timestamps:

| `saved_at` | `deleted_at` | State    | Visible under |
|------------|--------------|----------|---------------|
| set        | null         | saved    | `/saved`      |
| set        | set          | deleted  | `/deleted`    |
| —          | —            | gone     | (none)        |

---

## Error format

All error responses use this shape:

```json
{
  "detail": "Human-readable error message"
}
```

| Status | Meaning                                                      |
|--------|--------------------------------------------------------------|
| 401    | Missing, expired, or invalid JWT                             |
| 403    | Valid JWT but user is not admin                              |
| 404    | Resource not found (or in wrong lifecycle state)             |
| 422    | Validation failure (query length, unknown filter value, …)   |
| 503    | LLM or database temporarily unavailable                      |

Lifecycle nuance: a row in the trash is `404` from `/saved/{id}` endpoints, and a row
that is currently saved is `404` from `/deleted/{id}` endpoints.

---

## Change protocol

Any change to this file (new field, renamed field, new endpoint) requires:

1. Update this file first.
2. Update server-side schema models (`schemas.py` or equivalent).
3. Update client-side TypeScript interfaces (`src/lib/types.ts` or equivalent).
4. Update the database migration if a schema column changes.
5. Coordinate deploy of both client and server simultaneously.
