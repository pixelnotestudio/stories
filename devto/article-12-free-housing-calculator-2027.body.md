Korean housing math starts with three numbers that cannot be compared as they are: a jeonse deposit, a monthly rent, and a mortgage payment. One is cash tied up, one is cash going out, and one includes principal that comes back to you as equity. Put all three on one line — **monthly real housing cost** — and the argument usually ends in thirty seconds.

That is what the ninth free PixelNoteStudio calculator does. It is one HTML page that runs in your browser: no sign-up, no email, no server, no tracking. Open it, type your numbers, and it returns:

- **Tab 1 — Jeonse vs monthly rent vs buying:** monthly real housing cost for all three, the full breakdown behind each, a ranking, and the reference mortgage payment.
- **Tab 2 — Mortgage refinance break-even:** the month a refinance pays back its prepayment fee and closing costs, and the total interest saved over the remaining term.
- **Tab 3 — 2026 Korean monthly-rent tax credit:** the 17% / 15% bracket, the ₩10,000,000 cap, national tax + local income tax, and a four-point eligibility check.

Free, in your browser (Korean interface):

- GitHub Pages mirror: https://pixelnotestudio.github.io/seller-delivery-calculators/housing-calculator/
- itch.io: https://pixelnotestudio.itch.io/housing-mortgage-tax-calculator
- All nine free calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/

The rest of this post walks through all three tabs with the calculator's own default inputs, so you can open the page, change nothing, and check every number yourself. All figures are in Korean won (₩) and the rules are Korean.

## Three tabs, one shared set of assumptions

At the top of the page, a "common assumptions" card feeds all three tabs:

| Shared input | Default | What it drives |
|---|---|---|
| Annual gross salary | ₩50,000,000 | The rent tax credit bracket (₩55M / ₩80M thresholds) |
| Expected return on cash | 3.5% a year | Opportunity cost of a deposit or down payment in Tab 1 |
| No-home household head | ✓ | Rent tax credit eligibility |
| House ≤ 85㎡ or base value ≤ ₩400,000,000 | ✓ | Rent tax credit eligibility |
| Contract in your name · registered address matches | ✓ | Rent tax credit eligibility |

Change the salary once and Tab 1's rent line and Tab 3's tax credit both move together. That is deliberate: the tax refund is part of what rent really costs.

## Tab 1 — jeonse vs rent vs buy on one monthly number

The three formulas are short:

- **Jeonse (deposit lease)** = (deposit − jeonse loan) × expected return ÷ 12 + jeonse loan × rate ÷ 12 + maintenance
- **Monthly rent** = deposit × expected return ÷ 12 + rent + maintenance − monthly rent tax credit (local income tax included)
- **Buying** = (price − mortgage) × expected return ÷ 12 + mortgage × rate ÷ 12 + maintenance + annual holding cost ÷ 12

Default inputs:

| | Deposit / equity | Loan / rent | Rate | Maintenance | Other |
|---|---:|---:|---:|---:|---:|
| Jeonse | ₩250,000,000 deposit | ₩200,000,000 loan | 3.5% | ₩150,000 / mo | — |
| Monthly rent | ₩50,000,000 deposit | ₩1,000,000 rent | — | ₩150,000 / mo | — |
| Buying | ₩400,000,000 price | ₩280,000,000 mortgage | 4.2% | ₩150,000 / mo | ₩2,000,000 / yr (property tax, insurance, repairs) |

The results:

| Option | Monthly real housing cost | Breakdown |
|---|---:|---|
| **Jeonse** | **₩879,166** | ₩145,833 opportunity cost + ₩583,333 loan interest + ₩150,000 maintenance |
| Monthly rent | ₩1,140,000 | ₩145,833 deposit cost + ₩1,000,000 rent + ₩150,000 maintenance − ₩155,833 tax credit |
| Buying | ₩1,646,667 | ₩350,000 down-payment cost + ₩980,000 mortgage interest + ₩150,000 maintenance + ₩166,667 holding cost |

- **Jeonse is the cheapest** here: ₩260,834 a month less than rent and ₩767,501 a month less than buying. Its annual cost is ₩10,549,992.
- On rent, the ₩1,870,000 annual tax credit works out to ₩155,833 a month — the same number Tab 3 calculates.
- On buying, the calculator shows a reference line: a ₩280,000,000 mortgage at 4.2% over 30 years is ₩1,369,248 a month on an equal-payment schedule, of which the first month's ₩389,248 is **principal** — your own equity, not a cost. Including principal, the cash out is ₩2,035,915 a month.

Three rules do most of the work:

1. **Principal repayment is not a cost.** It turns cash into home equity. Counting it would make buying look worse than it is, so the tool puts it on a separate line.
2. **Opportunity cost is a cost.** ₩50,000,000 sitting in a deposit at 3.5% is ₩145,833 a month you did not earn. It is real even when it never leaves your account.
3. **What is left out:** home-price growth and acquisition tax. The buy line is the pure cash cost of holding the home. If prices rise over a long stay, buying can close the gap; over one or two years it usually does not.

## Tab 2 — the refinance break-even, month by month

Defaults: ₩300,000,000 balance, 4.5% now, 3.6% offered, 25 years left, equal-payment schedule, 0.7% prepayment fee, ₩500,000 closing costs.

| Item | Result |
|---|---:|
| Monthly interest at 4.5% (first month) | ₩1,125,000 |
| Monthly interest at 3.6% (first month) | ₩900,000 |
| **Monthly interest saved** | **₩225,000** |
| Prepayment fee (₩300,000,000 × 0.7%) | ₩2,100,000 |
| Closing costs (stamp tax, bond, registration) | ₩500,000 |
| **Upfront cost** | **₩2,600,000** |
| Monthly payment, 4.5% → 3.6% | ₩1,667,497 → ₩1,518,008 (₩149,489 less) |
| Total interest left, 4.5% → 3.6% | ₩200,249,230 → ₩155,402,441 |
| **Total interest saved** | **₩44,846,789** |
| **Break-even** | **12 months** |
| **Net saving after costs** | **₩42,246,789** |

