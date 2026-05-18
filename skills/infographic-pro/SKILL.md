---
name: infographic-pro
description: Produce a shareable, single-image infographic from data or a body of copy. Use when the user has a research insight, survey results, an instructional sequence, or a comparison and wants a standalone visual that can be posted to social or embedded in a doc. Goes further than canvas-design: full visual narrative on one canvas.
---

# infographic-pro

An infographic compresses 1–2 pages of content into one image. Done well it earns shares and saves; done badly it's a dense unreadable poster. `infographic-pro` follows the rules that make the difference.

## When to use

- Summarizing a research report, survey, or study.
- Step-by-step instruction that benefits from one-glance reference.
- Comparison (5 options across 8 dimensions).
- A "year in review" / annual report visual.
- A teardown or breakdown post-mortem.

## When NOT to use

- One data point — use a stat card.
- Long narrative — use a blog post + inline visuals (`content-visualizer`).
- Interactive data — use a dashboard, not an infographic.

## Anatomy of a good infographic

1. **Title bar.** Headline + subhead + source. Top 10–15% of canvas.
2. **Sections.** 3–6 numbered or icon-led sections. One idea per section.
3. **Hierarchy within each section.** Big number / icon → 1-line claim → 1-line evidence.
4. **Visual rhythm.** Consistent column widths, consistent gap sizes, consistent icon style.
5. **Footer.** Logo, source citations, share handle. Bottom 5–10%.

## Format and sizes

- **Tall / "Pinterest" infographic:** 1000 × 3000 (1:3). Scroll-friendly.
- **Square / Instagram:** 1080 × 1080 (1:1). Crops well to multi-slide carousel.
- **Wide / Twitter:** 1200 × 675 (16:9). Less common; reads as a card.

For most cases, build the tall format first and slice it into carousel-friendly squares if needed.

## Workflow

1. **Distill the message.** What's the one thing the reader will remember? Write it in 8 words.
2. **List the 3–6 supporting points.** Each becomes a section.
3. **For each section, pick a visual idiom.** Big number, comparison bar, icon row, mini-chart, quote, before/after.
4. **Sketch the canvas.** Title bar at top, sections stacked, footer at bottom. Reserve fixed heights.
5. **Lock the type and color system.** One headline face, one body face. One accent + neutrals.
6. **Draft each section.** Write the copy first, then add the visual.
7. **Render.** SVG / HTML+CSS → PNG via `browser-use` headless; or use a design tool API.
8. **Crit pass.** Step back 6 feet. Can you still read the title? Is the hierarchy clear?

## Visual idioms cheatsheet

- **Big number + label.** `"+42%"` then `"YoY growth in mobile signups"`.
- **Donut / pie.** Only for 2–3 segments. More than 3 → use a bar.
- **Bar comparisons.** Bars sorted descending unless time-ordered.
- **Icon row.** 4–6 icons with 1-line caption each.
- **Process flow.** Numbered steps with arrows; horizontal for ≤4 steps, vertical for more.
- **Stat grid.** 2×2 or 3×2 cells, one stat per cell.

## Copy tactics

- **Show the punchline first.** The headline reveals the conclusion; sections support it.
- **One number per claim.** "42%" not "approximately 42% of about 1,200 surveyed".
- **Active verbs.** "Engineers ship 3× faster" beats "There was a 3× increase in shipping velocity".
- **Cite sources.** Tiny footer text with link / publication / year.

## Accessibility

- Alt text describing the full content (not just "infographic about X").
- Color contrast ≥ 4.5:1 for body text.
- Don't rely on color alone for comparison — pair with shape or label.
- Provide a plain-text version when the infographic is the only source of an important claim.

## Spec template

```
Title: <headline> / <subhead>
Audience: <who shares this>
Channel: <where it lives>
Format: <pixels, aspect>
Sections:
  1. <name>  ·  visual: <type>  ·  copy: <text>
  2. ...
Source(s): <list>
Footer: <logo, handle, url>
```

## Pitfalls

- **Stuffing.** 12 sections at small type is no better than the original 2-page PDF.
- **Decorative icons.** Icons that don't add meaning are visual noise.
- **Inconsistent units.** "200K" and "200,000" in the same image — pick one.
- **Color overload.** More than 3 accent colors and the eye stops grouping.
- **No source.** Without citations, the infographic isn't credible.
