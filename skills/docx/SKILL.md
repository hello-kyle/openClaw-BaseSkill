---
name: docx
description: Create, read, edit Word documents (.docx) programmatically — headings, tables of contents, styles, page numbers, headers/footers, tables, images, tracked changes, comments. Use whenever the user wants a Word doc, a formal report, a memo, a letter, a contract draft, or asks to edit an existing .docx.
---

# docx

`docx` builds Word documents with real styles, navigable headings, and clean structure — not formatted text dumped into a document.

## When to use

- The user asks for a Word document, a report, memo, letter, proposal, contract.
- Existing .docx needs editing (find/replace, add sections, restyle).
- Templated documents at scale (one per customer, one per case).
- A long-form piece needs to ship in an office-friendly format.

## When NOT to use

- Slide-based deliverable → `pptx`.
- Spreadsheet → `xlsx`.
- PDF as the final deliverable → produce in docx, then convert; or generate from HTML via `pdf-pro`.

## Core library

- **python-docx** for create/read/edit.
- For PDF conversion at the end: LibreOffice headless (`soffice --headless --convert-to pdf`) preserves formatting better than ad-hoc converters.

## Document structure

- **Title** (Title style).
- **Cover information** — author, date, version, classification — usually as a table or styled paragraphs.
- **Table of contents** — driven by Heading 1/2/3 styles. Word generates it from the styles; users update with Ctrl/Cmd-A → F9.
- **Body** — sections using Heading 1 styles. Sub-sections at Heading 2/3.
- **Tables, figures, code blocks** as needed.
- **Appendices.**
- **References.**

## Style discipline

- **Use named styles, not direct formatting.** "Heading 1", "Body Text", "Quote". Direct formatting is unmaintainable.
- **Modify styles centrally.** Change the style once; the whole doc updates.
- **Heading levels are semantic.** H1 = section, H2 = sub, H3 = subsub. Don't skip levels.
- **Page numbers in footer** from "section 2 onward" (cover stays unnumbered).
- **Headers** for chapter/section name on long docs.

## Tables

- Use `add_table(rows, cols)` then fill.
- Apply a table style for borders, header shading.
- For data tables, header row stays on each page break (set `repeat_header`).
- Avoid nested tables — they break export/conversion.

## Images

- `add_picture(path, width=Cm(15))` — always set width; otherwise images render at native pixel density and may overflow.
- For diagrams, prefer SVG → export to PNG/EMF first; Word doesn't render SVG.

## Tracked changes & comments

- python-docx exposes comments via the OOXML; for full tracked changes, edit the underlying XML or use a higher-level wrapper.
- Always note in the output whether changes are "live" (visible only with track changes on) vs. baked in.

## Find / replace

For templated documents:

```python
for para in doc.paragraphs:
    for run in para.runs:
        run.text = run.text.replace('{{customer_name}}', name)
# Don't forget table cells:
for table in doc.tables:
    for row in table.rows:
        for cell in row.cells:
            for para in cell.paragraphs:
                ...
```

Walking *runs* not paragraphs preserves formatting. Replacing paragraph text directly loses bold/italic.

## Workflow

1. **Outline.** Heading 1 / 2 / 3 structure first. This is the document spine.
2. **Pick or define styles.** Headings, body, quote, code, caption, table styles.
3. **Write the body.** Use the styles, never direct formatting.
4. **Insert tables / figures.** Captioned, sized.
5. **Generate the ToC.** Word builds it from heading styles.
6. **Page setup.** Margins, page numbers, headers.
7. **Final pass.** Print preview / pagination check.

## Editing existing docs

- **Find / replace** with run-walking (above).
- **Append section.** Add new heading + body at the end.
- **Insert section.** Harder — XML-level. Acceptable approach: rebuild the doc by reading existing sections + inserting new ones.
- **Restyle.** Modify the styles part; the body picks up automatically.

## Output

Save to the user's workspace folder. Provide a `computer://` link. For PDF: convert with LibreOffice headless after save.

## Pitfalls

- **Direct formatting instead of styles.** Maintenance nightmare. Style everything.
- **Missing ToC update prompt.** ToC in .docx doesn't auto-update on open. Mention this if the doc has one.
- **Images without size.** Render huge or tiny depending on screen.
- **Tables nested or overflowing.** Reach for plain prose if the table is unwieldy.
- **Font missing on recipient machine.** Stick to common fonts or embed.
