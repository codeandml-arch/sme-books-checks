# SME Books Checks

Two skills for Indian accountants and SME finance teams. Both run inside your Claude session on files you provide. The plugin has no server, no connector and no script, and it sends nothing anywhere itself. Anything you paste or attach goes to Claude as part of your normal conversation, so use made-up or de-identified data unless your own policy allows more.

## Skills

- **gstr2b-purchase-recon**: reconciles a GSTR-2B JSON download against a purchase register. It normalises invoice numbers, matches one to one in three passes (exact, probable, possible), and produces a four-tab workbook whose totals tie. It lists mismatches only and does not decide ITC eligibility.
- **workbook-integrity-audit**: checks a finance workbook for error values, hardcoded rates, pattern breaks, unit mix-ups and failed tie-outs, then reports findings by cell.

## Install

Install from the Claude directory (claude.ai/directory) once listed. To try it before then in Claude Code: clone this repo and run `claude --plugin-dir ./sme-books-checks`.

Then ask, for example: "Reconcile this GSTR-2B JSON with this purchase register."

## Example (made-up data)

| Supplier | Books invoice | 2B invoice | Taxable (Rs) | Status |
|---|---|---|---|---|
| Supplier A | 0042 | 42 | 10,000.00 | Matched |
| Supplier B | B-220 | B-220 | 5,000.00 | Value mismatch (IGST differs by Rs 40) |
| Supplier C | C/15 | C15A | 8,000.00 | Probable, number differs |
| Supplier D | D-7 | not in 2B | 2,500.00 | In books only: ITC at risk |
| Supplier E | not in books | E-91 | 1,200.00 | In 2B only: check for unbooked purchase |

## License

MIT.

[Privacy](https://github.com/codeandml-arch/sme-books-checks/blob/main/PRIVACY.md)
