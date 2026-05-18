---
name: xlsx
description: Create, read, edit Excel spreadsheets (.xlsx) — sheets, formulas, formatting, named ranges, pivot tables, conditional formatting, charts, data validation. Use whenever a spreadsheet is the primary input or output: budgets, financial models, data tables, dashboards, exports, or cleaning messy tabular files.
---

# xlsx

Spreadsheets live everywhere business runs. `xlsx` produces real workbooks — formulas the user can edit, named ranges they can audit, charts they can update — not flat dumps of values.

## When to use

- Generating budgets, financial models, dashboards.
- Cleaning messy CSV/XLSX into a proper workbook.
- Exporting data to a spreadsheet the user will edit.
- Producing reports the user wants to interact with (filter, sort, pivot).

## When NOT to use

- Output is meant to be read-only — consider PDF or HTML.
- Data is structured for machines only — use CSV, JSONL, Parquet.
- A document with prose — use `docx`.

## Core libraries

- **openpyxl** — primary. Create, read, edit .xlsx with full feature support (styles, formulas, named ranges, conditional formatting, charts, data validation).
- **xlsxwriter** — write-only; sometimes better chart support.
- **pandas** — easy data → table; combine with openpyxl for styling.
- For very large files (>100K rows), use streaming mode (`openpyxl.Workbook(write_only=True)`).

## Workbook design

- **Cover / Summary sheet** for dashboards / models. KPIs, charts, links to detail tabs.
- **Assumptions sheet** for models — every number a user might change lives here. Body sheets reference it.
- **Data tabs** with raw inputs.
- **Computed tabs** with formulas referencing data + assumptions.

## Formulas

- **Reference cells, not values.** A model that says `=42` instead of `=Assumptions!B3` is read-only by default.
- **Named ranges** for anything used more than twice. `=Revenue * GrossMargin` beats `=Sheet2!B5 * Sheet2!B7`.
- **Tables** (Insert → Table) so formulas extend automatically when rows are added.
- **Volatile functions sparingly.** `NOW()`, `TODAY()`, `RAND()`, `INDIRECT()`, `OFFSET()` all trigger full-workbook recalc on any change.

## Formatting

- **Number formats** at the column level: `$#,##0`, `0.00%`, `dd-mmm-yyyy`.
- **Headers visually distinct** (bold + background fill).
- **Freeze top row** (and the first column on wide tables).
- **Column widths** sized to content, not default.
- **Conditional formatting** for thresholds, heatmaps, data bars.
- **Borders sparingly.** Banded rows + headers usually beat boxes everywhere.

## Charts

- Use native charts (`openpyxl.chart`) so the user can update them.
- Bar / column for categorical comparison. Line for time series. Stacked only when the parts add to something meaningful.
- Title states the takeaway: "Revenue grew 42% QoQ" beats "Revenue".
- Strip chart junk: legend if needed, no 3D, no gradient fills.

## Data validation

- Dropdowns for fields with closed sets (`status`, `region`).
- Number / date validators on inputs.
- Custom validators for cross-cell rules (`=A1<=B1`).

## Pivot tables

- openpyxl supports pivot tables but it is fiddly. Easier path: write the raw data + a "Pivot here" instruction, or use a pre-built template `.xlsx` with the pivot already set, replacing only the source data.

## Cleaning messy data

When the user uploads a hand-edited spreadsheet:

1. **Inspect the structure.** First 10 rows, last 10 rows, all sheet names.
2. **Identify the real header row.** Often row 3 or 4, not row 1.
3. **Drop trailing empty rows / total rows** mid-data.
4. **Standardize types** per column (dates, numbers, text).
5. **Strip whitespace and stray characters.**
6. **Output a clean workbook** with the cleaned data + a "Cleanup notes" sheet documenting what was changed.

## Workflow

1. **Define the workbook structure** before writing anything.
2. **Build the assumptions / inputs first.**
3. **Compute downstream with formulas referencing inputs.**
4. **Style** consistently — number formats, freeze panes, column widths.
5. **Charts** that highlight the key takeaways.
6. **Open the file** to verify visually. (Spreadsheets often look right in code and wrong when opened.)

## Output

Save to the workspace folder. Provide a `computer://` link.

## Pitfalls

- **Hardcoded values where a formula should be.** Output looks right; doesn't adapt to user edits.
- **Floating-point pitfalls.** Don't compare to exact 0.0; use a tolerance.
- **Date as text.** "2026-04-15" stored as a string sorts as text, not date.
- **Merged cells everywhere.** Break sorting, filtering, pivots. Avoid unless purely decorative.
- **Forgetting to set print area** on workbooks meant to be printed.
- **Auto-converting strings.** Excel turns "1/2" into a date. Use the `'` prefix or set text format.
