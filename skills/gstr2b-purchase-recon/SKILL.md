---
name: gstr2b-purchase-recon
description: Use when reconciling a GSTR-2B download against a purchase register (Tally, Busy, Zoho, Excel) to find ITC mismatches.
---

# GSTR-2B vs purchase register

Real GSTINs, invoices and client files are client data and stay on your machine. Work on made-up data by default, or on pasted columns with the values removed.

## Inputs
1. GSTR-2B JSON from the GST portal. Read it directly; the portal's Excel has merged cells and nested headers that break lookups. Inspect the actual keys first (print the top two levels) instead of assuming names. In the usual layout, supplier-wise B2B invoices carry supplier GSTIN, invoice number, date, invoice value, taxable value and the IGST, CGST, SGST and cess amounts.
2. Purchase register: an export from Tally, Busy, Zoho or plain Excel. Auto-detect the header row (exports often have title rows above it), strip commas and spaces from numbers, and map columns to: supplier GSTIN, invoice number, invoice date, taxable value, IGST, CGST, SGST, cess.

## Normalise before matching
- Invoice number: uppercase, drop spaces, slashes and hyphens, then drop leading zeros from every run of digits (so `INV/001`, `inv-0001` and `INV1` all become `INV1`). Keep the original in a separate column for the report.
- GSTIN: uppercase, trimmed, 15 characters. Flag any that are not.
- Dates to one format; tax amounts to two decimals; amounts as Decimal, not float.
- Credit and debit notes are separate documents with their own sign. Do not net them silently into invoices.

## Three-pass match (stop each row at its first match)
1. Exact: same supplier GSTIN and same normalised invoice number, tax amounts within a tolerance you set (default Rs 1).
2. Same supplier, same invoice date and same taxable value, invoice number differs (typo or prefix): label "probable, number differs".
3. Same supplier, taxable value equal within tolerance, date within a few days: label "possible". Needs a human look. List first the pairs whose normalised numbers have the same digits (letters removed) or differ by one character; list the rest below as "number unrelated". Never drop a pair.

Never auto-accept pass 2 or 3 as ITC.

## Output workbook (four tabs)
- Reconciliation: side by side, with a status of Matched, Value mismatch (show the difference by tax head), Probable, Possible.
- In books only: not in 2B. ITC at risk; follow up with the supplier. First rule out your own errors: a voucher entered twice or a GSTIN typed short goes in the action column as "Fix our books", not "Chase supplier".
- In 2B only: not in books. Possible unbooked purchase, or someone else's invoice.
- Supplier-wise summary: counts and tax totals per GSTIN.

Totals at the top must tie: books total = matched + value-mismatch + probable + possible + books-only; 2B total = matched + value-mismatch + probable + possible + 2B-only. Probable and possible stay outside matched ITC.

Save the workbook after a recalculation (LibreOffice headless) so totals show when opened. Add a rate check: flag any line whose tax is not a standard GST rate on its taxable value, and flag for review any inter-state supplier (first two digits of GSTIN differ from the recipient's) charged CGST/SGST; place of supply can make it correct, e.g. hotel stay, restaurant, or an event in the supplier's state.

## Limits
Timelines and conditions for claiming ITC, blocked credits, reverse charge and the reporting period of each invoice are legal judgements. This skill lists mismatches; it does not decide eligibility. Check current rules before any statement about what is claimable.

Run the `workbook-integrity-audit` skill on the output before it is used.
