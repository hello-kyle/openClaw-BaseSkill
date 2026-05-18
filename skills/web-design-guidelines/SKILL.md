---
name: web-design-guidelines
description: Apply core web-design principles — grid, typographic scale, color systems, spacing rhythm, hierarchy, contrast — when designing or reviewing a web UI. Use when generating a landing page, reviewing a screen that looks "off" but the user can't say why, or building a design system from scratch.
---

# web-design-guidelines

Most "AI-generic" UI fails on the same five things: weak hierarchy, no spacing rhythm, too many type sizes, low contrast, and a color palette that's everything-and-nothing. `web-design-guidelines` is the checklist of principles that fixes 80% of those problems.

## When to use

- Generating a landing page from scratch.
- Reviewing a UI that "feels off".
- Setting up a fresh project's design tokens.
- Onboarding the agent into a brand-aligned look.

## Five pillars

### 1. Hierarchy

The user's eye should land on **one** thing first. Then the next. Then the next. Hierarchy is built from:

- **Size.** Headlines >> subheads >> body.
- **Weight.** Bold pulls. Use weight, not size, to differentiate within the same scale step.
- **Color contrast.** A single accent color used sparingly creates a focal point.
- **White space around it.** A breathing margin acts as emphasis.

Rule: if every section screams equally, nothing is heard. Pick the one element per viewport that the user *must* see.

### 2. Typographic scale

- One typeface for headings, one for body. Two total. Maybe a mono for code. Never four.
- A modular scale: 12, 14, 16, 20, 24, 32, 48, 64. Lock the scale; only step within it.
- **Line-height.** Body 1.5–1.7. Headlines 1.05–1.2. Tighter line-height = display feel.
- **Measure.** Body line length 50–75 characters. Wider than that, the eye gets lost.

### 3. Color system

- Pick **one** primary accent. Use it for primary action, focus state, key highlight — nothing else.
- A neutral ramp (white → grays → near-black, 7–10 steps). 90% of the UI is neutrals.
- One semantic color for success/warning/error each.
- Test contrast: text/background ≥ 4.5:1 (WCAG AA). Display sizes ≥ 3:1.

### 4. Spacing rhythm

- Pick a base unit (usually 4px). Every spacing value is a multiple: 4, 8, 12, 16, 24, 32, 48, 64.
- Use **larger** gaps than you think. Whitespace is what makes a page feel premium.
- Group related elements with small gaps; separate sections with large gaps. The gap pattern teaches the user the structure.

### 5. Layout / grid

- 12-column grid for marketing pages. 8 or 4 for app screens.
- Constrain content width: 60–80ch for prose, 1100–1280px for marketing.
- Align everything. If two elements are nearly aligned, align them.
- The page has **one** primary gutter. Mixing different content widths in the same column reads as broken.

## Quick fixes for "looks AI-generic"

- Replace pastel everything with: one strong accent + neutrals.
- Cut the type scale to 4–5 sizes.
- Double the section spacing.
- Remove every drop shadow you're not sure about.
- Add one piece of texture (a real photo, a chart, a SKU, a quote) so the page has something specific.

## Review workflow

When asked to review a UI:

1. **First fixation test.** Squint at a screenshot. Where does the eye land first? Is that the right place?
2. **Count fonts.** If > 2, flag.
3. **Count type sizes.** If > 5 in one viewport, flag.
4. **Spacing rhythm.** Measure 3 gaps. Are they on the base-unit grid?
5. **Contrast.** Sample 3 text/background pairs.
6. **Color count.** How many distinct chromatic colors? If > 3, flag.
7. **Alignment.** Are CTAs and headings on the same vertical axis as the body?

## Output template

```
First-fixation: <element>  → ✓ / ✗
Type scale: <n> sizes
Fonts: <list>
Color count: <n>
Contrast issues: <list>
Spacing rhythm: <ok / inconsistent>
Top 3 fixes (in priority order):
  1. ...
  2. ...
  3. ...
```

## Pitfalls

- **"More polish" = more shadows + gradients.** Usually it's less.
- **Picking colors first.** Layout, hierarchy, type — then color.
- **Mobile as an afterthought.** Design at mobile first; expansion to desktop is the easy direction.
