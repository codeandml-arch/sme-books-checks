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
- Invoice number: uppercase, keep only letters and digits, then drop zeros from the start of the whole number only (a lone `0` stays). `0045` and `45` become the same key; `INV/010` and `INV/10` stay apart, and so do `INV/001` and `INV1` (pass 2 picks those up when date and value agree). Keep the original in a separate column for the report.
- GSTIN: uppercase, trimmed, 15 characters. Flag any that are not.
- Dates to one format; tax amounts to two decimals; amounts as Decimal, not float.
- Credit and debit notes are separate documents with their own sign. Do not net them silently into invoices.

## Three-pass match (one to one)
One line means one document: first add up the rate-wise rows of one voucher or 2B invoice entry. A second voucher or entry with the same GSTIN and number stays a separate line; flag it "repeated on books" or "repeated on 2B".

**Each 2B line and each book line is used once.** Finish each step over all unused lines before the next, and take both lines out as soon as they pair. Where several lines qualify, take the closest date, then the smallest tax difference, then file order. A "close date" is within 3 days (you set it).

1. Exact: same supplier GSTIN, same normalised invoice number, close date. Pair those with every tax head within tolerance (you set it, default Rs 1) first: "Matched". Then pair the rest: "Value mismatch".
   Same GSTIN and number but the dates are not close: "Probable, date differs".
2. Same supplier, same invoice date and same taxable value, invoice number differs (typo or prefix): label "probable, number differs".
3. Same supplier, taxable value equal within tolerance, close date: label "possible". Needs a human look. List first the pairs whose normalised numbers have the same digits (letters removed) or differ by one character; list the rest below as "number unrelated". Never drop a pair.

Never auto-accept pass 2 or 3 as ITC.

## Check rows (made-up)
Run these through the code before trusting it on a file. One supplier, same GSTIN on both sides.

| Case | 2B lines | Book lines | Must come out as |
|---|---|---|---|
| Entered twice | A-1, 01-04, taxable 1,000, tax 180 | A-1, 01-04, 1,000, 180, two vouchers | 1 Matched, 1 In books only (repeated) |
| Same number, far date | B-7, 01-04, 500, 90 | B-7, 01-06, 500, 90 | Probable, date differs (not Matched) |
| Inner zero | INV/010, 05-04, 2,000, 360 | INV/10, 20-05, 3,000, 540 | 1 In 2B only, 1 In books only |
| Leading zero | 45, 07-04, 800, 144 | 0045, 07-04, 800, 144 | Matched |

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
