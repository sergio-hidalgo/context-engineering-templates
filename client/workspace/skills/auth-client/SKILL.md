# SKILL: Auth Client

> Auth Provider · httpOnly Cookies · Admin Gate · JWT Forwarding · Session Management

## Purpose

Guide correct implementation of authentication in the client.
The auth provider is the only authentication mechanism.
The client enforces the admin gate in SSR before rendering any protected page.
Load this skill for any auth-related work.

---

## Two-client architecture (mandatory)

| Client           | Location                      | Used for                                         |
|------------------|-------------------------------|--------------------------------------------------|
| Browser client   | `src/lib/auth-client.[ext]`   | Interactive components: auth state, sign-in/out  |
| Server client    | Created inline in SSR pages   | SSR pages: session validation + admin gate       |

**These two clients must never be mixed.** The browser client cannot read httpOnly cookies.
The server client is created fresh in each SSR page — it is not a singleton.

---

## Browser client singleton

```typescript
// src/lib/auth-client.[ext]
// Adapt to your auth provider's browser SDK

import { createBrowserClient } from '[auth-provider]/browser'

export const authClient = createBrowserClient(
  import.meta.env.PUBLIC_AUTH_URL,
  import.meta.env.PUBLIC_AUTH_ANON_KEY
)
```

Import this in interactive/client-side components only. Never import it in SSR server code.

---

## Login page (SSR)

```typescript
// src/pages/login.[ext] — pseudocode, adapt to your framework + auth provider

// Server-side: redirect already-authenticated users
const session = await getServerSession(request)
if (session) {
  const role = session.user.metadata?.role
  return redirect(role === 'admin' ? '/app' : '/restricted')
}

// Render the login form
render(<PublicLayout><LoginForm /></PublicLayout>)
```

---

## Login form (interactive component)

```typescript
// src/[interactive]/LoginForm.[ext] — pseudocode

import { authClient } from '@/lib/auth-client'

async function handleSubmit(email: string, password: string) {
  const { error } = await authClient.signInWithPassword({ email, password })
  if (error) {
    setError('Invalid credentials. Please try again.')
    return
  }
  // Hard redirect — triggers SSR to read the new httpOnly session cookie
  window.location.href = '/app'
}
```

---

## Logout

```typescript
// In any interactive component (e.g. nav logout button)
import { authClient } from '@/lib/auth-client'

async function handleLogout() {
  await authClient.signOut()
  window.location.href = '/login'  // hard redirect clears SSR cookie
}
```

---

## JWT forwarding to the API server

The interactive components retrieve the current session JWT and forward it to the API.
This is centralised in `src/lib/api.[ext]`.

```typescript
// src/lib/api.[ext]
import { authClient } from '@/lib/auth-client'

const API_BASE = import.meta.env.PUBLIC_API_URL

async function getAuthHeader(): Promise<{ Authorization: string }> {
  const session = await authClient.getSession()
  if (!session) {
    window.location.href = '/login'
    throw new Error('No active session')
  }
  return { Authorization: `Bearer ${session.access_token}` }
}

export async function apiGet<T>(path: string): Promise<T> {
  const auth = await getAuthHeader()
  const res = await fetch(`${API_BASE}${path}`, { headers: auth })
  if (res.status === 401) { window.location.href = '/login'; throw new Error() }
  if (res.status === 403) { window.location.href = '/restricted'; throw new Error() }
  if (!res.ok) throw new Error(await res.text())
  return res.json()
}

export async function apiPost<T>(path: string, body: unknown): Promise<T> {
  const auth = await getAuthHeader()
  const res = await fetch(`${API_BASE}${path}`, {
    method: 'POST',
    headers: { ...auth, 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  })
  if (res.status === 401) { window.location.href = '/login'; throw new Error() }
  if (res.status === 403) { window.location.href = '/restricted'; throw new Error() }
  if (!res.ok) throw new Error(await res.text())
  return res.json()
}

export async function apiPatch<T>(path: string, body: unknown): Promise<T> {
  const auth = await getAuthHeader()
  const res = await fetch(`${API_BASE}${path}`, {
    method: 'PATCH',
    headers: { ...auth, 'Content-Type': 'application/json' },
    body: JSON.stringify(body),
  })
  if (!res.ok) throw new Error(await res.text())
  return res.json()
}

export async function apiDelete<T>(path: string): Promise<T> {
  const auth = await getAuthHeader()
  const res = await fetch(`${API_BASE}${path}`, {
    method: 'DELETE',
    headers: auth,
  })
  if (!res.ok) throw new Error(await res.text())
  return res.json()
}
```

---

## Auth state in a reactive store (for interactive components)

```typescript
// src/store/auth.store.[ext] — example using Zustand, adapt to your state library

import { create } from 'zustand'
import { authClient } from '@/lib/auth-client'

interface AuthState {
  userId: string | null
  email: string | null
  isAdmin: boolean
  setSession: (user: { id: string; email: string; role: string } | null) => void
}

export const useAuthStore = create<AuthState>((set) => ({
  userId: null,
  email: null,
  isAdmin: false,
  setSession: (user) => set(
    user
      ? { userId: user.id, email: user.email, isAdmin: user.role === 'admin' }
      : { userId: null, email: null, isAdmin: false }
  ),
}))

// Register listener ONCE — in the app shell layout, not per-component
authClient.onAuthStateChange((_event, session) => {
  useAuthStore.getState().setSession(
    session ? {
      id: session.user.id,
      email: session.user.email,
      role: session.user.metadata?.role ?? 'user',
    } : null
  )
})
```

---

## Account management

User accounts are created **manually** by an administrator — there is no self-registration flow.

Typical manual steps (adapt to your auth provider's admin UI):

1. Open the auth provider dashboard → Users → Add user
2. Set email + password
3. Set `role: "admin"` in user metadata

**Never implement a self-registration flow.**

---

## Security checklist (auth-specific)

- [ ] Every protected page checks both session existence AND `role === 'admin'` in SSR
- [ ] JWT is forwarded via `Authorization` header — never in URL params or request body
- [ ] Only public-safe keys appear in browser-accessible files
- [ ] `localStorage` is not used for tokens — httpOnly cookie session only
- [ ] Auth state listener is registered once at app shell level, not per component
- [ ] 401 and 403 responses from the API redirect the user to the correct page
- [ ] Logout performs a hard redirect (not just a client-side state clear)
