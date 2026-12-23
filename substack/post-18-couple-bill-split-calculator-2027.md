# Who pays whom: a free couple & household bill split calculator (50:50 vs income ratio)

*The 11th free browser calculator: ₩2,730,000 in shared costs, ₩195,000 a month apart between two rules — plus a date-night budget, a joint savings goal, and the $1.99 workbook that keeps the year.*

"We spent ₩2,730,000 together this month. Partner A paid ₩1,680,000 and partner B paid ₩1,050,000. Incomes are ₩4,000,000 and ₩3,000,000. Who pays whom, and how much?"

That is the question I tried to answer with a spreadsheet, then with a quick script, and finally with a proper calculator. Today I'm publishing it as the **11th free browser calculator**: the **2027 Couple & Household Bill Split & Settlement Calculator** (Korean / English).

- Open it: https://pixelnotestudio.github.io/seller-delivery-calculators/couple-calculator/
- itch.io mirror: https://pixelnotestudio.itch.io/couple-budget-split-calculator
- All 11 free calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/
- Source (MIT, single HTML file): https://github.com/pixelnotestudio/seller-delivery-calculators

No sign-up, no email, no tracking. Everything runs in your browser; nothing you type leaves the page.

## The core question: 50:50 vs income ratio

With the default numbers — shared expenses of ₩2,730,000, A paid ₩1,680,000, B paid ₩1,050,000, incomes ₩4,000,000 and ₩3,000,000 — the answer depends on one switch:

- **50:50:** B pays A **₩315,000** this month.
- **Income ratio (57.1% : 42.9%):** B pays A **₩120,000** this month.

Same expenses, same incomes, **₩195,000 a month apart** — ₩2.34 million a year. Neither rule is "wrong". The argument usually happens because two people are quietly using different rules. Putting both side by side with your own numbers ends that faster than any discussion.

## What the calculator takes in

**Step 0 — income and split rule**

| Input | Default |
|---|---:|
| Partner A monthly income | ₩4,000,000 |
| Partner B monthly income | ₩3,000,000 |
| Split mode | Income ratio (or 50:50, or custom %) |
| Custom share for A | 60% (only when custom is selected; B is 100 − A) |

**Step 1 — eight monthly shared expense categories, each with a payer toggle (A or B)**

| Type | Category | Default | Default payer |
|---|---|---:|---|
| Fixed | Housing (rent, loan, maintenance) | ₩1,200,000 | A |
| Fixed | Utilities & phone | ₩250,000 | B |
| Fixed | Insurance & subscriptions | ₩180,000 | A |
| Fixed | Other fixed | ₩0 | A |
| Variable | Groceries | ₩600,000 | B |
| Variable | Dining & dates | ₩300,000 | A |
| Variable | Transport & household goods | ₩200,000 | B |
| Variable | Other variable | ₩0 | A |

Fixed total ₩1,630,000 + variable total ₩1,100,000 = **₩2,730,000 shared**. Payments from a joint account or cash are left out — you enter only what each person actually paid.

**Step 2 — date-night budget and joint savings goal**

| Input | Default |
|---|---:|
| Monthly date budget / spent | ₩400,000 / ₩230,000 |
| Joint savings goal / current / monthly | ₩10,000,000 / ₩2,000,000 / ₩500,000 |
| Goal deadline (months) | 12 |

## What the default run returns

| Line | Partner A | Partner B |
|---|---:|---:|
| Monthly income | ₩4,000,000 | ₩3,000,000 |
| Split share | 57.1% | 42.9% |
| Fair share | ₩1,560,000 | ₩1,170,000 |
| Actually paid | ₩1,680,000 | ₩1,050,000 |
| Balance | +₩120,000 | −₩120,000 |

- **This month: B → A ₩120,000**
- **Per year: ₩1,440,000 (B → A)**
- Share of income: A 39% · B 39%

