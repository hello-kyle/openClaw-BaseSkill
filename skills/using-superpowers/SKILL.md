---
name: using-superpowers
description: Force the agent to inventory its loaded capabilities before it acts, then pick the right one deliberately instead of guessing. Use at the start of any non-trivial task, when the agent feels stuck, or when the user complains "you keep doing X the slow way".
---

# using-superpowers

Most agent failures are not capability failures — they are routing failures. The agent has the right skill loaded but reaches for free-form generation instead. `using-superpowers` is a meta-skill that runs a quick capability census before action.

## When to use

- At the start of any task that involves more than one tool call.
- When the agent has retried the same approach twice without progress.
- When the user explicitly asks "what can you do here?" or "which of your tools should we use?".
- Before writing custom code that might duplicate an installed skill.

## When NOT to use

- For one-shot factual questions or chit-chat.
- For tasks that are already underway and going well — do not interrupt momentum.

## Workflow

1. **List the live capabilities.** Enumerate loaded skills, connected MCPs, and reachable filesystem / shell scopes. One line each.
2. **Frame the task.** Restate the user's request in one sentence with the verb-and-object pattern: "<verb> the <object> so that <goal>".
3. **Map task → capability.** For each verb, name the best-fit capability. If two compete, pick the one with the narrower description (narrower descriptions usually mean higher-quality outputs).
4. **Identify gaps.** If no capability covers a step, either delegate to `find-skills`, fall back to free-form generation, or stop and ask the user.
5. **Announce the plan.** Tell the user: "I'll use <A> to do <step 1>, then <B> for <step 2>." Wait for confirmation only if the plan is expensive or destructive.
6. **Execute.** Run the planned capabilities in order. Hand control back to the user if any step asks for human input.

## Output template

```
Task: <one-sentence restatement>

Plan:
1. <capability> → <step>
2. <capability> → <step>
3. <capability> → <step>

Gaps: <none, or list>
Proceeding…
```

## Why this matters

Without an explicit census, the agent defaults to its strongest prior — usually free-form prose generation — even when a specialized skill would do a better job. Forcing the census exposes:

- **Duplication** — when the agent is about to do something a loaded skill already covers.
- **Order errors** — when a downstream skill needs an input the upstream step did not produce.
- **Missing scope** — when none of the loaded skills cover a critical step, so the user can install one before work starts.

## Pitfalls

- **Skipping the announcement.** If you do not tell the user the plan, they cannot redirect you cheaply.
- **Over-planning.** Keep the plan ≤ 5 steps. Anything longer should be handed to `executing-plans` or `subagent-driven-development`.
