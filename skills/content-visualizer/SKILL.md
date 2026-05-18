---
name: content-visualizer
description: Recommend layouts, visuals, and image treatments to pair with written content — picking the right cover, the right inline chart type, where to drop a callout, where to insert a quote card. Use when the user has a draft and asks "what visuals should I add?", or before publishing long-form content that lacks structure.
---

# content-visualizer

Long text without visuals loses readers. Random visuals add noise. `content-visualizer` reads the content, identifies where the eye needs a break or an anchor, and proposes specific visuals matched to the message.

## When to use

- A blog post / essay / newsletter draft is done and needs visuals before publishing.
- A doc reviewer says "this is hard to skim".
- The user has data they want to present and isn't sure how.

## When NOT to use

- Visual identity / brand work — use `web-design-guidelines`.
- Charting from a dataset — go directly to a charting library.

## Inputs

- The draft (or a link to it).
- The platform (blog, newsletter, X thread, slide deck).
- Brand constraints (color, type, do/don't list).
- Capacity ("we have a designer" vs. "AI / canvas only").

## What visuals do

1. **Cover.** Sets the first impression. Should signal topic and tone.
2. **Section breaks.** A visual every 3–5 paragraphs to keep the eye fresh.
3. **Quote cards.** Pull the strongest sentence out of the text, set big. Built-in shareability.
4. **Comparison images.** Before/after, with/without, two columns.
5. **Diagrams.** Box-and-arrow when the post explains a process or system.
6. **Charts.** When the post has numbers, show them.
7. **Screenshots.** When the post references a product or UI.
8. **Annotated screenshots.** Screenshot + callouts + arrows — best for tutorials.

## Workflow

1. **Read the piece end-to-end.** Note: where do you, the reader, slow down? Those are anchor points.
2. **Identify the spine.** What 3–5 ideas does the piece advance? Each gets a visual.
3. **Match visual type to idea.** Data → chart. Process → diagram. Anecdote → photo / illustration. Quote → quote card. Comparison → before/after.
4. **Pick the cover.** It should communicate the headline visually, not just decoratively.
5. **Decide who renders.** AI generation, canvas template, hand-design, screenshot tool.
6. **Spec each visual.** Size, aspect, copy, source data, references.

## Decision matrix

| Content shape | Best visual |
|---|---|
| Process / how-it-works | Numbered diagram or flowchart |
| Before / after | Two-panel comparison |
| Time series, comparison of numbers | Bar / line chart |
| Distribution | Histogram or beeswarm |
| Hierarchy | Tree diagram |
| Workflow / decision | Flowchart |
| Single big number | Stat card |
| Strong line from the text | Quote card |
| Story / anecdote | Photograph |
| Step-by-step UI guide | Annotated screenshots |

## Cover archetypes

- **Headline-only.** Big type, one accent color, no imagery. Works for opinion pieces.
- **Hero photo.** Photo + headline overlay. Works for stories and case studies.
- **Diagram preview.** A small version of the key diagram inside the piece. Works for technical explainers.
- **Stat foreground.** A single big number from the piece. Works for research.

## Spec template per visual

```
Position: <after section X / between paragraph Y and Z>
Purpose: <what this visual does for the reader>
Type: <cover / diagram / chart / quote / screenshot / comparison>
Copy: <exact text>
Source: <data / quote source>
Aspect: <wide / square / tall>
Notes: <color, style references>
```

## Pitfalls

- **Decorative imagery only.** A stock photo of "people in a meeting" adds nothing.
- **Charts for two numbers.** A chart with two bars is worse than the prose "X is 40% larger than Y".
- **Inconsistent style.** Mixing illustration styles in one post reads as careless.
- **No accessible alt text.** Every visual needs alt text — write it during specification.
