---
name: test-driven-development
description: Drive implementation with tests — write a failing test, write the minimum code to pass, refactor; repeat. Use when starting on a new function/feature with clear behavior, when the user explicitly asks for TDD, when fixing a bug (write the regression test first), or when designing an API and the test is the design document.
---

# test-driven-development

TDD is not about coverage; it is a design discipline. The test is written first because writing it forces you to nail down the contract before writing the implementation.

## When to use

- Implementing a function or feature with a clear, testable contract.
- Fixing a bug — write the regression test first, watch it fail, then fix.
- Designing a new API — the test demonstrates how callers will use it.
- The user asks for TDD or "red-green-refactor".

## When NOT to use

- Exploratory work where the contract isn't known yet — explore in code first, add tests when the shape stabilizes.
- UI work where the design is the artifact and tests are downstream.
- Throwaway scripts.

## The loop

1. **Red.** Write a single failing test for the next bit of behavior. Run it. Confirm it fails for the right reason.
2. **Green.** Write the minimum production code to make it pass. Resist generalizing; the next test will force generalization if needed.
3. **Refactor.** Clean up the code (and the test). Tests are still green. Commit.
4. **Repeat.**

Each iteration should take minutes, not hours. If you're 30 minutes into "green" and the test still fails, the test was too big — back out and split.

## Choosing the next test

Start with the simplest case that has business value. Then add cases in increasing difficulty:

1. The happy path with the smallest valid input.
2. A second case that forces a generalization.
3. Edge cases (empty, zero, one, many, boundary).
4. Error cases (invalid input, missing data, partial failure).
5. Concurrency / performance (only if the contract demands it).

## Test shape

```ts
import { describe, it, expect } from 'vitest'
import { fizzbuzz } from './fizzbuzz'

describe('fizzbuzz', () => {
  it('returns the number for non-multiples', () => {
    expect(fizzbuzz(1)).toBe('1')
    expect(fizzbuzz(2)).toBe('2')
  })
  it('returns Fizz for multiples of 3', () => {
    expect(fizzbuzz(3)).toBe('Fizz')
    expect(fizzbuzz(6)).toBe('Fizz')
  })
  it('returns Buzz for multiples of 5', () => {
    expect(fizzbuzz(5)).toBe('Buzz')
  })
  it('returns FizzBuzz for multiples of 15', () => {
    expect(fizzbuzz(15)).toBe('FizzBuzz')
  })
})
```

- One behavior per test.
- Arrange / Act / Assert structure, even if it's just one line each.
- Test names describe behavior, not implementation.

## Bug-fix workflow

1. Reproduce the bug as a failing test. Run it; confirm red.
2. Fix the code.
3. Run the test; confirm green.
4. Run the full suite; confirm nothing broke.
5. Commit the test + fix together — the test prevents regression.

## Pitfalls

- **Writing tests after.** That's not TDD; that's tests-as-receipts. Useful but different.
- **Over-mocking.** Tests that mock everything verify the mocks, not the code.
- **Skipping refactor.** Green code is not done code. Clean before moving on.
- **Big-bang tests.** A 200-line test for one function means the contract is unclear. Split.
- **Letting tests rot.** Update tests when contracts change. Don't comment them out.

## When TDD pays off most

- Pure logic (parsers, validators, calculators).
- State machines and reducers.
- Algorithms with clear invariants.
- APIs other code depends on.

## When TDD pays off least

- Layout / visual UI.
- Glue code calling third-party services.
- One-off data migrations.
