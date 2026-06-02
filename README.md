# context-engineering-templates

> A structured system of `AGENTS.md` and `SKILL.md` files for giving AI coding agents persistent, layered knowledge about your monorepo — so they write correct code from the first prompt.

---

## What this is

This repository contains a set of generic, reusable context engineering templates for monorepo applications with a **client**, **server**, and **cloud database**. The templates are designed for apps that follow a four-area structure: a natural language **Search** area (AI/RAG-powered), a **Saved** area (user-kept results), a **Deleted** area (soft-delete trash with restore), and a **Catalogue** area (browsable knowledge base index).

Every file is framework-agnostic and filled with `[bracketed placeholders]`. You copy, fill in, and own it.

---

## Background: Why context engineering?

AI coding agents have no persistent memory. Every time you open a file, the agent starts fresh — it doesn't know your schema, your API contract, your design tokens, or the constraints you enforce everywhere. Without structured context it makes plausible-looking mistakes: wrong table names, missing auth checks, leaked secrets, inconsistent UI strings.

**Context engineering** solves this by encoding project knowledge into files that live alongside your code. The agent reads them before touching anything.

Two primitives:

- **`AGENTS.md`** — the agent's constitution for a given area of the repo. Declares what the project is, how it's structured, the mandatory constraints, and which skills to load.
- **`SKILL.md`** — a focused reference for one specific concern (database schema, API contract, auth patterns, etc.). Skills are either **always-on** (loaded automatically) or **callable** (loaded on explicit request).

---

## Repo structure

The folder structure here mirrors exactly how the files should sit inside your project once copied. There is no build step or install — you copy folders directly.

```bash
context-engineering-templates/
│
├── README.md                                ← you are here
│
├── AGENTS.md                                ← always-on: root constitution
├── workspace/
│   └── skills/
│       ├── database_schema_root.md          ← always-on: DB schema, policies, migrations
│       ├── api_contract_root.md             ← always-on: full REST contract
│       ├── search_domain_root.md            ← always-on: RAG rules, LLM prompts
│       ├── code-refactoring/
│       │   └── SKILL.md                     ← callable: architecture, modularisation
│       ├── logic-optimization/
│       │   └── SKILL.md                     ← callable: perf, latency, renders
│       ├── security-review/
│       │   └── SKILL.md                     ← callable: auth audit, access policies
│       └── db-query-optimizer/
│           └── SKILL.md                     ← callable: slow queries, indexes, N+1
│ 
├── client/                                  ← files that live inside client/
│   ├── AGENTS.md                            ← always-on: client constitution
│   └── workspace/
│       └── skills/
│           ├── frontend-patterns/
│           │   └── SKILL.md                 ← callable: SSR/hybrid, routing, hydration
│           ├── auth-client/
│           │   └── SKILL.md                 ← callable: login, JWT forwarding, session
│           └── ui-components/
│               └── SKILL.md                 ← callable: design tokens, components, strings
│
└── server/                                  ← files that live inside server/
    ├── AGENTS.md                            ← always-on: server constitution
    └── workspace/
        └── skills/
            ├── server-patterns/
            │   └── SKILL.md                 ← callable: routers, middleware, error handling
            └── search-engine/
                └── SKILL.md                 ← callable: RAG pipeline, embeddings, LLM call
```

---

## File inventory

### Root — 8 files

| File                                           | Mode     | Purpose                                                                                               |
|------------------------------------------------|----------|-------------------------------------------------------------------------------------------------------|
| `AGENTS.md`                                    | Always   | Project overview, monorepo topology, access model, auth flow, domain vocab, shared constraints,       |
| `workspace/skills/database_schema_root.md`     | Always   | Table definitions, vector index config, access policies, storage buckets, migration conventions       |
| `workspace/skills/api_contract_root.md`        | Always   | All REST endpoints, request/response schemas, result lifecycle diagram, error format, change protocol |
| `workspace/skills/search_domain_root.md`       | Always   | Knowledge base taxonomy, retrieval rules, chunk reassembly algorithm, LLM prompt template             |
| `workspace/skills/code-refactoring/SKILL.md`   | Callable | Smell thresholds, canonical client + server layouts, atomic extract steps, validation checklist       |
| `workspace/skills/logic-optimization/SKILL.md` | Callable | Bottleneck classification, latency budgets per pipeline stage, render optimisation patterns           |
| `workspace/skills/security-review/SKILL.md`    | Callable | Full audit checklist: admin gate, secrets, access policies, prompt injection, CORS, data exposure     |
| `workspace/skills/db-query-optimizer/SKILL.md` | Callable | Query analysis, over-fetch fixes, stored procedure pattern for vector search, index checklist         |

