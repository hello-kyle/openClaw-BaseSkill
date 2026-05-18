---
name: webapp-testing
description: Set up and write effective tests for web apps — unit, integration, and end-to-end — using Vitest / Jest, Testing Library, and Playwright. Use when adding tests to an untested project, when the user asks "what should I test?", when reviewing test coverage, or when a recurring bug needs a regression test.
---

# webapp-testing

Most webapp test suites are slow, brittle, and test implementation details. This skill keeps the agent on the testing-pyramid path: many fast unit tests, fewer integration tests, a handful of E2E tests covering the critical user journeys.

## When to use

- Standing up a test suite in a new or untested project.
- Triaging an existing suite that runs slow or flakes.
- Writing a regression test after a fix.
- Reviewing what a PR should test.

## The pyramid

- **Unit (many, milliseconds).** Pure functions, hooks in isolation, single-component render-and-assert.
- **Integration (some, hundreds of ms).** A small slice of the app with mocked external services. Tests user interactions across a few components.
- **E2E (few, seconds).** Full-stack smoke tests of the 3–7 most important journeys (sign up, checkout, search, etc.).

If E2E outnumbers integration outnumbers unit, the suite is inverted and will be slow + flaky.

## Tools by layer

- **Vitest** (preferred) or Jest for unit + integration in JS/TS.
- **@testing-library/react** for component rendering. **Always** query by role / name / label / text — never by class or test-id unless nothing else works.
- **MSW** (Mock Service Worker) for HTTP mocking in integration tests.
- **Playwright** for E2E. Cypress is fine too.

## Unit testing patterns

```ts
import { describe, it, expect } from 'vitest'

describe('formatPrice', () => {
  it('formats cents to USD', () => {
    expect(formatPrice(1995)).toBe('$19.95')
  })
  it('handles zero', () => {
    expect(formatPrice(0)).toBe('$0.00')
  })
})
```

- One assertion per test when possible. Failures are easier to read.
- Name tests as behaviors, not implementations: ✓ "shows error when password too short" / ✗ "calls validatePassword".

## Integration testing patterns

```tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

test('user signs in successfully', async () => {
  render(<SignInForm />)
  await userEvent.type(screen.getByLabelText(/email/i), 'a@b.com')
  await userEvent.type(screen.getByLabelText(/password/i), 'hunter2')
  await userEvent.click(screen.getByRole('button', { name: /sign in/i }))
  expect(await screen.findByText(/welcome/i)).toBeInTheDocument()
})
```

- Query by role + accessible name. If you can't, fix the accessibility first.
- Use `userEvent`, not `fireEvent` — it simulates real interaction.
- Use MSW to mock network at the boundary, not jest.mock on the fetch.

## E2E patterns

```ts
import { test, expect } from '@playwright/test'

test('checkout completes', async ({ page }) => {
  await page.goto('/')
  await page.getByRole('link', { name: 'Add to cart' }).first().click()
  await page.getByRole('button', { name: 'Checkout' }).click()
  await expect(page.getByRole('heading', { name: /thank you/i })).toBeVisible()
})
```

- Test against a real (or near-real) backend, not mocks.
- One E2E per critical journey. Cap the suite at 10–20 tests.
- Use `expect(...).toBeVisible()` to assert, not arbitrary sleeps.

## What to test

✓ User-visible behavior, public APIs, business logic, important edge cases (empty, error, max).
✗ Implementation details (internal state, private methods).
✗ Library internals.
✗ Things you "might break later" — test current contracts.

## Coverage rules of thumb

- Critical paths (auth, payment, data integrity): 90%+ line.
- Business logic: 70%+.
- UI components: visual / accessibility tests, not coverage percentage.

## CI integration

- Unit + integration on every PR. Fast (< 2 min).
- E2E on PRs touching the relevant journey, plus nightly.
- Block merge on failures. Don't allow "flaky test allowlists".

## Pitfalls

- **Snapshot test sprawl.** Snapshots are useful for outputs that rarely change. Most components don't qualify.
- **Mocking what you're testing.** If you stub a component to test it, you're not testing it.
- **Async without await.** Forgetting `await` on `findBy*` queries causes false greens.
- **Hard-coded timeouts.** Wait for conditions, not clocks.
- **Test-id everywhere.** A test that queries `[data-testid=submit]` does not catch a missing accessible label. Prefer `role` / `name`.
