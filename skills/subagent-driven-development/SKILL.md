---
name: subagent-driven-development
description: Decompose a large task into independent subtasks, delegate each to a subagent, and have the main agent act as planner and reviewer rather than executor. Use when the work is too big for one context window, when subtasks are parallelizable, or when the user wants traceable per-step results.
---

# subagent-driven-development

A pattern for tasks that exceed a single agent's working memory or attention budget. The main agent stays high-level (plan, dispatch, review); subagents handle leaf-node execution and return summaries.

## When to use

- The task involves > ~5 substantial steps with different concerns (e.g. research + design + code + tests).
- Subtasks are independent and could run in parallel.
- The output needs an audit trail: who did what, what was checked.
- The user has said "split this up" or "do this in parallel".

## When NOT to use

- Small tasks (single file, single function). The dispatch overhead is not worth it.
- Tasks with tight sequential dependencies between every step.
- Conversational replies.

## Roles

- **Lead agent (you):** decomposes, dispatches, reviews, integrates. Never executes leaf work directly.
- **Subagent:** receives a self-contained brief, executes, returns a structured result. Has no memory of the parent conversation.
- **User:** approves the plan, approves the integrated result.

## Workflow

1. **Decompose.** Break the task into 2–8 subtasks. Each subtask must be (a) describable in 3 sentences, (b) independently verifiable, (c) free of references to the parent conversation.
2. **Write briefs.** For each subtask write a self-contained prompt: goal, context the subagent needs, expected output format, success criteria.
3. **Dispatch.** Send parallel briefs to subagents where possible; send sequential briefs only when one subtask's output is another's input.
4. **Review.** When a subagent returns, verify the output against the success criteria. Do not just trust the summary — open the actual artifacts.
5. **Integrate.** Stitch subagent outputs into one coherent deliverable. Resolve contradictions; flag gaps.
6. **Report.** Give the user one summary, with links to each subtask's artifacts.

## Brief template

```
Goal: <one sentence>
Context: <only what this subagent needs — no parent transcript>
Inputs: <files, URLs, data>
Expected output: <shape and location>
Success criteria:
  - <verifiable check>
  - <verifiable check>
```

## Anti-patterns

- **"Based on your findings, fix the bug."** Pushes synthesis onto the subagent. The lead must do synthesis itself.
- **Vague briefs.** "Make it good" produces shallow work. Always include verifiable success criteria.
- **Forgetting to review.** A subagent's summary describes what it intended to do, not what it did. Open the artifacts.
- **Sequential everything.** If A and B don't depend on each other, run them in parallel.

## Pitfalls

- **Over-decomposition.** 12 tiny subagents cost more in dispatch overhead than they save. Aim for 2–6.
- **Context starvation.** A subagent without enough context will hallucinate. Err on the side of slightly verbose briefs.
- **No integration step.** The lead must produce a single integrated deliverable, not a pile of subagent transcripts.