### Client — 4 files

| File                                                 | Mode     | Purpose                                                                                |
|------------------------------------------------------|----------|----------------------------------------------------------------------------------------|
| `client/AGENTS.md`                                   | Always   | Client-specific layout, dev commands, component model, page map, mandatory constraints |
| `client/workspace/skills/frontend-patterns/SKILL.md` | Callable | SSR/hybrid output modes, full project structure, hydration rules, env var conventions  |
| `client/workspace/skills/auth-client/SKILL.md`       | Callable | Browser/server client split, login form, JWT forwarding wrapper, security checklist    |
| `client/workspace/skills/ui-components/SKILL.md`     | Callable | Design token system, component patterns, search form breakdown, UI string table        |

### Server — 3 files

| File                                               | Mode     | Purpose                                                                                        |
|----------------------------------------------------|----------|------------------------------------------------------------------------------------------------|
| `server/AGENTS.md`                                 | Always   | Server layout, dev commands, auth assertion dependency, core RAG pipeline overview, env vars   |
| `server/workspace/skills/server-patterns/SKILL.md` | Callable | App factory, settings model, admin dependency, router patterns, Pydantic/schema models, errors |
| `server/workspace/skills/search-engine/SKILL.md`   | Callable | Full RAG pipeline implementation, embedding query builder, vector search, LLM call wrapper     |

---

## How to use these templates

### 1. Copy the folders into your project

```bash
# Copy root-level files
cp -r context-engineering-templates/AGENTS.md                your-project/AGENTS.md
cp -r context-engineering-templates/workspace/               your-project/workspace/

# Copy client files
cp -r context-engineering-templates/client/AGENTS.md         your-project/client/AGENTS.md
cp -r context-engineering-templates/client/workspace/         your-project/client/workspace/

# Copy server files
cp -r context-engineering-templates/server/AGENTS.md         your-project/server/AGENTS.md
cp -r context-engineering-templates/server/workspace/         your-project/server/workspace/
```

### 2. Fill in every `[bracketed placeholder]`

Open `AGENTS.md` first — it's the most important file and sets the vocabulary for everything else. Work through each file in this order:

1. `AGENTS.md` — project name, description, access model, domain vocabulary, deployment topology
2. `workspace/skills/database_schema_root.md` — real table names, columns, policies
3. `workspace/skills/api_contract_root.md` — actual endpoints and field names
4. `workspace/skills/search_domain_root.md` — your taxonomy, filter dimensions, LLM prompt language
5. `client/AGENTS.md` — framework name, commands, design tokens, page routes
6. `server/AGENTS.md` — language, runtime, framework, commands, env var names

The callable skills (`SKILL.md` files) are more structural and need less customisation — mostly updating any reference to table names, framework-specific tool commands, and type-check invocations.

### 3. Configure your AI coding agent

Most agents (Claude Code, Cursor, Windsurf, GitHub Copilot Workspace) will automatically read `AGENTS.md` when it is present at the root of the workspace. Verify this in your agent's documentation.

For Claude Code specifically:

- The root `AGENTS.md` is read automatically
- Sub-folder `AGENTS.md` files are read when the agent navigates into that directory
- Callable skills are loaded when you explicitly ask: *"apply the security review skill"*, *"use the search engine skill"*

---

## The always-on vs callable distinction

**Always-on** skills are referenced in the `[READ FIRST]` section of each `AGENTS.md`. They are unconditionally loaded before the agent touches any code in that area. They contain the minimum knowledge needed to avoid critical mistakes — wrong schema, wrong API contract, wrong domain terms.

