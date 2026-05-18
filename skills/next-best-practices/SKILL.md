---
name: next-best-practices
description: Apply current Next.js architectural patterns — App Router, server components, routing conventions, caching layers, streaming, middleware, and intercepting / parallel routes. Use when designing or reviewing Next.js projects, when migrating from Pages Router, or when the user asks how to structure routes, layouts, or data in Next.js.
---

# next-best-practices

Next.js is opinionated and the opinions change. This skill keeps the agent aligned with the App Router-era patterns: server components by default, fetch as the data layer, streaming with Suspense, and explicit caching.

## When to use

- New Next.js project setup.
- Reviewing routing / layout structure.
- Migrating Pages Router → App Router.
- Choosing between server components, client components, server actions, and route handlers.
- The user asks about caching, ISR, or revalidation.

## Project layout

```
app/
  layout.tsx               // root layout (server component)
  page.tsx                 // root route
  loading.tsx              // route-level skeleton
  error.tsx                // route-level error boundary
  not-found.tsx            // 404
  (marketing)/             // route group (no path effect)
    pricing/page.tsx
    blog/[slug]/page.tsx
  (app)/                   // a different group with its own layout
    layout.tsx
    dashboard/page.tsx
  api/
    webhook/route.ts       // route handler
  _components/             // colocated, not a route
  _lib/                    // colocated utilities
public/
middleware.ts              // edge middleware (runs on every match)
```

## Routing patterns

- **Route groups (parentheses):** organize without affecting URL.
- **Dynamic segments:** `[slug]`, `[...path]` (catch-all), `[[...path]]` (optional catch-all).
- **Parallel routes:** `@modal`, `@feed` slots inside a layout — for dashboards with independently-loading panels.
- **Intercepting routes:** `(.)photo/[id]` — render the same URL differently when navigated from a list (e.g., open as modal) vs. opened cold (full page).

## Layouts and templates

- `layout.tsx` is shared across child routes and **does not re-render** on navigation.
- `template.tsx` is similar but **does re-render** — use for per-route animations or state resets.
- The root layout must include `<html>` and `<body>`.

## Server vs. client

- Server by default. Client only when the file uses `useState`, `useEffect`, event handlers, or browser-only APIs.
- Keep `"use client"` close to the leaves. A small interactive button can be a client component nested inside a server tree.

## Data

- **Server components fetch directly.** `const data = await fetch(...)`. No SWR, no useEffect.
- **Mutations: Server Actions.** Mark a function `"use server"`; pass it to a form or call it from a client component.
- **Route handlers** (`api/.../route.ts`) for: webhooks, OAuth callbacks, public APIs, file uploads.

## Caching

Three layers — opt-in / opt-out per request:

1. **Request memoization** (per render) — automatic. The same `fetch(url)` in a render returns the same response.
2. **Data cache** — `fetch` results persist across requests. Set `{ cache: 'no-store' }` to disable, `{ next: { revalidate: 60 } }` to ISR, `{ next: { tags: [...] } }` to invalidate by tag.
3. **Full route cache** — static pages render at build time. Made dynamic by reading `cookies()`, `headers()`, or by `force-dynamic`.

Invalidation:

- `revalidatePath('/route')` after a mutation.
- `revalidateTag('tag')` to invalidate everything tagged.
- `redirect('/somewhere')` from a Server Action also revalidates.

## Streaming with Suspense

Wrap slow data in `<Suspense fallback={...}>`. The shell streams immediately; slow parts arrive after. Pair with `loading.tsx` for the route-level case.

## Middleware

- Runs on the edge before the matched route.
- Use for: redirects, locale routing, auth gates, A/B routing.
- Don't put heavy logic in middleware — it runs per request.
- `matcher` config narrows where it runs.

## Error handling

- `error.tsx` (client component) for runtime errors in that segment.
- `global-error.tsx` for the root layout (rarely needed).
- Server Actions return errors as data; client unwraps via `useActionState` (`useFormState` pre-React-19).

## Performance heuristics

- Measure first. The framework caches aggressively; over-tuning early hurts.
- Static routes are nearly free — keep marketing pages static.
- For ISR, pick a `revalidate` that matches content freshness (60s for news; 1 day for blog).
- Image: use `next/image` always. Provide `width` / `height`. Use `priority` only on above-the-fold hero.
- Fonts: `next/font/google` or `next/font/local` — eliminates layout shift.

## Pitfalls

- **Importing a server component into a client component.** Pass it as `children` instead.
- **`"use client"` at the top of a layout.** That marks the whole subtree.
- **Stale cache after mutation.** Always revalidate or redirect after a write.
- **Reading cookies inside cached fetches.** It silently opts the route into dynamic.
- **Pages Router holdovers.** `getServerSideProps`, `getStaticProps`, `_app.tsx`, `_document.tsx` are not App Router concepts.
