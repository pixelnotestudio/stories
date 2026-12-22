# I Built a Free Single-File HTML Calculator for Compound Growth, Emergency Funds and Real Value

Save ₩500,000 a month at 4.5% and how long until you hit ₩30,000,000? Most people divide: 30 million ÷ 500 thousand = 60 months. The real answer, with interest and Korean interest income tax (15.4%), is **46 months** — 3 years and 10 months.

Then subtract inflation at 2.5% and the ₩30,530,592 sitting there in month 46 is worth only **₩27,773,274** in today's money. If your real goal is "₩30 million in today's money," it takes **51 months**. Five months of difference, just from which yardstick you pick.

That is the calculator I wished existed every time I opened a savings app: enter a starting balance, a monthly amount and a rate, and get months to goal, pre-tax and after-tax interest, inflation-adjusted real value, and an emergency fund target — all in one screen.

**Free calculator #10 (KR / EN):** https://pixelnotestudio.github.io/seller-delivery-calculators/savings-calculator/

- itch.io mirror: https://pixelnotestudio.itch.io/savings-goal-calculator
- All 10 free calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/
- Source (MIT, single HTML file): https://github.com/pixelnotestudio/seller-delivery-calculators

No sign-up, no email, no tracking. Everything runs in the browser tab, offline, with zero dependencies.

## What the calculator takes

| Step | Input | Default |
| --- | --- | --- |
| 0. Interest terms | Annual rate | 4.5% (chips 2%–6%) |
| | Interest mode | Monthly compounding (or simple interest) |
| | Interest income tax | 15.4% standard / 9.9% ISA / 0% tax-free |
| | Inflation | 2.5% (chips 1.5%–4%) |
| 1. Savings plan | Starting balance | ₩5,000,000 |
| | Monthly saving | ₩500,000 |
| | Goal amount | ₩30,000,000 |
| Emergency fund | Monthly essentials | ₩2,000,000 |
| | Current emergency fund | ₩2,000,000 |
| | Target months | 3 / 6 / 9 / 12 |

It returns two blocks: **months to goal** with the full interest / tax / real-value breakdown and a yearly chart and table; and **emergency fund** — target, months covered today, gap and months to fill it.

## The math under the hood

Monthly deposits are assumed at the end of each month.

- Monthly compounding: `FV(n) = P₀ × (1+i)ⁿ + M × ((1+i)ⁿ − 1) ÷ i`, where `i = annual rate ÷ 12`. If `i = 0`, `FV = P₀ + M × n`.
- Simple interest: `FV(n) = P₀ + M × n + P₀ × i × n + M × i × n × (n − 1) ÷ 2`
- Tax: `interest = FV − (P₀ + M × n)`; `tax = interest × tax rate`; `after-tax balance = FV − tax`
- Real value: `after-tax balance ÷ (1 + inflation)^(n ÷ 12)`
- Months to goal: the first month `n` (1 to 1,200) where the after-tax balance reaches the goal. If it is not reached within 100 years, it shows "100+ years".
- Real goal month: the first `n` where the after-tax balance reaches `goal × (1 + inflation)^(n ÷ 12)`.
- Emergency fund: `target = monthly essentials × months`. Months covered now = current fund ÷ essentials. Fill time uses the same monthly-compounding math as above.

## Default result: 46 months, ₩30,530,592 after tax

| Item | Value |
| --- | ---: |
| Months to goal | **46 months (3 yr 10 mo)** |
| Principal paid in | ₩28,000,000 |
| Pre-tax interest | ₩2,991,244 |
| Interest income tax (15.4%) | ₩460,652 |
| After-tax interest | ₩2,530,592 |
| **After-tax balance** | **₩30,530,592** |
| Over goal | +₩530,592 |
| Real value (2.5% inflation) | ₩27,773,274 |
| Real value − goal | ₩2,226,726 short |
| Real-goal month | 51 months (4 yr 3 mo) |

The yearly chart and table show where the compounding starts to pull its weight:

| Year | Principal | After-tax interest | After-tax balance |
| --- | ---: | ---: | ---: |
| Year 1 | ₩11,000,000 | ₩300,338 | ₩11,300,338 |
| Year 2 | ₩17,000,000 | ₩847,663 | ₩17,847,663 |
| Year 3 | ₩23,000,000 | ₩1,653,323 | ₩24,653,323 |
| Year 4 | ₩29,000,000 | ₩2,729,187 | ₩31,729,187 |

## What changes when you change one number

Every row below was checked against the live calculator.

| Scenario | Months | After-tax balance / note |
| --- | ---: | --- |
| Default (4.5% monthly compounding, 15.4% tax) | 46 | ₩30,530,592 |
| Simple interest 4.5% | 46 | ₩30,371,444 |
| 0% interest | 50 | ₩30,000,000 |
| 0% tax | 45 | ₩30,377,329 |
| ISA 9.9% tax | 45 | ₩30,092,473 |
| 4% inflation | 46 | real value ₩26,268,832 · real goal 4 yr 7 mo |
| No starting balance | 55 | ₩30,019,547 |
| No monthly saving, 3% a year | 775 | 64 yr 7 mo |
| ₩3M/month at 6% to ₩1B | 202 | 16 yr 10 mo · ₩1,000,597,564 |
| Simple 8%, ₩1M/month to ₩100M | 72 | 6 yr · ₩100,476,640 |