On an equal-payment loan the monthly saving shrinks a little every month because interest is a falling share of the payment, so the break-even is a month or two later than the quick estimate "upfront cost ÷ first-month saving". The calculator walks the schedule month by month instead of dividing.

How the rate gap changes the answer (₩300,000,000, 25 years, equal payment, same 0.7% + ₩500,000 costs):

| Old → new rate | Break-even | Total interest saved |
|---|---:|---:|
| 4.5% → 4.0% | 21 months | ₩25,196,074 |
| 4.5% → 3.6% | 12 months | ₩44,846,789 |
| 4.5% → 3.0% | 7 months | ₩73,459,048 |
| 4.5% → 2.5% | 6 months | ₩96,494,169 |

On an interest-only (bullet) loan the monthly saving is constant: 4.5% → 3.6% saves ₩67,500,000 over 25 years with a ₩2,600,000 upfront cost and a 12-month break-even (₩64,900,000 net).

Edge cases are handled instead of showing a misleading number: a new rate at or above the old one shows "no savings — switching loses money"; zero upfront cost shows "break-even immediately (0 months)"; a cost that cannot be recovered within the remaining term is flagged as unrecoverable.

## Tab 3 — the 2026 rent tax credit, checked on one screen

The rules for the 2026 tax year (claimed in the January–February 2027 year-end settlement):

- **Rate:** 17% if gross salary is ₩55,000,000 or less *and* comprehensive income is ₩45,000,000 or less; 15% up to gross salary ₩80,000,000 (comprehensive income ₩70,000,000); nothing above that.
- **Cap:** annual rent up to ₩10,000,000 per household (couple combined).
- **Tax:** national tax credit + local income tax at 10% of it — the total is the national credit × 1.1.
- **Eligibility in four checks:** salary under ₩80M · no-home household head (or a qualifying household member) · house ≤ 85㎡ or base value ≤ ₩400,000,000 · contract in your name and the registered address matches the lease.

With the defaults — ₩50,000,000 salary, ₩1,000,000 monthly rent (₩12,000,000 a year):

- 17% bracket
- ₩12,000,000 × 17% would be ₩2,040,000, but the ₩10,000,000 cap applies, so ₩2,000,000 is excluded
- National tax credit **₩1,700,000** + local income tax **₩170,000** = **₩1,870,000** a year, about **₩155,833** a month
- The maximum for this bracket is ₩1,870,000

Other cases the same screen handles:

| Salary | Monthly rent | Rate | Annual credit (incl. local tax) |
|---|---|---:|---:|
| ₩50,000,000 | ₩500,000 | 17% | ₩1,122,000 |
| ₩50,000,000 | ₩1,000,000 | 17% | ₩1,870,000 |
| ₩60,000,000 | ₩1,000,000 | 15% | ₩1,650,000 |
| ₩85,000,000 | ₩1,000,000 | — | ₩0 (not eligible) |

Two 2026 changes are noted in the tool: a spouse living apart can claim their own rent (the ₩10,000,000 cap is combined), and a household with three or more children may use a 100㎡ limit. The bases are the National Tax Service year-end settlement guide and Article 95-2 of the Restriction of Special Taxation Act as of December 2026.

One warning from the checklist: the tax credit is money back only if you claim it. Following the deposit timeline and collecting the receipts costs nothing; missing the January–February window costs the full ₩1,870,000.

## Why a browser page instead of a spreadsheet

A spreadsheet is good at keeping a record. A question like "should we renew the jeonse or take the monthly-rent offer" is asked at the kitchen table, on a phone, with no file open. A single HTML page answers it in seconds:

- Nothing you type leaves the browser — no analytics, no accounts, no requests.
- It works offline, and it is small enough to save to your phone.
- The source is MIT-licensed on GitHub: https://github.com/pixelnotestudio/seller-delivery-calculators
- It is Korean-language because the rules are Korean: the tax credit thresholds, the jeonse loan mechanics, the holding costs.

## When you want to keep the numbers: the $1.99 tracker

If the calculator ends the argument and you need somewhere to put the result — the lease-renewal comparison, the refinance offer, the rent receipts for the settlement — there is a companion workbook, **2027 Rent vs Buy, Housing Cost & Mortgage Tracker** (8-sheet Excel + 10-page PDF guide, $1.99):

- Rent vs jeonse vs buy on monthly real cost, with a 3-year net-cost view
- 4-loan comparison and refinance break-even
- 2026 Korean housing deductions: rent credit 15% / 17%, housing subscription, jeonse-loan interest, mortgage interest
- 24-month housing and utility logs, and a 40-point move-in checklist

Get it from:

- Gumroad: https://pixelnotestudio.gumroad.com/l/2027housing
- Payhip: https://payhip.com/b/H06Uz
- Ko-fi: https://ko-fi.com/s/cef366d96b

Korean edition (8 sheets in won, 10-page guide, ₩12,000): [Kmong gig #961007 — under review](https://kmong.com/gig/961007) and the PixelNoteStudio Smart Store: https://smartstore.naver.com/pixelnotestudio

The calculator stays free. If you only need the answer, use it, close the tab, and keep your ₩1.99.

*Disclosure: I make the calculators and the templates under the PixelNoteStudio name. The calculators are free and carry no affiliate links. Figures are the calculator's illustrative defaults — housing rules, loan terms and tax depend on your contract, household and tax situation. This is arithmetic and planning organisation, not financial, legal or tax advice.*
