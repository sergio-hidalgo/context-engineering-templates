# AGENTS.md — [Project Name] (Root)

This file is the **single source of truth** for all agents working anywhere in this monorepo.
All sub-folder `AGENTS.md` files extend this one — never contradict it.
Read this file completely before reading any sub-folder `AGENTS.md`.

---

## [READ FIRST] Key shared files

- `/workspace/skills/database-schema.md`  → full DB schema, access policies, vector config, storage
- `/workspace/skills/api-contract.md`     → complete REST contract between client and server
- `/workspace/skills/search-domain.md`    → domain vocabulary, search logic, RAG rules, AI prompts

---

## Project overview

**[Project Name]** is a [brief description of the tool and its purpose].

It is intended for [audience description — e.g. internal team, admin users, practitioners].
The tool is **not publicly accessible** — access is gated by role.

The AI pipeline uses **[LLM name, e.g. Claude Sonnet]** as the language model,
with **[vector DB technology, e.g. pgvector on a managed PostgreSQL host]** as the semantic
search layer over indexed knowledge base fragments.

> Replace this section with your project's actual description. Avoid vague language —
> be explicit about what the tool does and what it deliberately does NOT do.

---

## Monorepo topology

```md
[project-name]/
├── AGENTS.md                         ← you are here (root, read by ALL agents first)
├── workspace/skills/                 ← shared knowledge: read by both client and server agents
│   ├── database-schema.md            ← always-on shared skill
│   ├── api-contract.md               ← always-on shared skill
│   ├── search-domain.md              ← always-on shared skill
│   ├── code-refactoring/SKILL.md     ← callable shared skill
│   ├── logic-optimization/SKILL.md   ← callable shared skill
│   ├── security-review/SKILL.md      ← callable shared skill
│   └── db-query-optimizer/SKILL.md   ← callable shared skill
├── client/                           ← Frontend (e.g. Vercel / CDN)
│   ├── AGENTS.md                     ← extends this file; client-specific rules
│   └── workspace/skills/
│       ├── frontend-patterns/SKILL.md  ← callable client skill
│       ├── auth-client/SKILL.md        ← callable client skill
│       └── ui-components/SKILL.md      ← callable client skill
└── server/                           ← Backend API (e.g. Railway / Fly.io / Render)
    ├── AGENTS.md                     ← extends this file; server-specific rules
    └── workspace/skills/
        ├── server-patterns/SKILL.md    ← callable server skill
        └── search-engine/SKILL.md      ← callable server skill
```

> **Always-on skills** are loaded automatically when working in their area.
> **Callable skills** are loaded only when explicitly requested by the user
> (e.g. "apply the code refactoring skill" or "use the search engine skill").

---

## Access model (critical — enforce everywhere)

[Project Name] is **not publicly accessible**. Access is gated by a role stored in the
auth provider's user metadata:

```json
{ "role": "admin" }   // full access to all app areas
{ "role": "user" }    // redirected to a restricted-access informational page
```

- Only `admin` users may access protected routes (e.g. `/app/*`)
- Non-admin authenticated users land on a static informational page
- Unauthenticated visitors are redirected to `/login`
- **There is no self-registration** — accounts are created manually by an administrator

The role check must be enforced **server-side** (in the frontend SSR layer and in the API)
— never rely solely on client-side UI guards.

> Adjust role names, route prefixes, and registration policy to match your project.

---

## App areas

| Area       | Route              | Purpose                                                         |
|------------|--------------------|-----------------------------------------------------------------|
| Search     | `/app`             | Natural language search → AI retrieval → result display         |
| Saved      | `/app/saved`       | Browse and view previously saved search results                 |
| Deleted    | `/app/deleted`     | Browse and restore soft-deleted results (trash / bin)           |
| Catalogue  | `/app/catalogue`   | Browse the indexed knowledge base catalogue                     |

> Rename routes, areas, and purposes to match your project. The four-area structure
> (search, saved, deleted, catalogue) is a recommended default, not a hard constraint.

---

## Domain vocabulary (NEVER rename these in code, comments, UI, or docs)

| Term         | Meaning                                                              |
|--------------|----------------------------------------------------------------------|
| `item`       | A single unit in the knowledge base (replace with your domain noun) |
| `fragment`   | A text chunk from the knowledge base used for RAG retrieval          |
| `result`     | An AI-generated response returned by the search pipeline             |
| `saved`      | A result the user has explicitly chosen to keep                      |
| `deleted`    | A result soft-deleted into the trash bin (recoverable)               |
| `catalogue`  | The browsable index of knowledge base items                          |
| `query`      | The natural-language input submitted by the user                     |
| `source`     | A document or book in the knowledge base                             |

> Replace these placeholder terms with your actual domain vocabulary.
> Once defined, these identifiers must be used consistently in code, UI, and docs.

---

## Auth flow (crosses both layers — follow exactly)

```md
1. User visits /login → signs in via [auth provider] with email + password
2. Auth provider stores JWT in httpOnly cookie (server-side managed)
3. Frontend SSR page reads cookie → checks session + user role
4. If role !== 'admin' → redirect to /restricted
5. If role === 'admin' → render the app page
6. Client-side components call the API: Authorization: Bearer <jwt>
7. API validates JWT with [auth provider] service credentials → asserts role === 'admin'
8. API resolves user identity from JWT — never from request body
```

---

## Deployment topology

| Layer    | Platform          | Notes                                              |
|----------|-------------------|----------------------------------------------------|
| Client   | [e.g. Vercel]     | SSR hybrid output, edge-compatible                 |
| Server   | [e.g. Railway]    | [Language + runtime], auto-deploy on git push      |
| Database | [e.g. Supabase]   | Managed PostgreSQL + vector extension              |
| Storage  | [e.g. Supabase]   | One or more buckets for media                      |

---

## Shared mandatory constraints

- NEVER commit secrets or `.env` files
- NEVER install new dependencies without explicit approval
- NEVER modify already-applied database migration files — always create a new one
- NEVER write to the knowledge base table at runtime — it is populated offline only
- NEVER bypass the admin role check — enforce in both the client SSR layer and the API
- NEVER use domain vocabulary in alternative or inconsistent ways
- ALWAYS use the project's designated package manager (see client and server AGENTS.md)
- ALWAYS draft a written plan before modifying files
- ALWAYS propose (do not execute) commit messages for completed tasks

---

## Technical debt & temporary workarounds

> Document any known shortcuts, temporary hacks, or deferred refactors here.
> Include the file, function name, and what must replace it.

---

## Available shared skills

| Skill                                           | Trigger                                                        | Mode     |
|-------------------------------------------------|----------------------------------------------------------------|----------|
| `workspace/skills/database-schema.md`           | Any DB schema, migration, or storage work                      | Always   |
| `workspace/skills/api-contract.md`              | Any endpoint design, contract change, or client↔server work   | Always   |
| `workspace/skills/search-domain.md`             | Any search, retrieval, or AI pipeline work                     | Always   |
| `workspace/skills/code-refactoring/SKILL.md`    | Architecture issues, large files, poor separation of concerns  | Callable |
| `workspace/skills/logic-optimization/SKILL.md`  | Slow renders, pipeline latency, unnecessary re-renders         | Callable |
| `workspace/skills/security-review/SKILL.md`     | Auth flows, role checks, access policies, input validation     | Callable |
| `workspace/skills/db-query-optimizer/SKILL.md`  | Slow queries, missing indexes, over-fetching                   | Callable |
