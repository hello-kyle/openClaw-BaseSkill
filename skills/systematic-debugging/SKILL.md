---
name: systematic-debugging
description: A reusable diagnostic framework for code bugs, failed plans, weird incidents, and "this used to work" mysteries. Use when the user reports a defect, when something is broken and the cause is not obvious, or when prior fix attempts have not stuck. Forces hypothesis-driven investigation instead of shotgun guessing.
---

# systematic-debugging

Most debugging fails because the debugger jumps to a fix before they understand the bug. `systematic-debugging` enforces the order: observe → reproduce → hypothesize → bisect → fix → verify.

## When to use

- A user reports an unexpected behavior (code, infra, UX, data).
- A previous fix did not work or regressed.
- The same problem appears intermittently and prior debugging was vibes-based.
- An incident postmortem needs a root cause.

## When NOT to use

- The cause is already known. Just fix it.
- Greenfield design — there is nothing to debug yet.

## The seven steps

1. **State the symptom precisely.** "Login fails" is not a symptom. "POST /login returns 500 when the email contains a `+` character, intermittently, only on Safari 17" is.
2. **Reproduce.** If you cannot reproduce it on demand, you cannot debug it. Spend most of your time here. If reproduction is intermittent, capture more state until it is not.
3. **Bisect the search space.** Cut the system in half — is the bug above or below this line? Repeat. Common axes to bisect: time (git bisect), space (which service?), input (which payload?), users (which segment?), environment (which build?).
4. **Form a falsifiable hypothesis.** "I think X causes Y because Z. If I do W, then if X is the cause, I will see V; otherwise I will see U."
5. **Test the hypothesis.** Cheap experiment first. Do not refactor to find a bug.
6. **Fix the root cause, not the symptom.** A retry around a flaky call is a workaround, not a fix. Note the difference explicitly.
7. **Add a regression check.** A test, a log, an alert — something that will fire if this exact bug returns.

## Common failure modes

- **Assuming you understand the system.** Print the actual state. Do not reason about it from memory.
- **Fixing on coincidence.** The bug "went away" after you restarted? You did not fix it.
- **Stack-trace tunnel vision.** The error message names a symptom, often not the cause. Look two frames up.
- **Single-variable change discipline broken.** If you change three things at once, you cannot tell which fixed (or broke) what.

## Tools and signals to reach for first

- Logs around the failing call (one minute before, one minute after).
- The exact request/response payload, not your description of it.
- Recent deploys, recent config changes, recent dependency bumps.
- Same code path on a known-good environment, side-by-side.

## Output format

```
Symptom: <precise statement>
Reproduction: <steps, or "not yet">
Hypothesis: <falsifiable claim>
Experiment: <what I did>
Result: <what I observed>
Root cause: <what was actually wrong>
Fix: <minimal change>
Regression check: <test / alert>
```

## Pitfalls

- **Skipping step 2.** Without reproduction, every "fix" is a guess.
- **Stopping at the first plausible cause.** Confirm the fix actually moves the symptom.
- **Forgetting the regression check.** A bug fixed without a test will recur.
