# Qatar personal loan

Status: **active** — auto EMI from QNB current

| | QAR |
|---|---:|
| EMI (auto principal 31 Jul 2026) | 4,158.00 |
| Budget line on the expense sheet | 4,200.00 |
| Life insurance (1 Jul 2026) | 32.31 |
| Outstanding after Jul tick | 87,775.29 |
| Earlier tracker headroom | ~96,091 remaining of ~130,000 original |

## Payment timer (from the loan sheet)

| # | Due | Paid? | Outstanding after |
|---|---|---|---:|
| 1 | 26 Jun 2026 | yes | 91,933.29 |
| 2 | 26 Jul 2026 | yes | 87,775.29 |
| 3 | 26 Aug 2026 | no | 87,775.29 |
| … | 26th each month | | |
| last | ~26 Nov 2028 | | 0.00 |

Jun → Jul drop is 4,158 QAR, matching the 31 Jul auto debit.

## Rules on the sheet

- Skip extra stress in **Feb, Mar, Apr** (air-ticket months).
- Auto-mark paid on the 30th in that tracker.
- Estimated last payment **Nov 2028** if the skip-month pattern holds.

Qatar current-account proof: `../2026/07-july/qnb-current-transactions.csv` rows on 1 Jul (insurance) and 31 Jul (principal).

Local file: `source/gold-and-personal-loan-tracker.pdf`
