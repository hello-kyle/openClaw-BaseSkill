---
name: writing-plans
description: Build an outline and content plan before drafting any long-form piece (essay, blog post, report, doc, proposal). Use when the user wants something longer than ~500 words, when they say "help me write…" without specifying structure, or when prior drafts have been rambling or off-topic.
---

# writing-plans

Long-form pieces drift when the writer starts from a blank page. `writing-plans` produces a tight outline first — sections, claims, evidence per section — so the actual draft only fills in prose.

## When to use

- The target piece is > 500 words.
- The piece needs an argument (essay, post, RFC, memo, white paper).
- A draft already exists and feels unfocused.
- The user mentions "structure", "outline", "argument", "narrative arc".

## When NOT to use

- Short copy (headlines, microcopy) — use `copywriting`.
- Pure reference docs that follow an obvious schema (API docs, changelogs).

## Inputs

| Field | Notes |
|---|---|
| **Target reader** | One specific person or persona. Not "general audience". |
| **Reader takeaway** | The one belief or action the reader should leave with. |
| **Length budget** | Approximate word count. Plans differ at 600 vs. 3,000 words. |
| **Constraints** | Required sections, banned topics, must-cite sources. |

## Workflow

1. **Write the thesis in one sentence.** If you cannot, the piece is not ready to plan.
2. **List the 3–5 claims that support the thesis.** These become the section spine.
3. **For each claim, list the evidence.** Numbers, anecdotes, quotes, examples. If a claim has no evidence, cut it.
4. **Decide the order.** Strongest first or strongest last — never strongest in the middle. Group related claims.
5. **Write the lede in two sentences.** The opener that earns the reader's next 60 seconds.
6. **Write the kicker in one sentence.** What the reader thinks after they finish.
7. **Estimate words per section.** Total should match the length budget.

## Outline template

```
Thesis: <one sentence>
Reader: <persona>
Takeaway: <belief or action>

Lede (~60 words):
  <two sentences>

Section 1 — <name>  (~<n> words)
  Claim: <one sentence>
  Evidence:
    - <fact / example / quote>
    - <fact / example / quote>
  Transition out: <to which next section, on what hook>

Section 2 — ...

Kicker (~30 words):
  <one sentence>
```

## Quality checks before drafting

- Does every section advance the thesis? Cut any that does not.
- Is there a path from lede to kicker without dead-end paragraphs?
- Could a hostile reader skip the middle and miss nothing? If so, the middle is weak.
- Are claims falsifiable, or are they vibes?

## Pitfalls

- **Outlining as a table of contents.** A TOC has no claims. A plan has claims.
- **Too many sections.** Five is plenty for most pieces. Ten is a sign the thesis is unfocused.
- **Starting to draft inside the plan.** Plan in fragments; prose comes later.
