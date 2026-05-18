---
name: vercel-react-best-practices
description: Apply current React + Vercel ecosystem conventions when generating or refactoring code — server components, suspense boundaries, data fetching, caching, error boundaries, and the React 19+ patterns Vercel guides developers toward. Use when writing React on Next.js / Vercel, when reviewing such code, or when the user is migrating from older patterns (CRA, pages router, useEffect-fetching).
---

# vercel-react-best-practices

Vercel's stack (Next.js App Router + React Server Components + Edge / Node runtimes) has its own opinions. Following them produces faster, more maintainable apps. This skill keeps the agent aligned with those opinions.

## When to use

- Writing or modifying React code in a Next.js App Router project.
- Reviewing PRs touching `app/`, server actions, or `loading.tsx` / `error.tsx`.
- The user is migrating from Pages Router, Create React App, or a vanilla React SPA.
- The user asks "what's the right way to fetch / cache / mutate in Next.js?".

## When NOT to use

- Plain React (Vite, Webpack SPA) without Next.js — most conventions still apply but the runtime story is different.
- React Native — use `vercel-react-native-skills`.

## Core conventions

### Server components by default

Use server components unless the file actually needs `useState`, `useEffect`, browser APIs, or event handlers. Mark client islands with `"use client"` at the top of the file, and keep them small and leaf-like.

### Data fetching

- **Server components fetch directly.** `await fetch(...)` inside the component. No useEffect, no loading state.
- **Cache deliberately.** `fetch` is cached by default. Pass `{ cache: 'no-store' }` for dynamic data; pass `{ next: { revalidate: 60 } }` for ISR-style caching.
- **Mutations use Server Actions.** Forms `action={myServerAction}`. Avoid creating REST endpoints for in-app mutations.

### Streaming with Suspense

Wrap slow data sections in `<Suspense fallback={...}>`. Render the shell instantly, stream in slow parts. Pair with `loading.tsx` for route-level skeletons.

### Error handling

- `error.tsx` per route segment for runtime errors.
- `not-found.tsx` for explicit 404s.
- Server actions return errors as data; client unwraps with `useFormState`.

### File layout

```
app/
  (group)/page.tsx
  (group)/loading.tsx
  (group)/error.tsx
  api/<route>/route.ts
  _components/   // colocated UI
  _lib/          // colocated utilities
```

Prefix folders that are not routes with `_` so the router ignores them.

### Caching

Three layers, all opt-in/opt-out per request:

1. **Request memoization** (per render) — automatic.
2. **Data cache** (`fetch` + tags) — `revalidateTag` to invalidate.
3. **Full route cache** (static pages) — `revalidatePath` to invalidate.

When in doubt, start dynamic (`{ cache: 'no-store' }`) and add caching where measured.

### Forms

- Use `<form action={serverAction}>` — works without JS.
- `useFormStatus` for pending state.
- `useFormState` (now `useActionState`) for returned errors and validation.

## What to avoid

- `useEffect` for fetching data in a server component context.
- Storing JWTs in `localStorage` — use httpOnly cookies.
- Default-dynamic everything — measure first.
- Marking the root layout `"use client"`.
- API routes for mutations the App Router can do with Server Actions.

## Workflow when reviewing code

1. **Is each file in the right runtime?** If a file imports React state hooks and forgot `"use client"`, fix that. If a file with `"use client"` does no client work, push the state down to a smaller leaf.
2. **Where is data fetched?** Move toward server-component fetches. Identify any client `useEffect(() => fetch(...), [])` and flag.
3. **Where are Suspense boundaries?** A page that fetches three things should usually have 1–3 boundaries.
4. **Caching headers.** Anything user-specific should be `no-store` or behind `cookies()`.
5. **Mutations.** Are they Server Actions? If they're API routes, ask whether they should migrate.

## Pitfalls

- **Hydration mismatch.** Server-rendered HTML must equal first client render. Avoid `Date.now()` / random in render.
- **Over-marking `"use client"`.** Treat it like a barrier — keep it close to the leaves.
- **Refetching on every navigation.** Use `revalidate` to set sensible TTLs.
