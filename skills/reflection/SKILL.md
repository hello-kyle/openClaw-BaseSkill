---
name: reflection
description: Insert a structured self-review checkpoint into any workflow — let the agent grade its own output against the original ask, surface mistakes, and course-correct before delivering. Use after producing any non-trivial artifact, after a long multi-step task, or when the user has been burned by hallucinations or sloppy work before.
---

# reflection

Agents are good at producing output and bad at noticing their own mistakes. `reflection` is a forcing function: before the work counts as "done", the agent grades it against the original ask using a checklist.

## When to use

- After producing a multi-paragraph artifact (doc, code change, plan, report).
- After a multi-step task involving 3+ tool calls.
- The user has previously caught the agent in errors and wants more rigor.
- Before any irreversible action (deploy, send, charge, delete).

## When NOT to use

- One-shot factual answers — the reflection step is heavier than the task.
- During brainstorming, where premature critique kills divergence.

## The reflection checklist

For every output, answer all eight:

1. **Did I address every part of the user's ask?** List the parts; check them off. Anything not addressed → say so explicitly.
2. **Where did I assume?** List the assumptions. Flag the ones that, if wrong, would invalidate the output.
3. **What did I make up vs. what did I verify?** Quote the sources for verified claims. Mark the rest.
4. **What is the biggest risk in this output being wrong?** One sentence.
5. **What would change if I had one more hour?** If the answer is "a lot", the work is not done.
6. **Is the format right?** Did the user ask for a list, a table, a file, a diff? Are you delivering that?
7. **Did I run the irreversible actions through one more sanity check?** Spelled-out diffs, exact destinations, confirmation prompts.
8. **What follow-ups should the user know about?** New questions, partial work, things you punted on.

## Workflow

1. **Produce the artifact normally.** Do not reflect mid-stream — finish the draft first.
2. **Run the checklist.** Be honest. If a check fails, fix it before delivering.
3. **Deliver the artifact + a short reflection note.** The note is for the user, not for you.

## Reflection note template

```
Reflection
- Addressed parts of ask: <list>
- Skipped or partial: <list, or "none">
- Assumptions: <list, with which would invalidate the output>
- Verified vs. inferred: <summary>
- Biggest risk: <one sentence>
- Follow-ups: <list>
```

## Tactics

- **Read your own output as a hostile stranger.** Would they catch the error?
- **Re-open the user's first message.** Compare it to what you delivered, line by line.
- **Surface uncertainty.** "I'm 70% sure" beats false confidence.
- **One reflection per task.** Reflecting on every paragraph is theater. Reflect once, at the end.

## Pitfalls

- **Reflection as performance.** A bullet list that says "yes, looks good!" for every check is worthless. Reflection that doesn't find anything is reflection that wasn't done.
- **Reflecting too early.** Mid-draft reflection short-circuits divergent thinking.
- **Hiding the reflection.** The user benefits from the note — include it, don't keep it internal.
