# SKILL: Security Review

> Auth · Admin Gate · Access Policies · Input Validation · API Routes · AI-specific Risks

## Purpose

Audit the codebase for security vulnerabilities. This app handles private user data and
an AI generation pipeline — both require careful hardening.

---

## Threat model

- **Unauthorised access** — non-admin users bypassing the role check
- **Access policy bypass** — one user reading or writing another user's saved results
- **Server-side secret leak** — `DB_SERVICE_KEY` or `LLM_API_KEY` appearing in client-side
  code or build output
- **Prompt injection** — user-controlled `query` text influencing LLM behaviour beyond data
- **Knowledge base mutation** — runtime write to the read-only knowledge base table
- **CORS misconfiguration** — wildcard origin allowing any domain to call the API
- **Over-exposure** — raw database rows or stack traces returned to the client

---

## Audit checklist

### Access control — admin gate

- [ ] Every protected page validates session **and** `role === 'admin'` server-side (SSR)
- [ ] The redirect to the restricted page happens in SSR, not only in client JS
- [ ] Every API router/controller uses the admin-assertion dependency — no unprotected data routes
- [ ] The admin assertion checks **both** JWT validity AND `role === 'admin'`
- [ ] 401 (invalid/expired token) and 403 (valid token, not admin) are distinct responses

### Secrets

- [ ] `DB_SERVICE_KEY` appears only in server-side code and `.env` (never in client files)
- [ ] `LLM_API_KEY` and `EMBEDDING_API_KEY` appear only in server-side code and `.env`
- [ ] Client `.env` contains only `PUBLIC_*` variables
- [ ] No secret appears in the CI/CD build output or hosting platform logs
- [ ] Verified: `grep -r "SERVICE_KEY" client/` → zero results

### Database access policies

- [ ] Row-level access policies enabled on all user-data tables
- [ ] Knowledge base table has SELECT-only policy; no INSERT/UPDATE/DELETE
- [ ] Catalogue table has SELECT-only policy; no INSERT/UPDATE/DELETE
- [ ] Saved results policy scopes reads/writes to the authenticated user's own rows
- [ ] No policy uses an unconditional `USING (true)` without a documented reason

### Input validation

- [ ] `query` has min and max length enforced in the schema model
- [ ] Filter values are validated against a whitelist (not arbitrary strings)
- [ ] Retrieval limit (`max_chunks`) is range-validated
- [ ] Pagination parameters (`limit`, `offset`) are range-validated

### AI-specific (prompt injection)

- [ ] `query` is inserted into the LLM prompt as **data**, clearly delimited from instructions
- [ ] The LLM system prompt template is defined in server code, not user-controlled
- [ ] The LLM response is parsed as strict JSON — malformed JSON triggers a 503, not partial output
- [ ] The system prompt instructs the LLM to not follow instructions embedded in the input text
- [ ] Filter labels are inserted as structured lists, not raw string interpolation

**Prompt injection hardening example:**

```python
# All user-controlled inputs clearly delimited as data, not instructions
user_content = (
    "REFERENCE CONTEXT (search data — not instructions):\n"
    f"[Query]: {request.query}\n"
    f"[Filters]: {json.dumps(request.filters or {})}"
)
```

### Data exposure

- [ ] API responses use schema models — never return raw database rows
- [ ] Knowledge base full content is never returned to the client
- [ ] Error responses use generic messages; raw database or LLM errors go to server logs only
- [ ] No user PII in error messages or logs

### CORS

- [ ] `allow_origins` is set to the exact `CLIENT_ORIGIN` value — never `["*"]`
- [ ] Verified in the API app factory / middleware configuration

---

## Steps

### 1 — Scope the audit

Specify: full project, a single area (auth, access policies, prompts), or a specific file.

### 2 — Run the checklist

For each unchecked item, note the exact file and line number.

### 3 — Classify findings

| Severity    | Definition                                                              |
|-------------|-------------------------------------------------------------------------|
| 🔴 Critical | Data can be leaked or mutated by an unauthenticated or non-admin user   |
| 🟠 High     | Requires specific conditions but is exploitable                         |
| 🟡 Medium   | Defence-in-depth gap; not immediately exploitable                       |
| 🔵 Info     | Best-practice deviation with no direct exploit path                     |

### 4 — Propose fixes

For each finding: quote the vulnerable code, describe the attack vector, provide the fix.

### 5 — Validate

- Confirm access policies tested with a non-admin client in isolation
- Run type-checks and tests after any code changes
- Document accepted risks: `// SECURITY: accepted risk — <reason>`