A few things stand out:

1. **Tax and ISA**: from 46 months to 45 months. One month sounds small, but the 15.4% rate eats ₩460,652 of the interest in the default case; an ISA at 9.9% (or tax-free 0%) keeps more of the same interest. Over a longer horizon the gap grows.
2. **Simple vs compounding**: at the same 4.5%, simple interest ends 46 months at ₩30,371,444 — ₩159,148 less than monthly compounding. The longer the horizon, the wider the gap.
3. **Starting balance**: starting from zero at ₩500,000/month takes 55 months instead of 46. The first ₩5,000,000 saves 9 months. A lump sum early is worth more than the same amount spread out later.
4. **Inflation**: 46 months to hit the nominal goal, 51 months in real terms at 2.5%, and 4 yr 7 mo at 4%. This is why "save ₩30 million" should be written as "save ₩30 million in today's money".
5. **Edge cases**: with 0% monthly saving and 0% rate it shows "100+ years" plus the warning that the balance never grows. Starting balance already above the goal shows "Already reached" at 0 months; a goal of 0 asks you to enter a goal.

## Emergency fund: 6 months is ₩12,000,000

| Item | Value |
| --- | ---: |
| Monthly essentials | ₩2,000,000 |
| Target (6 months) | **₩12,000,000** |
| Current emergency fund | ₩2,000,000 |
| Covered now | 1.0 month |
| Gap | **₩10,000,000** |
| At ₩500,000/month | 20 months |

Switch the target to 3 / 6 / 9 / 12 months and the target becomes ₩6M / ₩12M / ₩18M / ₩24M on ₩2,000,000 of essentials. When the current fund is above the target, it flips to "Enough" with a ₩0 gap.

An emergency fund is easier to judge in **months** than in won. A ₩4,000,000 account looks comfortable until you write down ₩3,200,000 of monthly essentials — that is 1.2 months. Put monthly essentials (rent, utilities, phone, insurance, loan interest, food, subscriptions) into the field and the page tells you how many months you actually have, the gap to six months, and how long your monthly saving takes to close it.

## Building it: one HTML file, two languages, 4,636 checks

A few implementation notes in case you want to build something similar.

- **Single file, zero dependencies.** HTML, CSS and JavaScript live in one `index.html` (64,452 bytes). No CDN, no fonts, no analytics. It works offline and can be embedded in an iframe or hosted on GitHub Pages for free.
- **Korean / English toggle in the same page.** A segmented control swaps every static string via `data-i18n` attributes and dynamic strings branch at render time. A `window.__i18nMissing` list caught any missing key during tests. The title, meta description and `lang` attribute change too; inputs and results stay the same. One bug this caught: an HTML entity (`&amp;`) in the English dictionary rendered literally on the page — fixed to `&`.
- **Numbers that add up.** Displayed integers use a rounding chain so that principal + after-tax interest = after-tax balance, and pre-tax interest − tax = after-tax interest, exactly as shown. Small differences on the screen make people distrust the whole calculator.
- **Chart and table together.** The yearly bar chart plots after-tax balance (principal + after-tax interest) against the goal line, capped at 30 years so a 775-month scenario does not render hundreds of bars; the table below lists every year with principal, after-tax interest and balance.
- **Testing against an independent reference.** A Playwright script drives the page and compares every output against a separate Python implementation: 4,636 checks, 0 failures, 0 JS errors — 32 goal scenarios (simple interest, 0% rate, 0% tax, ISA 9.9%, 4% inflation, no monthly saving, goal already reached, 100-year cap, high growth), 16 emergency-fund cases, chips, selects, chart bars, the yearly table, mobile 390 px overflow, and the English mode.
- **Edge handling.** Negative or blank inputs clamp to 0; rate and tax clamps keep values sane; "already reached", "100+ years", "Enough" states are explicit instead of blank output.

## The free calculator vs the tracker

The calculator is free forever and MIT-licensed — open it, change numbers, close the tab. If you want to **keep** the numbers across months (monthly savings log, 12 goals, emergency fund tracker, net worth with 20 assets and 10 debts, investment drift and rebalancing, deposits & maturity, fixed-cost cut simulator and a 40-point checklist), the same math is automated in the **2027 Savings, Emergency Fund & Net Worth Tracker** — a 9-sheet Excel workbook plus a 10-page guide, **$1.99**:

- Gumroad: https://pixelnotestudio.gumroad.com/l/2027wealth
- Payhip: https://payhip.com/b/F8pGP
- Ko-fi: https://ko-fi.com/s/9aee947701

And the free calculator lives at https://pixelnotestudio.github.io/seller-delivery-calculators/savings-calculator/ — with nine other free calculators (seller margin, delivery-app fees, VAT & freelancer tax, creator fees, freelance rate, Korean salary take-home, year-end tax refund, break-even, housing costs) at https://pixelnotestudio.github.io/seller-delivery-calculators/.

*Reference estimates only — not financial, tax or legal advice. Rates, taxes and inflation are simple assumptions as of December 2026; actual products differ by preferential rates, tax treatment and fees.*