**Callable** skills are loaded only on explicit request. They contain deep expertise that is only needed for specific tasks. Loading them unconditionally would bloat the context window and reduce the quality of every other response.

A callable skill is invoked by saying:

- *"Apply the code refactoring skill to this module"*
- *"Run a security review on the auth flow"*
- *"Use the search engine skill to implement the RAG pipeline"*

The skill name in the request should match the folder name under `workspace/skills/`.

---

## File naming convention for callable skills

Inside the callable skill folders, the file is always named `SKILL.md` — this is the filename your agent references when you invoke a skill by its folder name.

---

## What the app structure covers

These templates are opinionated about the four-area app structure:

| Area      | Route (default)  | Description                                                             |
|-----------|------------------|-------------------------------------------------------------------------|
| Search    | `/app`           | Natural language query → vector search → LLM synthesis → result display |
| Saved     | `/app/saved`     | Results the user has explicitly kept, with notes and filtering          |
| Deleted   | `/app/deleted`   | Soft-deleted results with restore and permanent-delete lifecycle        |
| Catalogue | `/app/catalogue` | Read-only browsable index of the knowledge base                         |

The result lifecycle (search → save → soft-delete → restore or hard-delete) is codified in the API contract skill as a state machine, so the agent implements all transitions correctly by default.

---

## Adapting to your stack

Every technology reference is a placeholder. The templates currently reference generic patterns for:

| Concern                  | Placeholder                              | Common choices                       |
|--------------------------|------------------------------------------|--------------------------------------|
| Frontend framework       | `[Framework, e.g. Astro 5 / Next.js 14]` | Astro, Next.js, SvelteKit, Nuxt      |
| UI library               | `[UI library, e.g. React / Svelte]`      | React, Svelte, Vue                   |
| CSS approach             | `[CSS approach, e.g. Tailwind CSS v4]`   | Tailwind, UnoCSS, CSS Modules        |
| Component library        | `[component library, e.g. shadcn/ui]`    | shadcn/ui, Radix, Mantine            |
| State management         | `[State library, e.g. Zustand]`          | Zustand, Jotai, Pinia, Valtio        |
| Backend language         | `[Language + version, e.g. Python 3.12]` | Python, TypeScript/Node, Go          |
| Backend framework        | `[Framework, e.g. FastAPI]`              | FastAPI, Express, Hono, Elysia       |
| Package manager (server) | `[pm, e.g. uv]`                          | uv, poetry, pip, npm                 |
| Auth provider            | `[auth provider]`                        | Supabase Auth, Auth.js, Clerk, Lucia |
| Database                 | `[e.g. Supabase]`                        | Supabase, Neon, PlanetScale, RDS     |
| Vector extension         | `[vector DB technology]`                 | pgvector, Pinecone, Weaviate, Qdrant |
| Embedding model          | `[embedding model]`                      | OpenAI, Cohere, Voyage, local models |
| LLM                      | `[LLM name, e.g. Claude Sonnet]`         | Claude, GPT-4o, Gemini, Llama        |
| Hosting (client)         | `[e.g. Vercel]`                          | Vercel, Netlify, Cloudflare Pages    |
| Hosting (server)         | `[e.g. Railway]`                         | Railway, Fly.io, Render, Cloud Run   |

---

## Further reading

### Anthropic Skills Library

**[github.com/anthropics/skills](https://github.com/anthropics/skills)**

The official Anthropic collection of SKILL.md files for Claude Code. Covers document creation (Word, PDF, PowerPoint, Excel), data analysis, frontend design, and more. Production-tested skills you can drop directly into your `workspace/skills/` folder or use as reference when writing your own.

### Awesome Claude Code Subagents

**[github.com/VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)**

A community-curated list of specialised Claude Code subagents for tasks like code review, test generation, documentation, and refactoring. A useful source of callable skill ideas you can adapt to your own system.

---

## Contributing

If you adapt these templates for a specific stack (Next.js + Prisma, SvelteKit + Drizzle, etc.) and want to share the filled-in version, PRs are welcome. Please keep one folder per stack variant and preserve the `[placeholder]` comments for anything that remains project-specific.

---

## Licence

MIT — copy freely, adapt without restriction.
