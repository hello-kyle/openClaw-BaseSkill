---
name: canvas-design
description: Generate visual assets — PNGs, PDFs, social media images, cover art, posters — from an idea, a piece of copy, or a data point. Use when the user asks for a "graphic", "cover image", "social card", "poster", "header image", or any standalone visual asset that does not require live data.
---

# canvas-design

When the deliverable is "a picture that says X", `canvas-design` produces it: pick the right format and aspect, choose a layout pattern, pick type and color, render to PNG or PDF.

## When to use

- Cover images for posts, podcasts, videos.
- Social-share / OG images.
- Posters, flyers, event graphics.
- Single-page infographics where data is already given.
- Quote cards, announcement cards.

## When NOT to use

- Data visualizations from a dataset → use `infographic-pro` or a charting library.
- Multi-page documents → use `pptx` / `docx`.
- AI-generated photographic imagery → use `ai-image-generation`.

## Canvas sizes to know

| Format | Pixels | Aspect |
|---|---|---|
| OG / Twitter card | 1200 × 630 | 1.91:1 |
| Instagram square | 1080 × 1080 | 1:1 |
| Instagram story / Reel cover | 1080 × 1920 | 9:16 |
| LinkedIn post image | 1200 × 627 | 1.91:1 |
| YouTube thumbnail | 1280 × 720 | 16:9 |
| Pinterest pin | 1000 × 1500 | 2:3 |
| Letter / A4 poster | 8.5×11in / 210×297mm | — |

Always render at 2× pixel density for crispness on retina.

## Layout patterns

1. **Centered hero.** One bold headline + small subtext. Works for quotes, announcements.
2. **Left text / right visual.** Editorial feel. Text occupies 60%, visual 40%.
3. **Stacked.** Title top, supporting image middle, attribution bottom. Standard for blog OG.
4. **Banner with logo strip.** Logo top-left, big headline, supporting bar with logos / dates / numbers.
5. **Infographic frame.** Top: title. Middle: 3–4 stats/icons. Bottom: source.

## Workflow

1. **Pick the canvas size.** Confirm with the user where the asset will appear.
2. **Pick one layout pattern.** Two patterns in one asset = visual noise.
3. **Lock the type system.** One display face for headlines, one body face. Size scale ≤ 4 steps. (See `web-design-guidelines`.)
4. **Lock the color.** One accent + neutrals.
5. **Compose.** Headline first, then supporting, then framing (logos, sources).
6. **Apply rhythm.** Padding on the safe edges — 5% margin minimum so the asset survives auto-cropping.
7. **Export.** PNG at 2× for screens; PDF for print.

## Implementation paths

- **HTML/CSS → screenshot** with `browser-use` headless. Best for typographic posters; you get full CSS power.
- **Canvas / SVG** for purely vector compositions.
- **Image-generation skill** + overlay text in `browser-use` for hybrid look.
- **Direct library** (`pillow`, `sharp`, `node-canvas`) for batch automation.

## Type rules for posters

- Display size: 64–200pt depending on canvas.
- Tracking: tighter for large display (-1 to -2%).
- Leading: 0.95–1.1 for display.
- Body: 14–20pt for posters meant to be read at arm's length.
- One alignment per piece — usually left or centered, not both.

## Safe-area / cropping

- 5% margin from each edge.
- Critical text in the center 80%.
- Logos in corners get a clearance equal to half their height.

## Output

Return the rendered PNG/PDF path, and a small "spec sheet": canvas size, layout used, fonts and colors used. Helpful when the user comes back tomorrow asking for "another one like that".

## Pitfalls

- **Too many words.** A poster is not a paragraph. 15 words max for display work.
- **Tiny logos.** If the logo is unreadable, drop it or make it bigger.
- **Center-bottom mistake.** Captions / dates at the bottom often crop on auto-crop. Pull them up.
- **Stock-image gloss.** Real photos, charts, or hand-drawn elements beat generic stock.
