---
name: xlsx
description: Use whenever a spreadsheet is the primary input or output: create, read, analyze, edit, format, or validate .xlsx/.xlsm/.xltx/.csv files. Use openpyxl for workbook editing and formulas, pandas for bulk data, and markitdown for quick previews.
---

# XLSX creation, editing, and analysis

Use this skill for spreadsheet work. Python packages `openpyxl`, `pandas`, and `markitdown` are expected to be preinstalled; import them directly and install only if an import or command is missing.

## Choose an approach

- Create or edit workbooks with formulas and formatting: `openpyxl`.
- Bulk data import/export: `pandas` (`read_excel`, `to_excel`).
- Quick preview: `markitdown file.xlsx` (one `## SheetName` section per sheet; no cell coordinates, so do not use it to plan edits).
- Inspect both formulas and calculated values: load the workbook twice, once normally and once with `data_only=True`.

## Requirements for every output

- Use a professional font such as Arial or Times New Roman unless the user specifies otherwise.
- Never ship formula errors. Recalculate formula workbooks and inspect the JSON report; a zero exit status alone does not mean there are no formula errors.
- Use formulas for calculated results, not hardcoded computed values. Follow the user's exact sheet names, headers, formulas, and requested structure.
- Document assumptions and hardcoded inputs where the reader will see them (for example, with cell comments or adjacent notes), and cite a real source when applicable.
- For a workbook intended to be filled in, include a short legend identifying editable cells and one realistic example row. Do not add a sample row when editing an existing workbook.
- When editing an existing workbook, preserve its conventions and identify designated input cells first. Do not overwrite formulas or styles without a reason.

## Formula recalculation (mandatory when formulas are present)

The upstream `scripts/recalc.py` recalculates a copy with LibreOffice, writes only computed values back, and emits JSON with `status`, `total_formulas`, `total_errors`, and `error_summary`. Fix reported errors and run it again. A JSON `error` means recalculation did not happen. `not_computed` formulas (for example unsupported functions or external-workbook references) are left as-is; disclose this limitation to the user. A successful evaluation does not prove a formula is logically correct, so spot-check representative calculations.

To obtain the complete upstream scripts at the pinned revision, clone the source repository and run the tool from its skill directory:

```bash
git clone https://github.com/anthropics/skills.git /tmp/anthropic-skills
cd /tmp/anthropic-skills/skills/xlsx
python scripts/recalc.py /path/to/output.xlsx [timeout_seconds]
```

LibreOffice (`soffice`) is required by the recalculation script. The upstream `scripts/office/` helpers are used by `recalc.py` to prepare and validate the LibreOffice environment.

## Formula and workbook pitfalls

- For model inspection, `data_only=True` provides cached values but removes formulas from that in-memory view. Never save a workbook loaded only with `data_only=True`.
- An openpyxl-saved formula has no cached result until recalculation; data-only reads may return `None`.
- Write only the top-left anchor of a merged range. Preserve VBA in `.xlsm` files with `keep_vba=True`.
- Quote worksheet names containing spaces in cross-sheet formulas, e.g. `='Assumptions Inputs'!$B$5`.
- Saving with openpyxl can drop text boxes, shapes, or slicers; inspect the workbook and warn the user if those features matter.
- Set number formats explicitly for new formulas (dates, percentages, currencies); openpyxl does not infer them.
- Prefer broadly supported functions such as `SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, and `SUMPRODUCT`. Avoid relying on newer dynamic-array functions (`XLOOKUP`, `FILTER`, `UNIQUE`, `SORT`, `SEQUENCE`) when LibreOffice recalculation is needed; they may remain uncomputed.
- Check formula references and ranges for correctness even when recalculation reports no errors.

## Financial model conventions

Unless the user or existing workbook says otherwise: blue font for hardcoded inputs and scenario levers, black for formulas, green for links to another sheet, red for links to another file, and yellow fill for key assumptions or cells the user should fill. Store percentages as fractions and format as percentages; use clear unit-bearing headers, render zeros as dashes where appropriate, and show negative values in parentheses. Keep each assumption in a labeled cell and reference it from formulas; use consistent formulas across projection periods and guard against zero denominators.

## Upstream source

Based on Anthropic's `skills/xlsx`, pinned to commit `c82f95bc9d46711013adb11f692bcd915f559ce0`. The upstream directory includes the complete `SKILL.md`, `LICENSE.txt`, `scripts/recalc.py`, and `scripts/office/` helpers: https://github.com/anthropics/skills/tree/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/xlsx.
