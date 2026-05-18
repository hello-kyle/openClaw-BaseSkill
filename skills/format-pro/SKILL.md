---
name: format-pro
description: Apply consistent document formatting and brand styles across a set of documents — typography, color, margins, headers/footers, watermarks, ToC. Works across .docx, .pptx, .xlsx, .pdf, and Markdown/HTML. Use when documents need to look like they came from the same place, when onboarding a brand guide, or when cleaning up an inconsistent legacy library.
---

# format-pro

Documents from a real organization should feel like they came from a real organization. `format-pro` enforces a single visual identity across formats and across files: same fonts, same color palette, same margins, same header/footer story.

## When to use

- Multiple documents need to share a visual identity (sales decks, customer reports, internal memos).
- A new brand identity is rolling out across an existing document library.
- A user has 20 inconsistent files and wants them harmonized.
- Producing template files from which others will create new docs.

## When NOT to use

- A single one-off document — formatting decisions can be local.
- The visual identity isn't decided yet — design first, then format.

## Brand contract

`format-pro` works from a small `brand.json` or `brand.yaml` that defines:

```yaml
name: ACME
typography:
  sans: Inter
  serif: Source Serif
  mono: JetBrains Mono
  scale:
    title: 28
    h1: 22
    h2: 18
    h3: 14
    body: 11
    small: 9
colors:
  primary: '#0066ff'
  primary_dark: '#0050cc'
  accent: '#ff6a3d'
  fg: '#0a0a0a'
  fg_muted: '#5a5a64'
  bg: '#ffffff'
  bg_subtle: '#f5f5f7'
spacing:
  margin: 25mm
  paragraph_after: 6pt
header:
  left: ACME Confidential
  right: '{{title}}'
footer:
  left: '© ACME {{year}}'
  center: 'page {{page}} of {{total}}'
  right: '{{date}}'
logo: ./assets/logo.png
watermark:
  text: 'DRAFT'
  enabled: false
```

All format operations reference this file.

## Per-format actions

### .docx

- Replace document styles ("Title", "Heading 1", "Heading 2", "Body Text", "Quote") with brand-defined fonts and sizes.
- Update page margins.
- Replace header / footer with brand content + tokens (`{{title}}`, `{{page}}`).
- Re-embed logo at correct size in header.
- Insert watermark if `brand.watermark.enabled`.
- Regenerate Table of Contents.

### .pptx

- Modify slide master and layouts: title placeholder font/color, body placeholder font/color/size.
- Replace background color per layout (cover / divider / content).
- Add logo to layouts that should carry it (corner of every content slide, full on cover).
- Footer with date + slide number using master placeholders.

### .xlsx

- Set workbook default font.
- Apply named styles for headers, totals, inputs, computed cells.
- Header row formatting per sheet (color, bold, freeze).
- Print setup: margins, header / footer, fit-to-page.

### .pdf

- Add header / footer via overlay (`pymupdf` or `qpdf`).
- Insert watermark.
- Add page numbers.
- Strip metadata if requested.

### Markdown / HTML

- Generate a stylesheet from the brand tokens (CSS variables).
- Inject the stylesheet into the HTML shell.
- Provide a Markdown-to-HTML render that uses the brand styles.

## Workflow

1. **Load `brand.yaml`.** Validate required fields.
2. **Detect file type.** `.docx`, `.pptx`, `.xlsx`, `.pdf`, `.md`, `.html`.
3. **Apply per-format actions.** Use the matching adapter.
4. **Preserve content.** Format updates should not touch text, data, formulas, or images (beyond the logo and watermark).
5. **Output to a new file.** Never overwrite originals.
6. **Report changes.** A short summary: which styles changed, which sections were inserted/replaced, any anomalies.

## Batch operation

For a folder of mixed files:

1. List all files.
2. Group by format.
3. Apply the format-specific adapter to each.
4. Produce a summary CSV: `input → output → status → notes`.

## Pitfalls

- **Style overrides masking the rebrand.** If documents use direct formatting instead of styles, changing the styles does nothing. Run a "strip direct formatting" pass first.
- **Tokens that don't resolve.** `{{title}}` left in the output. Validate token coverage.
- **Logo at wrong DPI.** Logo source should be 2× the target size for retina-clean rendering.
- **Watermark blocking content.** Use low opacity (10–20%) and large rotation.
- **Generated ToC out of sync.** In .docx, the user still has to F9-update. Mention this in the output.

## Output

A folder of harmonized files + a `format-report.csv` summary. Provide `computer://` links to the report and the first few outputs.
