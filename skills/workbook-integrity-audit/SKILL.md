---
name: workbook-integrity-audit
description: Use when a finance workbook (calculator, schedule, reconciliation) must be checked for formula errors, hardcodes, unit mix-ups and tie-outs before it is trusted or sent.
---

# Workbook integrity audit

Use this to check an existing workbook, not to build one. Work on made-up or de-identified data by default; real client files stay on your machine.

## Step 1: Scope
Selection, one sheet, or whole workbook. If none is stated, take the whole workbook and say so in one line.

## Step 2: Recalculate first
openpyxl writes formulas but does not compute them. Recalculate in headless LibreOffice, then read with `data_only=True`. Never judge a file whose formula cells read as empty.

## Step 3: Formula-level checks (always)
| Check | Look for |
|---|---|
| Error values | #REF!, #VALUE!, #N/A, #DIV/0!, #NAME? |
| Hardcodes inside formulas | `=A1*1.05`, `=B2*0.18` where the rate belongs in an input cell |
| Pattern breaks | a formula that differs from its row or column neighbours |
| Range edges | SUM or lookup that misses the first or last row after rows were added |
| Pasted-over cells | a value sitting where neighbours hold formulas |
| Units | rupees mixed with lakh or crore; % stored as 12 not 0.12 |
| Dates | text dates, day-month swaps, financial-year vs calendar-year headers |
| Hidden rows, columns, sheets | overrides or stale calculations |
| Broken links | external workbook references |
| Circularity | intentional or accidental |

## Step 4: Tie-outs (whole workbook)
- Every total equals the sum of its parts, and the paste sheet total equals the source total.
- Opening balance + movements = closing balance for each account and month.
- Debits and credits balance where the layout has both.
- Cross-sheet figures on a summary page equal their source cells.
- Row counts after a paste equal the source row count.

Where a tie-out fails, state the gap per period and trace it to the first break; nothing downstream matters until that is fixed.

## Step 5: Report
Line 1: PASS, or the number of findings by severity. Then a table: cell or range (named exactly, e.g. `Bank_Txns!F412`), what is wrong, why it matters, fix. Order: wrong numbers first, then fragile formulas, then style. Do not edit the file unless asked; findings first.

State what was not checked (macros, external links, protected sheets).
