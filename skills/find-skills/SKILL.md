---
name: find-skills
description: Discover and rank skills from the marketplace by task description. Use when the agent needs a capability it does not currently have, when the user asks "which skill should I use for X", or before installing third-party skills. Acts as the agent's navigator across a 200k+ skill ecosystem.
---

# find-skills

The skill marketplace is too large to browse by hand. `find-skills` lets the agent describe what it is trying to do in natural language and get back a ranked, deduplicated list of candidate skills with their triggers, owners, and trust signals.

## When to use

Trigger this skill when:

- The user describes a task and the agent does not recognize a matching loaded skill.
- The user asks "is there a skill for…?" or "what should I install for…?".
- A workflow is failing because a required capability is missing.
- You are about to write a skill from scratch — search first to avoid duplicating an existing one.

Do **not** trigger this skill for capabilities that are already loaded; check the active skill list first.

## Inputs

| Field | Required | Notes |
|---|---|---|
| `task_description` | yes | One or two sentences describing what the user wants done. |
| `category_hint` | no | One of `foundation / strategy / engineering / design / growth / document`. Narrows the search. |
| `risk_tolerance` | no | `low` (only verified publishers), `medium` (default), `high` (include experimental). |

## Workflow

1. **Normalize the task.** Strip filler words; extract the verb (e.g. "convert", "audit", "summarize") and the object (e.g. "PDF", "landing page", "Slack thread").
2. **Query the marketplace.** Search by verb+object first, then expand to synonyms and adjacent verbs.
3. **Rank candidates.** Score on: trigger overlap with the task, publisher trust, install count, last-updated freshness, dependency footprint.
4. **Filter by risk tolerance.** Drop anything below the user's threshold.
5. **Return top 3–5 candidates.** For each: name, one-line purpose, when-it-triggers, install command, and any safety notes.
6. **Recommend one.** Pick the best fit and explain why it edges out the runners-up.

## Output format

```
Top candidates for: <task>

1. <skill-name>  ·  <publisher>  ·  ⭐ <stars>  ·  updated <date>
   Triggers on: <comma-separated triggers>
   Why it fits: <one sentence>
   Install: <command>

2. ...
```

End with: `Recommended: <name> — <one-sentence rationale>`.

## Examples

**User:** "Help me turn 30 product pages into a sitemap."
→ Search verbs: *generate, scrape, audit*. Return `seo-audit`, `programmatic-seo`, `audit-website`. Recommend `programmatic-seo`.

**User:** "Make a deck from these notes."
→ Recommend `pptx`.

## Safety

Before recommending any third-party skill, surface its publisher and last-audit date. Never auto-install — return the install command and let the user decide.
