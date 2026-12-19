![Zakah Management](assets/logo_banner.png)

# Zakah Management on ERPNext (AAOIFI FAS 39 and Shariah Standard 35)

**Showcase.** A working yearly Zakah calculation for an Islamic bank, built on ERPNext (Frappe v16). The bank loads its
ledger balances, the system works out the Zakah base and the Zakah due, splits it between the four groups who bear it,
and prints the statements for the board. Every entry the system makes is a real, balanced debit and credit in the
ERPNext ledger, saved as a draft for the accountant to review.

The client is fictional: **Falah Islamic Bank Limited**. Every name and amount is demonstration data, in PKR.

## What the client gets

| Part | What it gives the client |
|---|---|
| Nisab price records | The approved gold and silver prices, with the Shariah board's approval reference |
| Account mapping | Each ledger account placed in the calculation: an asset for Zakah, a deductible liability, or neither |
| Zakah run | One calculation for one Zakah date, loaded from the ledger, checked, reviewed and then locked so the result is frozen |
| Posting | Year-end entries and payments to the Zakah fund, as draft journal entries; nothing is posted twice |
| Printed statements | Calculation and attribution of Zakah, sources and application of Zakah, and a board pack, each with the bank's logo |
| Home page | Banner, count cards, three charts and eight daily buttons, one click to each screen |
| Client guide | A plain PDF that teaches each button, step by step, for ordinary employees |

## The rules followed

| Rule | Where it comes from |
|---|---|
| Net assets method: Zakah on zakatable assets less deductible liabilities | SS 35 2/1; FAS 39 13a |
| Rate of 2.577% on a solar-year basis | SS 35 3/3 |
| Nisab is the lower of the gold value and the silver value; Zakah is due only if the base reaches it | SS 35 3/2/2 |
| Where the standard is silent, the Shariah supervisory board decides, and the statements say so | FAS 39 13b |
| Zakah is shown for the institution's own equity, for non-controlling interest and for each pool | FAS 39 13e, 13h, 13i |
| The Zakah fund is separate from the institution; transfers and sources are disclosed | FAS 39 13k, 14 |

## The journal entries

| Case | Debit | Credit |
|---|---|---|
| A: the bank bears Zakah on its own equity | Zakah expense | Zakah payable |
| B: the bank pays as agent for Pool B holders | Distributable reserve of Pool B holders (and Receivable from Pool B holders if the reserve is short) | Zakah payable |
| C: the group pays its own Zakah | Nothing is posted; the amount is disclosed | |
| A transfer to the Zakah fund | Zakah payable | Cash |
| A transfer beyond what is payable | Advance Zakah | Cash |

A reopened run posts only the difference from what was posted before.

## Headline figures (as at 31 December 2025)

| | PKR |
|---|---|
| Zakah base | 16,159,084,663.63 |
| Nisab used (the lower of gold 3,077,000.00 and silver 257,191.20) | 257,191.20 |
| Zakah due at 2.577% | 416,419,611.78 |
| Borne by shareholders | 186,071,961.94 |
| Borne by non-controlling interest | 19,725,986.66 |
| Pool A holders | 125,087,074.91 |
| Pool B holders | 85,534,588.27 |

The four amounts add up to the Zakah due. The figures come from the project's calculation engine and match reference
results worked out separately by an independent calculation. A release check of 11 points passes.

## Screens

**Home page: banner, count cards, charts and the eight daily buttons**

![Home page: banner, count cards, charts and the eight daily buttons](screenshots/01_home_page.png)

**A locked Zakah run: base, nisab and Zakah due**

![A locked Zakah run: base, nisab and Zakah due](screenshots/02_zakah_run.png)

**The calculation and attribution statement, with the bank's logo**

![The calculation and attribution statement, with the bank's logo](screenshots/03_calculation_statement.png)

**The board pack: summary for the board**

![The board pack: summary for the board](screenshots/04_board_pack.png)

**The approval page of the board pack**

![The approval page of the board pack](screenshots/05_approval_page.png)

**A year-end journal entry: Zakah expense and Zakah payable**

![A year-end journal entry: Zakah expense and Zakah payable](screenshots/06_year_end_entry.png)

## In this repository

| File | What it is |
|---|---|
| `CLIENT_BRIEF.md` | What the client asked for |
| `DEMO_SCRIPT.md` | A ten-minute walk-through of the screens |
| `screenshots/` | The screens of the finished system |

## What is not published

The calculation engine, the ERPNext app and the automated checks are not published here. The full source and the sealed
handover pack are delivered in a paid engagement.

## Limits

- Whether the Zakah fund was invested or held in a Qard account, and the subsidiaries' reconciliation and disputes, are
  not kept in the system. The statements say so, and the client's finance team completes them.
- The method, the rate, the rulings where the standard is silent and who bears the Zakah are policy choices. They need
  confirmation by the bank's Shariah supervisory board and auditor before real use.
- This is a portfolio build for a fictional client. It has not been audited, and nothing here is a Shariah ruling. The
  licensed text of the standards was not reproduced; the rules are described in my own words with paragraph references.

## Rights

All rights reserved. See `LICENSE`. Enquiries: through my LinkedIn profile, linked on my GitHub profile.
