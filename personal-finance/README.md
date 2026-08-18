# Personal finance archive

Year → month folders for Lovin J Maxwell. Add each month’s statements here; keep the living picture in `PROFILE.md`.

This GitHub repo (`lovinmaxwell/finance`) is **public**. Raw PDFs and card screenshots stay in each `source/` folder on disk and are gitignored. Summaries in markdown/yaml are what get committed.

## Layout

```text
personal-finance/
  PROFILE.md                 living snapshot (read this first)
  profile.yaml               same snapshot, structured
  accounts.yaml              banks and cards (masked)
  _template/                 copy this when a new year needs months
  _inbox/                    drop files here if you have not sorted them yet
  loans/                     gold loan + Qatar personal loan
  2026/
    README.md                year rollup
    source/                  year-level tracker exports
    07-july/                 month pack
      month.md
      budget.yaml
      qnb-current-transactions.csv
      source/                payslip + bank PDF (local only)
    08-august/
    09-september/            … 12-december/
```

## How to add a month

1. Use the existing folder `YYYY/MM-monthname/` (or copy `_template/`).
2. Put the payslip, QNB statement, card screenshot, and transfer receipt in that month’s `source/`.
3. Fill `budget.yaml` with the expense-tracker numbers.
4. Write what changed in `month.md`.
5. If you have a current-account PDF, add rows to `qnb-current-transactions.csv` (merchant names only — no account numbers).
6. Update `PROFILE.md` and the year `README.md`.

Unsorted dumps go in `_inbox/` until you know the month.

## What already is here (Aug 2026)

| Period | What was filed |
|---|---|
| 2026-07 | Payslip, QNB current statement, expense tracker, India transfer (sent) |
| 2026-08 | Expense plan + QNB Visa snapshot (statement PDF still needed) |
| 2026-09 | Expense plan only |
| Loans | India gold loan + Qatar personal loan tracker |

## Privacy rules

- Mask account numbers (last 4 only) in any committed file.
- Do not commit IBANs, full card numbers, CVV, addresses, or other people’s account numbers.
- Make this repository **private** before you stop gitignoring PDFs.
