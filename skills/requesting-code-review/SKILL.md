---
name: requesting-code-review
description: Run a structured self-review on a code change before it is shipped — correctness, security, performance, readability, tests, and PR hygiene. Use after the agent produces a non-trivial code change, before opening a PR, or when the user says "review this" / "double-check before we merge".
---

# requesting-code-review

Self-review is the cheapest way to catch the obvious mistakes that humans burn cycles on. `requesting-code-review` runs a fixed checklist and produces a structured report; the agent flags issues but does not auto-fix without confirmation.

## When to use

- After implementing a feature or fix.
- Before opening a PR / merging.
- When the user pastes a diff and says "review this".
- When stakes are high (auth, payments, data migration, public API).

## When NOT to use

- The change is one line, well-understood.
- The user is in a tight loop and asking for review will slow them down.

## The checklist

Run all eight categories. Per category: state findings (or "none") with line refs.

### 1. Correctness

- Does the code do what the spec / issue describes?
- Edge cases handled? (null, empty, zero, one, many, max, off-by-one)
- Error paths handled — not just the happy path?
- Are the changed files internally consistent? (One side of an interface updated, other side not?)

### 2. Security

- Untrusted input validated and sanitized.
- Auth checks on every protected endpoint and action.
- No secrets in code, env files, or commit messages.
- SQL parameterized. No string concatenation into queries.
- File paths: no directory traversal.
- Dependencies: no obviously-suspect new packages.

### 3. Performance

- Big-O sanity on hot paths.
- N+1 queries.
- Missing indexes for new query patterns.
- Avoidable re-renders / re-fetches.
- Synchronous work that should be async.

### 4. Readability

- Naming describes intent, not implementation.
- Function length: most functions < 30 lines.
- No deep nesting (> 3 levels is a smell).
- Comments explain "why", not "what".
- Dead code removed.

### 5. Tests

- New behavior has tests.
- Bug fix has a regression test that fails without the fix.
- Tests assert on user-visible behavior, not internals.
- No `.skip` / `.only` / commented-out tests.

### 6. API and contract changes

- Breaking changes flagged.
- Documentation / types / stubs updated together.
- Backwards-compatible path considered (deprecation, fallback).

### 7. Operations

- Migration is backwards-compatible (add column nullable → backfill → enforce, not all-at-once).
- Logs are useful, not noisy.
- Metrics / tracing added where needed.
- Feature flag wrapped if rollout is risky.

### 8. PR hygiene

- One logical change per PR — refactors and behavior changes separated.
- Commit messages describe the why.
- The diff isn't 2,000 lines (if it is, ask for a split).

## Workflow

1. **Read the description first.** Without the intent, review devolves into nits.
2. **Read the diff end-to-end before commenting.** Fix the framing before fixing the lines.
3. **Group findings by severity:** *blocker* (must fix before merge), *important* (fix before next release), *nit* (cosmetic, author can skip).
4. **Cite line numbers / hunks.** "Bug somewhere in this file" is useless.
5. **Suggest, don't dictate.** Where there are multiple valid choices, offer them.
6. **Acknowledge the good.** A short "noted what's good" reduces churn and surfaces patterns to spread.

## Output format

```
Summary: <one-line take on the change>

Blockers:
  - <file>:<line> — <issue, why it blocks>

Important:
  - <file>:<line> — <issue>

Nits:
  - <file>:<line> — <suggestion>

Good:
  - <thing worth keeping / repeating>

Overall: ✅ ready / 🔧 needs changes / 🛑 do not merge
```

## Pitfalls

- **Style-guide hairsplitting.** Run a linter for that; reviews are for things linters miss.
- **Drive-by rewrites.** Don't rewrite the change in the review.
- **Severity inflation.** If everything is a blocker, nothing is.
- **Skipping tests in review.** Bugs hide there too.
