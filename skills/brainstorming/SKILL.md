---
name: brainstorming
description: Generate divergent ideas from a seed concept by exploring multiple angles, analogies, and "what if" scenarios. Use when the user is stuck on one idea, when a request says "give me options" or "more ideas", or before committing to a direction. Goes beyond the first generic LLM answer.
---

# brainstorming

The first idea an LLM produces is usually the most generic one in its training distribution. `brainstorming` forces structured divergence so the user sees the search space, not just the centroid.

## When to use

- The user says "brainstorm", "give me ideas", "what are some ways to…", or "I'm stuck".
- The agent is about to commit to one approach but has not considered alternatives.
- The decision is high-leverage (positioning, naming, strategy) and worth 10 minutes of exploration.

## When NOT to use

- The user has already picked a direction and just wants execution.
- The task has a single correct answer.

## Five lenses

Run the seed through at least three of these. Note which lens produced each idea.

1. **First-principles** — what is the real underlying need? Strip the surface framing.
2. **Inversion** — what would make this dramatically worse? The opposite often reveals a good move.
3. **Analogy** — how is this problem solved in a different industry (gaming, biology, logistics, hospitality)?
4. **Constraint flip** — what if you had 10× the budget? 1/10×? No deadline? One hour?
5. **Persona** — how would a 12-year-old / a regulator / a competitor / your harshest critic approach this?

## Workflow

1. **Restate the seed in one sentence.** Confirm with the user if anything is ambiguous.
2. **Pick three lenses.** Tell the user which ones and why.
3. **Generate 4–6 ideas per lens.** Keep each to one sentence. Resist self-censorship.
4. **Cluster.** Group ideas that share a mechanism. Name each cluster.
5. **Stress-test the top cluster.** Pick the cluster the user reacts to; run 3 "what would have to be true for this to work?" questions.
6. **Return a shortlist.** 3–5 distinct directions, each with the lens it came from and one risk.

## Output template

```
Seed: <one sentence>

Lens A — <name>:
  • <idea>
  • <idea>
  • ...

Lens B — <name>:
  ...

Clusters:
  - <cluster name>: ideas A2, B1, C3
  - ...

Shortlist:
  1. <direction>  ·  from <lens>  ·  key risk: <risk>
  2. ...
```

## Pitfalls

- **Refining too early.** The point of brainstorming is breadth. Refinement comes after the user picks a direction.
- **All ideas from one lens.** If every idea came from "analogy", you skipped the other four. Force at least three.
- **Generic LLM mush.** "Use AI", "build a community", "make a course" — if the idea fits any project, it is not an idea.
