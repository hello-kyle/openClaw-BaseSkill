---
name: copywriting
description: Write marketing copy that has structure, rhythm, and a defined voice — not generic LLM-flavored prose. Use when the user asks for a headline, subhead, hero copy, ad copy, email subject lines, product descriptions, or any short-form persuasive text where every word counts.
---

# copywriting

Default LLM output for "write me a headline" is bland and structurally weak. `copywriting` applies a small set of high-leverage copy techniques: clear promise, concrete proof, rhythm, and a voice that is not the LLM's default.

## When to use

- Headlines, subheads, hero copy.
- Ad copy (Google, Meta, X) where character counts are tight.
- Email subject lines.
- Product descriptions, feature one-liners.
- CTAs and microcopy.
- Any time the user mentions "punchier", "tighter", "more conversion-y".

## When NOT to use

- Long-form content — use `writing-plans` then a writing skill.
- Internal docs, RFCs, status reports — those need clarity, not persuasion.

## Inputs to collect

| Field | Why it matters |
|---|---|
| **Audience** | The single biggest input. "Solo founders shipping their first SaaS" yields different copy than "VPs of marketing at F500". |
| **Promise** | The one thing the reader will get. If there are three, pick one. |
| **Proof** | A number, a name, a screenshot, a quote. Without proof the promise is just a claim. |
| **Voice** | Tone (warm / sharp / dry), forbidden phrases ("revolutionary", "leverage"), banned emoji. |
| **Constraint** | Character / word limit. |

## Workflow

1. **Confirm the inputs.** If any of audience / promise / proof / voice is missing, ask before writing.
2. **Write five options.** Vary the angle: benefit-led, problem-led, contrarian, specific-number, character-led.
3. **Cut the weakest two.** Self-critique each on: is the promise concrete? is there proof? does it sound like every other SaaS page?
4. **Tighten the survivors.** Remove adjectives that do not add information. Aim for short sentences and varied rhythm.
5. **Return three.** With one-line rationale each.

## Tactics

- **The specific beats the general.** "Save 4 hours/week" beats "Save time".
- **One promise per piece of copy.** Two promises = zero promises.
- **Start with the reader's situation, not your product.** "Stuck refactoring legacy code?" beats "Our AI helps developers."
- **Read it aloud.** If you stumble, the copy is broken. Short sentence. Then a longer one that explains. Then a snap.
- **Banlist by default.** *revolutionary, seamless, leverage, robust, unleash, supercharge, game-changer, world-class, next-generation, cutting-edge*. Earn them or drop them.

## Output template

```
Headline 1: <copy>  (angle: <name>)
Headline 2: <copy>  (angle: <name>)
Headline 3: <copy>  (angle: <name>)

Recommended: #<n> — <reason>
```

## Pitfalls

- **Writing without an audience.** Ask. Always.
- **Five flavors of the same idea.** Variations should differ in angle, not in word choice.
- **Cliché stacking.** If three phrases came straight from a SaaS landing page in 2019, rewrite.
