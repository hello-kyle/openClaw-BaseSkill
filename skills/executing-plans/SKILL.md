---
name: executing-plans
description: Take a high-level plan and decompose it into ordered, executable steps that the agent can run end-to-end, marking progress as it goes. Use when the user hands over a multi-step deliverable, when a plan already exists and now needs to be executed, or when a task spans hours of agent work.
---

# executing-plans

Plans without execution are aspirations. `executing-plans` is the operational counterpart to `writing-plans`: it converts a plan into a task graph, runs the tasks in order (or in parallel when safe), reports progress, and handles failures without abandoning the plan.

## When to use

- The user hands you a multi-step plan and says "do it" / "execute this" / "make it happen".
- A complex deliverable has just been planned and is ready to run.
- The agent is several steps into a task and starting to lose track of ordering.

## When NOT to use

- The plan is fundamentally wrong — fix the plan first.
- The task is one step. Just do it.

## Workflow

1. **Lift the plan into a task list.** Every step gets: a verb-leading title, an owner (you or a subagent), an expected output, a definition of done.
2. **Identify dependencies.** Which tasks need another task's output? Which are independent? Mark them.
3. **Sort.** Topological order for dependent chains. Parallelize independent tasks where the tool ecosystem allows.
4. **Set checkpoints.** Every 3–5 tasks, summarize state to the user and pause for redirect.
5. **Execute one task at a time.** Mark in_progress before starting; mark completed only when the output meets the definition of done.
6. **Handle failures.** On error: classify (transient / data / logic / scope). Retry once for transient. For others, surface to the user with options — do not silently re-plan.
7. **Close out.** Final report: what shipped, what was skipped, what is left for follow-up.

## Task contract

Every task in the executable list must be:

- **Atomic** — a single owner, a single output.
- **Verifiable** — there is a check that says "done" or "not done".
- **Bounded** — has a rough time/effort estimate so the user can spot runaway scope.

## Output format during execution

```
Plan: <name>
Progress: <n>/<total> tasks complete

Done:
  ✓ <task>  →  <artifact link or summary>
  ✓ <task>  →  ...

In progress:
  ▶ <task>

Up next:
  ○ <task>
  ○ <task>

Blocked / questions for you:
  ! <task>: <what I need>
```

## Tactics

- **Pause for confirmation before destructive steps.** Deletes, sends, deploys, charges — never auto-run.
- **Keep one task in_progress.** If you find yourself starting two, you missed a dependency.
- **Surface bad news fast.** A task that will fail in 10 minutes should be reported now, not when it fails.
- **Re-plan when scope drifts.** If two new tasks appeared mid-execution, stop and ask whether to revise the plan.

## Pitfalls

- **Drifting into improvisation.** If the executed work no longer matches the plan, the plan is stale — say so.
- **Silent retries.** Three silent retries that all failed is worse than one loud failure.
- **No final report.** The user does not know what shipped unless you say it.
