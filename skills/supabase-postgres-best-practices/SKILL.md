---
name: supabase-postgres-best-practices
description: Apply Supabase + PostgreSQL best practices — schema design, RLS policies, migrations, indexes, realtime, edge functions, and auth integration. Use when designing or reviewing a Supabase project, when writing SQL or policies, or when the user asks how to model data, secure rows, or scale a Supabase app.
---

# supabase-postgres-best-practices

Supabase is "Postgres with batteries" — auth, RLS, realtime, storage, edge functions. Done well it scales; done badly it leaks data or grinds to a halt. This skill keeps the agent on the safe, performant path.

## When to use

- Designing a new Supabase project schema.
- Reviewing existing SQL, RLS, or migrations.
- Diagnosing slow queries or auth issues.
- The user asks "how do I model X in Supabase?".

## Schema design

- **Use UUIDs for primary keys** (`uuid` with `gen_random_uuid()`), not bigints, unless you have a reason. Easier to merge data, no enumeration leaks.
- **Timestamps with timezone.** Always `timestamptz`, never `timestamp`.
- **Foreign keys are mandatory.** Add `ON DELETE` policy explicitly (`CASCADE`, `SET NULL`, `RESTRICT`).
- **`created_at` / `updated_at` everywhere.** Add a trigger to bump `updated_at`.
- **Enums via Postgres `CREATE TYPE`** for closed sets; text + check constraints for open sets that may grow.
- **Soft delete only when needed.** Hard delete + audit log is often cleaner than `deleted_at`.

## Row-level security (RLS)

**Turn RLS on for every table that anon or authenticated roles can touch.** Then write explicit policies. The default-deny posture is what makes Supabase safe.

- One policy per (table, operation, role). Don't try to be clever with combined policies.
- Use `auth.uid()` inside policies to scope to the current user.
- For "team member can read team rows", join through a membership table — don't embed user_id in every row.

```sql
alter table notes enable row level security;

create policy "notes are visible to owner"
  on notes for select
  to authenticated
  using (user_id = auth.uid());
```

- Test policies with `set local role authenticated; set local "request.jwt.claims" = '{"sub":"<uuid>"}'; select ...`.
- The `service_role` key bypasses RLS — never expose it to the client.

## Indexes

- Add an index on every foreign key column (Postgres doesn't auto-index FKs).
- Index columns you filter / sort by frequently.
- Compound indexes follow query order: `(team_id, created_at desc)` for "list a team's items newest-first".
- Use `EXPLAIN ANALYZE` before assuming an index helps.

## Migrations

- Use the Supabase CLI: `supabase migration new <name>` → edit the SQL → `supabase db push`.
- One concern per migration. Don't pack three schema changes into one file.
- Backwards-compatible only when possible: add nullable column first, backfill, then add NOT NULL constraint.
- Never edit a migration that has been applied to production. Add a new one.

## Auth

- Server-side: use Supabase SSR clients (`@supabase/ssr`). Cookies, not localStorage, for session.
- JWT claims: keep them small. Custom claims live in `app_metadata` (admin-set) or `user_metadata` (user-set).
- Magic links and OAuth providers are configured in the dashboard, not in code.

## Realtime

- Subscribe to specific tables/filters, not the whole DB.
- `postgres_changes` for row changes; broadcast for ephemeral pub/sub.
- Don't use realtime as a primary read path — it's for updates after an initial query.

## Edge functions

- Use Deno (`supabase functions new`). Keep them stateless, < 1MB, < 50ms when possible.
- Long-running work belongs in a queue, not an edge function.

## Storage

- Buckets are public or private. Public buckets serve via CDN with no signing.
- Private buckets: generate signed URLs server-side.
- RLS-style policies apply to storage too — write them.

## Performance pitfalls

- **N+1 in PostgREST.** Use the embedded resource syntax: `?select=*,comments(*)` joins server-side.
- **Selecting `*` everywhere.** Spell out columns to keep the payload small.
- **RLS with subqueries.** A policy that subselects from another table on every row is slow. Use joins through membership tables.
- **No connection pooling.** Use Supabase's PgBouncer endpoint (port 6543) for serverless callers.

## Output when reviewing

```
Schema findings:
  - ...
RLS gaps:
  - <table>: <missing policy or risk>
Index recommendations:
  - <query> → add index <ddl>
Migration concerns:
  - ...
```
