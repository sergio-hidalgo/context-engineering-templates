# SKILL: Frontend Patterns

> SSR/Hybrid · Islands / Components · Routing · Admin Gate · Layouts

## Purpose

Guide correct implementation of framework-specific patterns in the client.
Load this skill when creating new pages, changing rendering mode, setting up layouts,
or working with component hydration.

---

## Output / rendering mode

Use **hybrid output** where your framework supports it:

- All `/app/*` pages — **SSR** (rendered per request; admin gate checked on every load)
- `/restricted` — **static** (no auth needed; safe to cache indefinitely)
- `/login` — **SSR** (needs cookie/session handling for redirect-if-already-authenticated)
- `/` (landing) — **static** (fully public)

> Adjust rendering modes based on your framework (Next.js, Astro, SvelteKit, etc.).

---

## Project structure

```md
src/
  pages/                           ← route files (framework-specific)
    index.[ext]                    ← static landing
    login.[ext]                    ← SSR auth page
    restricted.[ext]               ← static informational (no auth)
    app/
      index.[ext]                  ← SSR + interactive (ADMIN ONLY) — Search
      saved.[ext]                  ← SSR + interactive (ADMIN ONLY) — Saved
      saved/
        [id].[ext]                 ← SSR detail view (ADMIN ONLY)
      deleted.[ext]                ← SSR + interactive (ADMIN ONLY) — Deleted/Trash
      deleted/
        [id].[ext]                 ← SSR detail view (ADMIN ONLY)
      catalogue.[ext]              ← SSR + interactive (ADMIN ONLY) — Catalogue
  layouts/
    AppLayout.[ext]                ← authenticated shell: nav + main + footer
    PublicLayout.[ext]             ← /login, /restricted, landing
  components/
    ui/                            ← component library primitives (never modify generated)
    app/                           ← app-specific components
  [interactive]/                   ← client-side islands/components
    SearchForm/                    ← search form (immediate hydration)
    SearchResultCard/              ← result display (immediate hydration)
    SavedList/                     ← saved results browse (lazy hydration)
    DeletedList/                   ← deleted results browse (lazy hydration)
    CatalogueGrid/                 ← catalogue grid (lazy hydration)
  store/
    search.store.[ext]
    saved.store.[ext]
    ui.store.[ext]
  lib/
    api.[ext]                      ← typed fetch wrapper with JWT forwarding
    auth-client.[ext]              ← auth provider client (browser singleton)
    constants.[ext]                ← domain constants, filter values
    types.[ext]                    ← TypeScript interfaces mirroring API contract
  styles/
    global.css                     ← design tokens + CSS base
```

---

## Admin gate (apply to every protected page)

```typescript
// Pseudocode — adapt to your SSR framework and auth provider.
// This block must run BEFORE any data-fetching.

const session = await getServerSession(request)

// Gate 1: must be authenticated
if (!session) return redirect('/login')

// Gate 2: must be admin
if (session.user.metadata?.role !== 'admin') return redirect('/restricted')
```

Do not add any data-fetching before this block.

---

## Navigation layout

The `AppLayout` renders the top navigation with links to the app areas.

```typescript
// Pseudocode — adapt to your templating/component syntax
<nav>
  <a href="/app">Search</a>
  <a href="/app/saved">Saved</a>
  <a href="/app/deleted">Deleted</a>
  <a href="/app/catalogue">Catalogue</a>
  <LogoutButton />
</nav>
```

---

## Component hydration rules

| Priority    | When to use                                                         |
|-------------|---------------------------------------------------------------------|
| Immediate   | Components that must be interactive on first paint (search form)    |
| Lazy/visible| Components below the fold (saved list, catalogue grid)              |
| Idle        | Non-critical enhancements                                           |
| Client-only | Avoid — justify with a comment if used                              |

Every immediately-hydrated component should have a comment explaining why it
needs immediate hydration.

---

## Passing data from SSR to client components

Pass minimal, serialisable props only. Never pass database client instances.

```typescript
// ✅ Fetch once in SSR, pass minimal props to the interactive component
const session = await getServerSession(request)
// (admin gate already checked above)

// Pass only the JWT — the component calls the API directly
<SearchForm jwt={session.access_token} />
```

The interactive component uses the JWT to call the API server.
The SSR page does not pre-fetch search data.

---

## Environment variables

```md
# Available in SSR AND browser (prefix convention varies by framework)
PUBLIC_API_URL             ← API server base URL
PUBLIC_AUTH_URL            ← Auth provider public URL (if needed)
PUBLIC_AUTH_ANON_KEY       ← Auth provider public key (if needed)

# Available in SSR only (never exposed to browser)
AUTH_URL                   ← Auth provider URL for server-side session validation
AUTH_SECRET_KEY            ← Auth provider secret for server-side validation
```

> Adjust environment variable names and `PUBLIC_` prefix to your framework's conventions.
> Non-public variables must never appear in any browser-accessible file.

---

## Constants reference (template)

```typescript
// src/lib/constants.ts
export const FILTER_CATEGORIES = ['CategoryA', 'CategoryB', 'CategoryC'] as const
export type FilterCategory = typeof FILTER_CATEGORIES[number]

export const FILTER_TAGS = [
  'tag-a', 'tag-b', 'tag-c',   // replace with your domain tags
] as const

// Storage / CDN URL helpers (if applicable)
const STORAGE_BASE = `${import.meta.env.PUBLIC_STORAGE_URL}/public`
export const itemImageUrl = (slug: string) => `${STORAGE_BASE}/images/${slug}.jpg`
```
