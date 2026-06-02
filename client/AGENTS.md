# AGENTS.md — [Project Name] Client

This file extends the root `AGENTS.md`. **Read the root file first**, then apply the rules below.

---

## [READ FIRST] Key files

- `../../AGENTS.md`                              → root: project overview, access model, auth flow, domain vocab
- `../../workspace/skills/database-schema.md`    → DB schema reference
- `../../workspace/skills/api-contract.md`       → REST endpoints this client consumes from the server
- `../../workspace/skills/search-domain.md`      → search logic, AI pipeline, domain taxonomy
- `/design/DESIGN.md`                            → design system (if applicable)
- `/design/GUIDELINES.md`                        → colour tokens and typography values (if applicable)

---

## Commands

```bash
# Replace with your actual dev commands
pnpm run dev        # Dev server (e.g. localhost:3000 / localhost:4321)
pnpm run build      # Production build → ./dist/
pnpm run preview    # Preview production build locally
pnpm run check      # Type checking
pnpm run lint       # Linter
pnpm run test       # Test runner (if configured)
```

> Update these commands to match your actual toolchain.

---

## Architecture

**[Frontend framework, e.g. Astro 5 / Next.js 14 / SvelteKit]** with **[UI library, e.g.
React / Svelte]** islands/components, **[CSS approach, e.g. Tailwind CSS v4]**, and
**[component library, e.g. shadcn/ui]**.

### Component model

- **Server-rendered components** — layout, static content, SSR-rendered pages
- **Interactive components** — all interactive UI, hydrated client-side
- **Shared UI library** — component primitives (e.g. shadcn/ui); add with the appropriate CLI command
- **Utility function** — class merging utility (e.g. `cn()` via `clsx` + `tailwind-merge`)
- Path alias `@/*` → `./src/*`

### Page map

```md
/                         ← static landing / login redirect
/login                    ← SSR auth page (email + password)
/restricted               ← static informational page for non-admin authenticated users
/app                      ← SSR + interactive island: search (ADMIN ONLY)
/app/saved                ← SSR + interactive island: browse saved results (ADMIN ONLY)
/app/deleted              ← SSR + interactive island: browse deleted results (ADMIN ONLY)
/app/catalogue            ← SSR + interactive island: browse catalogue (ADMIN ONLY)
```

> Add, rename, or remove routes to match your project.

### Admin gate pattern (apply to EVERY protected page)

```typescript
// Pseudocode — adapt to your SSR framework and auth provider
const session = await getSession(request)

// Gate 1: must be authenticated
if (!session) return redirect('/login')

// Gate 2: must be admin
const role = session.user.metadata?.role
if (role !== 'admin') return redirect('/restricted')
```

This pattern must appear at the top of every protected page, before any data-fetching.
No exceptions.

### State management

- **[State library, e.g. Zustand / Jotai / Pinia]** stores for client-side session state
- Store files: `src/store/`
- **Never use `localStorage`** for auth tokens — use httpOnly cookies managed by the auth provider
- **Never write database queries in the client** — all data goes through the API server

### Calling the API server

```typescript
// src/lib/api.ts — adapt to your auth provider's token retrieval
const API_BASE = import.meta.env.PUBLIC_API_URL

export async function apiGet<T>(path: string): Promise<T> {
  const token = await getSessionToken()   // retrieve JWT from auth provider
  const res = await fetch(`${API_BASE}${path}`, {
    headers: { Authorization: `Bearer ${token}` },
  })
  if (res.status === 401) redirect('/login')
  if (res.status === 403) redirect('/restricted')
  if (!res.ok) throw new Error(await res.text())
  return res.json()
}

export async function apiPost<T>(path: string, body: unknown): Promise<T> {
  const token = await getSessionToken()
  const res = await fetch(`${API_BASE}${path}`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${token}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify(body),
  })
  if (res.status === 401) redirect('/login')
  if (res.status === 403) redirect('/restricted')
  if (!res.ok) throw new Error(await res.text())
  return res.json()
}
```

### Styling

- [CSS approach] loaded as [Vite plugin / PostCSS / other]
- Theme tokens defined in `src/styles/global.css`
- **ALWAYS use the design tokens defined in your design system — never introduce arbitrary colour values**

#### Design tokens (template — replace with your actual tokens)

```md
[Primary]    #------   primary actions, nav, headers
[Dark]       #------   all body text
[Secondary]  #------   hover states, interactive transitions
[Warm]       #------   feature cards, soft backgrounds
[Light]      #------   main app background canvas
```

> Define your token table here. Reference tokens by name everywhere in the codebase.

---

## Mandatory constraints

- NEVER use `localStorage` for auth tokens
- NEVER write database queries in client code — always use `src/lib/api.ts`
- NEVER expose server-only secrets (service role keys, API keys) in any client file
- NEVER skip the admin gate on any protected page
- NEVER introduce arbitrary colour values — always use design tokens
- ALWAYS use TypeScript strict mode — no `any` without a justifying comment
- ALWAYS use UI strings in the project's language, matching domain vocabulary from root `AGENTS.md`

---

## Expected workflow

1. Read root `AGENTS.md` and the [READ FIRST] files above
2. Load the relevant skill from `workspace/skills/` before writing code
3. Draft a written plan and share it before modifying files
4. Make atomic, single-responsibility commits
5. Propose (do not execute) the commit message for each completed task

---

## Available client skills

| Skill                                                 | Trigger                                                               | Mode     |
|-------------------------------------------------------|-----------------------------------------------------------------------|----------|
| `workspace/skills/frontend-patterns/SKILL.md`         | New pages, layouts, routing, SSR output mode, component hydration     | Callable |
| `workspace/skills/auth-client/SKILL.md`               | Login, session, admin gate, JWT forwarding to API                     | Callable |
| `workspace/skills/ui-components/SKILL.md`             | New UI components, design token usage, component library, UI strings  | Callable |

Plus all shared skills from `../../workspace/skills/`.
