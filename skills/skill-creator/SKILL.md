---
name: skill-creator
description: Package a workflow, prompt pattern, or repeated judgment into a reusable skill file. Use when the user says "I keep telling you to do X — can you remember this?", when the agent notices itself repeating the same multi-step prompt, or when the user explicitly asks to create, edit, or optimize a skill.
---

# skill-creator

Turns ad-hoc instructions into versioned, reusable skills. The output is a folder under `skills/<name>/` with a `SKILL.md` (frontmatter + body) and optional helper scripts, ready to commit and share.

## When to use

- The user has repeated the same complex instruction three or more times.
- The user says "save this as a skill" / "make this reusable" / "I want my agent to always do X this way".
- You are migrating a working prompt template into the skill ecosystem.
- The user wants to refine an existing skill (improve description, add examples, fix triggers).

## What makes a good skill

A skill should be:

- **Specific** — solves one well-defined problem, not five.
- **Triggerable** — the description names the verbs and nouns that will appear in user requests.
- **Self-contained** — does not depend on hidden context or other skills firing first.
- **Idempotent where possible** — running it twice on the same input gives the same output.

## Workflow

1. **Interview the user.** Confirm: what is the trigger? what are the inputs? what is the exact output shape? what are the edge cases?
2. **Draft the description.** This is the most important line — it is what the router matches against. Write it to maximize trigger recall without overclaiming. Include 3–5 concrete trigger phrases.
3. **Draft the body.** Sections to include: *When to use*, *Inputs*, *Workflow*, *Output format*, *Examples*, *Pitfalls*.
4. **Write the file.** Create `skills/<kebab-name>/SKILL.md` with YAML frontmatter (`name`, `description`) followed by the Markdown body.
5. **Add helpers if needed.** Scripts, templates, or reference docs live in the same folder.
6. **Dry-run.** Have the agent simulate three trigger phrases and three non-trigger phrases — make sure the router gets all six right.

## Frontmatter contract

```yaml
---
name: kebab-case-name
description: One sentence that names the trigger verbs, the target objects, and the canonical use cases. End with: "Use when the user says X, Y, or Z."
---
```

## Editing existing skills

When asked to improve a skill:

1. Read the current `SKILL.md` end-to-end.
2. Identify the failure mode (under-triggers, over-triggers, wrong output, missing steps).
3. Make the smallest change that fixes the failure mode.
4. Re-run the dry-run.

## Pitfalls

- **Description too narrow** → router never picks the skill. Add synonyms.
- **Description too broad** → skill triggers on unrelated requests. Add disqualifiers ("Do not use for…").
- **Workflow assumes context** → fails when the user starts cold. List required inputs explicitly.
