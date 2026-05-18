---
name: pptx
description: Create, read, edit PowerPoint decks (.pptx) programmatically — slides, layouts, master, text, tables, images, charts, speaker notes, comments. Use whenever the user wants to make a pitch deck, business deck, training slides, or asks to "build a deck" / "make slides" / "summarize this as a presentation".
---

# pptx

PowerPoint remains the lingua franca of business communication. `pptx` builds decks programmatically with consistent layouts, real charts, and speaker notes — not text dumped onto blank slides.

## When to use

- The user asks for slides, a deck, a presentation, a pitch deck.
- A long doc needs to be reframed for an audience.
- Recurring presentations driven by data.
- Editing an existing .pptx (find/replace, add slides, restyle).

## When NOT to use

- The deliverable is a doc, not slides. Use `docx`.
- A static one-page poster. Use `canvas-design`.

## Core libraries

- **python-pptx** — the workhorse. Create, read, modify .pptx.
- Use it from a script; results render in Keynote, Google Slides, PowerPoint, and LibreOffice with the usual minor compat quirks.

## Deck structure

1. **Title slide** — Title, subtitle, author, date.
2. **Agenda** — 3–5 sections. Skip if the deck is short.
3. **Sections** — each has a section divider then content slides.
4. **Content slides** — one idea per slide. Title states the idea; body supports.
5. **Conclusion / CTA** — what the audience should do next.
6. **Appendix** — supporting data, FAQs.

## Slide types

- **Title.** Big headline, optional subhead, logo.
- **Section divider.** Big section number + name. Full bleed color.
- **Title + bullets.** Most common content slide. Cap bullets at 5.
- **Title + image.** Large image with a one-line title.
- **Title + chart.** Real chart, not a screenshot.
- **Title + table.** Comparison or data table.
- **Quote.** Big pulled quote with attribution.
- **Stat callout.** One big number with context.

## Slide design rules

- **One idea per slide.** Split if two.
- **6 × 6 rule** as ceiling (not target): max ~6 bullets, ~6 words each. Often fewer.
- **Title states the takeaway.** "Revenue grew 42% QoQ" beats "Revenue".
- **Consistent typography.** Two fonts max, one accent color.
- **Charts redrawn, not pasted.** Native charts are editable and scale crisply.
- **Speaker notes for nuance.** The slide carries the headline; notes carry the proof.

## Implementation patterns

### Layout discipline

Define one slide master with consistent margins, type sizes, and a placeholder grid. Use placeholders, not free-floating textboxes — keeps spacing rhythm.

### Real charts

```python
from pptx.chart.data import CategoryChartData
chart_data = CategoryChartData()
chart_data.categories = ['Q1', 'Q2', 'Q3', 'Q4']
chart_data.add_series('Revenue', [1.2, 1.4, 1.9, 2.4])
slide.shapes.add_chart(
    XL_CHART_TYPE.COLUMN_CLUSTERED, x, y, cx, cy, chart_data
)
```

### Find / replace

For templated decks (sales decks per customer):

1. Open the template.
2. Walk every shape; replace placeholder tokens (`{{customer_name}}`, `{{date}}`).
3. Replace images by anchor name.
4. Save as `<customer>-deck.pptx`.

### Speaker notes

```python
slide.notes_slide.notes_text_frame.text = "Talking point: ..."
```

## Workflow

1. **Outline first.** 5–15 slide titles that tell the story. If the outline isn't compelling, the deck won't be.
2. **Pick a layout per slide.** Title + bullets, title + image, title + chart, etc.
3. **Write each slide's headline as the takeaway.**
4. **Fill in supporting content** sparingly. Don't paste paragraphs.
5. **Add speaker notes** for everything not visible on the slide.
6. **Final pass.** Read the deck as headlines only. Does the story land?

## Editing existing decks

- **Find-replace** by text token across all slides.
- **Restyle** by walking the master and applying new colors / fonts.
- **Insert section** between slides at specific index.
- **Reorder** slides by moving them in the part-relationship list.

## Output

Save to the user's workspace folder so they can open immediately. Provide a `computer://` link.

## Pitfalls

- **Walls of text.** If you can't say the slide in 8 seconds, split.
- **Generic titles.** "Overview" / "Background" / "Conclusion" — replace with the actual takeaway.
- **Pasted screenshots of charts.** Always use native charts when possible.
- **Mismatched fonts.** A title set in Helvetica, body in Calibri — fix the master.
- **No notes.** When the slide is sparse, notes are how the presenter recovers context.
