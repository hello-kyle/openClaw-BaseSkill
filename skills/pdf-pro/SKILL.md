---
name: pdf-pro
description: Read, extract, merge, split, rotate, watermark, encrypt, fill forms, and OCR PDFs. Also produce new PDFs from HTML or Markdown. Use whenever the user mentions a .pdf file, asks to "combine PDFs", "extract from a PDF", "fill out this form", or wants a generated report in PDF.
---

# pdf-pro

PDF is the universal format that nobody enjoys working with. `pdf-pro` covers the everyday operations: read, transform, generate.

## When to use

- The user uploads or references a .pdf file.
- The user asks to merge / split / rotate / watermark a PDF.
- Form-filling on an existing PDF form.
- Extracting tables, text, or images from PDFs.
- OCR on scanned PDFs to make them searchable.
- Encrypting / decrypting / removing password.
- Producing a final report or invoice as a PDF.

## Capabilities

### Reading & extraction

- **Text extraction** preserving reading order. Use a layout-aware library (`pdfplumber`, `pymupdf`/`fitz`) — not raw `pypdf` for prose.
- **Table extraction.** `pdfplumber` for ruled tables; `camelot` for tougher ones. Inspect the output; PDFs often look right and contain reading-order glitches.
- **Image extraction.** Pull embedded images with preserved DPI.
- **Form field reading.** Enumerate fields, types, and current values.

### Transformation

- **Merge.** Combine N PDFs into one, preserving bookmarks where possible.
- **Split.** By page range, by bookmark, or one-file-per-page.
- **Rotate.** Per page or whole document.
- **Crop / resize.** When the source has bad margins.
- **Watermark.** Text or image, with opacity. Behind or above content.
- **Page numbering** added in a footer.
- **Reorder / delete pages.**

### Forms

- **Read fields** (`field_name`, `type`, `value`, `options` for dropdowns).
- **Fill values** programmatically.
- **Flatten** the form so values are baked in (recipient can't edit).

### Security

- **Encrypt** with user / owner password.
- **Decrypt** if the password is provided.
- **Strip metadata** (author, title, software) before sharing.

### OCR

- For scanned PDFs (image-only), run OCR (`pytesseract`, `ocrmypdf`).
- Produces a searchable PDF — original layout preserved, text layer added.
- For multi-language docs, configure the language pack.

### Generation

- **From HTML/CSS:** `weasyprint`, `playwright print-to-pdf`. Both support modern CSS.
- **From Markdown:** convert to HTML first, then to PDF, with a CSS stylesheet.
- **From scratch:** `reportlab` for programmatic layout (rare; HTML route is usually nicer).
- Always embed fonts. Test on a clean machine.

## Workflow

1. **Identify the task.** Read / transform / form-fill / generate?
2. **Pick the right library.** Don't use `pypdf` for everything — its text extraction is poor.
3. **Read first, then transform.** Print page count, first-page text, and form field list before doing anything destructive.
4. **Copy, don't mutate.** Output to a new file. Keep the original.
5. **Verify the result.** Open the output. For form fills, re-read the values. For OCR, search for a few terms you know should be there.

## Library quick-reference

- `pdfplumber` — best general extraction, table extraction.
- `pymupdf` / `fitz` — fast text/image extraction; merge, split, watermark.
- `pypdf` — basic transforms (merge, split, rotate); avoid for text extraction.
- `reportlab` — generate from scratch.
- `weasyprint` — HTML/CSS → PDF.
- `ocrmypdf` — OCR a scanned PDF with full text layer.
- `qpdf` — CLI for encryption, linearization, structural fixes.

## Output rules

- Always save to a new path; never overwrite the input by default.
- File names: `<original-name>-<operation>.pdf` (e.g. `invoice-merged.pdf`).
- For batch jobs, write a summary CSV: input → output → status → notes.

## Pitfalls

- **`pypdf` text extraction.** Returns garbled order on multi-column layouts. Use `pdfplumber` or `pymupdf` instead.
- **Form-fill without flatten.** The recipient sees a "Fill out the form" button — confusing.
- **Missing fonts.** PDFs that render fine in dev show as ☐☐☐ on the recipient's machine. Embed.
- **Huge file sizes after merge.** Re-compress images; strip unused resources.
- **OCR on a non-image PDF.** Wastes time and degrades text quality. Detect first.