The math is one line: `fair share = shared total × share`, `balance = paid − fair share`. A positive balance means the other person sends you money; a negative balance means you send it. Amounts are rounded to the won (`floor(x + 0.5)`), and B's fair share is `total − A's fair share` so the two always add up exactly. If both incomes are 0, the calculator falls back to 50:50 with a warning.

## 50:50 vs income ratio vs custom

| Split | A fair share | B fair share | A burden | B burden | Settlement |
|---|---:|---:|---:|---:|---|
| 50:50 | ₩1,365,000 | ₩1,365,000 | 34.1% | 45.5% | B → A ₩315,000 |
| Income ratio (57.1 : 42.9) | ₩1,560,000 | ₩1,170,000 | 39.0% | 39.0% | B → A ₩120,000 |
| Custom 60% | ₩1,638,000 | ₩1,092,000 | 41.0% | 36.4% | B → A ₩42,000 |

Under 50:50, A spends 34.1% of their income on shared costs and B spends 45.5%. Under income ratio, both land at 39.0%. The smaller the income gap, the smaller the difference between the two rules — and with equal incomes it becomes ₩0.

## Date-night budget: 57.5% used, ₩170,000 left

| Line | Value |
|---|---:|
| Monthly budget | ₩400,000 |
| Spent this month | ₩230,000 |
| Left | ₩170,000 |
| Used | 57.5% |
| Annual budget | ₩4,800,000 |
| Annual pace at this rate | ₩2,760,000 |
| Projected annual surplus | +₩2,040,000 |

Overspend states are handled too: ₩450,000 spent of ₩300,000 shows **₩150,000 over · 150% · over budget**; exactly ₩400,000 of ₩400,000 shows **₩0 left · budget used up (100%)**; a ₩0 budget with ₩230,000 spent says "the budget is ₩0 but ₩230,000 was spent".

## Joint savings: 16 months to ₩10,000,000

| Line | Value |
|---|---:|
| Goal | ₩10,000,000 |
| Current | ₩2,000,000 (20%) |
| Monthly joint saving | ₩500,000 |
| Time to goal | 16 months (1 yr 4 mo) |
| Deadline | 12 months |
| Required monthly saving for the deadline | ₩666,667 |
| Gap vs current monthly saving | ₩166,667 short |
| Projected balance at 12 months | ₩8,000,000 (80%, ₩2,000,000 short) |

- Split by income ratio, the monthly saving is A ₩285,714 · B ₩214,286; on the 12-month deadline it becomes A ₩380,953 · B ₩285,714.
- ₩700,000/month → **12 months · on track · ₩33,333 spare**, ₩10,400,000 at the deadline (104%).
- ₩400,000/month → **20 months · 8 months late**.
- Already at ₩12,000,000 → **goal reached · 120%**.

## Edge cases the calculator handles

| Case | Result |
|---|---|
| Custom 60% | B → A ₩42,000 (A ₩1,638,000 · B ₩1,092,000) |
| Custom 0% | B → A ₩1,680,000 |
| Custom 100% | A → B ₩1,050,000 |
| A paid less (A ₩1,100,000 · B ₩1,630,000) | A → B ₩460,000 |
| Exactly even (A ₩1,000,000 · B ₩1,000,000) | Nothing to settle · ₩0 a year |
| Both incomes 0 | 50:50 fallback + warning · B → A ₩315,000 |
| Zero expenses | dashboard shows "—" and "enter expenses" |
| Date budget over (₩450,000 of ₩300,000) | ₩150,000 over · 150% |
| Joint savings already reached (₩12,000,000 ≥ ₩10,000,000) | reached · 120% |
| Income ₩3.5M / ₩2.5M | A 58.3% : B 41.7% · B → A ₩87,500 |

Negative amounts are clamped to 0, custom percentages to 0–100%, and the deadline to 1–120 months, each with a warning. Blank fields are treated as 0 with an "enter a value" note where the result depends on them.

## When you want a record: the 18th tracker

A calculator settles this month. A workbook keeps the year. The calculator's footer links to the **2027 Couple & Household Budget Tracker** (8-sheet Excel + 10-page guide, 1,029 formulas, 12 data validations, 0 formula errors across 4 scenarios):

- Dashboard · Monthly Budget · Split Settlement (15 fixed-cost lines) · Date Night (30 entries) · Travel & Anniversary · Joint Savings · Annual Summary · Setup Guide
- Sample run: combined income ₩7,200,000 (A 58.3% : B 41.7%), shared fixed costs ₩3,455,000 across 14 lines → **B → A ₩737,917/month · ₩8,855,004/year**

English edition, $1.99: [Gumroad](https://pixelnotestudio.gumroad.com/l/2027couple) · [Payhip](https://payhip.com/b/G8kN5) · [Ko-fi](https://ko-fi.com/s/74dbe1ba3b). A Korean edition is listed on Kmong as #971898 (₩12,000, pending approval as of Dec 23, 2026).

## Korean templates live on Kmong (from ₩5,000)

Six Korean templates are live and payable on Kmong as of Dec 23, 2026 — five starters from ₩5,000 plus 1:1 custom Excel/Notion builds:

| # | Template | From | Link |
|---|---|---:|---|
| 1 | 2027 Minimal Planner Calendar PDF (45 pages) | ₩5,000 | https://kmong.com/gig/924459 |
| 2 | 2027 Household Budget Excel + printable PDF set | ₩5,000 | https://kmong.com/gig/924661 |
| 3 | Quote & transaction statement Excel + printable PDF | ₩5,000 | https://kmong.com/gig/925424 |
| 4 | Smart Store / Coupang seller margin & settlement Excel | ₩5,000 | https://kmong.com/gig/927622 |
| 5 | Payslip, 4 insurances & annual leave Excel + PDF | ₩5,000 | https://kmong.com/gig/928202 |
| 9 | 1:1 custom Excel automation & Notion workspace build | ₩30,000 | https://kmong.com/gig/943437 |

The Korean edition of the couple tracker (#971898) is in review; when it clears, it joins the list.

## All 11 free calculators

1. Seller margin & freelancer take-home
2. Delivery app fee & owner take-home (Baemin, Coupang Eats, Yogiyo)
3. VAT & freelancer income tax
4. Creator fee & profit (Gumroad, Etsy, Payhip, Ko-fi, Stripe, PayPal)
5. Freelance hourly rate & project quote
6. Korean salary take-home, 4 insurances & severance
7. 2026 year-end tax refund & credit card golden ratio
8. Fixed-cost break-even (BEP) & target sales
9. Jeonse vs rent vs buy, mortgage refinance & rent tax credit
10. Savings, compound growth & emergency fund
11. **Couple & household bill split & settlement** ← new

Hub: https://pixelnotestudio.github.io/seller-delivery-calculators/ · itch.io: https://pixelnotestudio.itch.io · GitHub (MIT): https://github.com/pixelnotestudio/seller-delivery-calculators

Household money arguments are usually not about arithmetic being wrong — they are about two people using different arithmetic. One page, both rules, your own numbers: that is the whole tool. If something is missing — a category, a currency, a rule you use at home — tell me in the comments.

*Disclosure: I make the calculators and the templates under the PixelNoteStudio name. The calculators are free and carry no affiliate links. Figures are the calculators' and tracker's illustrative defaults — actual shares, savings and results depend on your agreement and circumstances. This is arithmetic and planning organisation, not financial, legal or tax advice.*
