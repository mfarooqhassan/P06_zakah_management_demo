# Client brief: Falah Islamic Bank Limited (fictional)

## The client

Falah Islamic Bank is a mid-sized Shariah-compliant bank in Karachi. It has shareholders, one
property subsidiary that it owns 70% of, and two investment account pools: pool A (general
investment accounts) and pool B (investment accounts whose holders have authorised the bank to
pay their Zakah for them). Every year it works out Zakah in a spreadsheet, moves the money into a
Zakah fund, gives it out to recipients and writes the notes for its financial statements by hand.
It has asked for a system to do this properly and the same way every year.

## What the client asks for

1. A Zakah calculation for each year end, on the net assets method: the balance sheet lines, their
   accounting value, their value for Zakah, the deductions, the Zakah base and the Zakah due.
2. The Zakah split between shareholders, the non-controlling interest and each investment pool, with
   Zakah per share and per pool unit.
3. The right accounting entries for each stakeholder class, because the bank is obliged to pay
   Zakah for its shareholders, acts as agent for pool B, and is not obliged for the others.
4. A record of the Zakah fund: money moved in, voluntary receipts, what was paid to each recipient
   and the balance left undistributed.
5. The two statements the bank must show in its notes: the calculation and attribution of Zakah,
   and the sources and application of Zakah, with the disclosures that go with them.

## What the client does not ask for

- Zakah on farm produce, minerals and livestock. The bank has none; it will state this in its
  policy note.
- The net investment assets method.
- Consolidation of several subsidiaries; the bank has one.

## Points to confirm with the Shariah adviser and the auditor

- The nisab gold price used on each year-end date and where it comes from.
- Whether the bank uses a solar year (2.577%) or a lunar year (2.5%).
- How to treat borrowing used for several purposes when no split was kept.
- Which legal basis applies where Zakah rests on a shareholders' resolution or on a contract.
- Zakah money that is paid out later than the due date, and the reason to disclose.

## Standards

AAOIFI FAS 39 (Financial Reporting for Zakah) for the accounting and disclosure, and AAOIFI Shariah
Standard 35 (Zakah) for how the base and the amount are worked out. FAS 39 does not itself say how to
calculate Zakah; SS 35 does. The rules are written in the project's own words in Stage 2, with
paragraph references; no text is copied from the standards.

## Files received

- `data/input/balance_sheet.csv`: the balance sheet at 31 Dec 2024, 31 Dec 2025 and 30 Nov 2026 (draft),
  with the client's market values, deferred profit, borrowing purposes and how each line is funded.
- `data/input/stakeholders.csv`: shares and pool units at each date.
- `data/input/client_settings.csv`: obligation case per stakeholder class, year basis, pool reserves
  and the gold price per gram at each date (illustrative figures supplied by the client).
- `data/input/zakah_fund.csv`: the client's own record of the Zakah fund for 2024 and 2025.

## Addendum (Stage 2)

Scope, rules and expected answers are now written down before any code: see `docs/PRE_BUILD_DECLARATION.md`
and `docs/RULES_FAS39_SS35.md`. The client's answers to the open points will be recorded here when they arrive.
