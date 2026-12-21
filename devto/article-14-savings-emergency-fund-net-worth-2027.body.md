Year-end bonuses land in December, and the first thing most of us do is look at the balance. The number worth checking first is not the balance — it is how many months that balance covers. A sample household with a $5,000 monthly income, $3,230 in monthly essentials and $4,500 in an emergency fund is covered for **1.4 months**. Six months of essentials is $19,380. The shortfall is $14,880, and at $600 a month it takes 25 months to close.

This post walks through a 9-sheet Excel workbook — **2027 Savings, Emergency Fund & Net Worth Tracker** — using its default sample. Every number below comes from the same formulas you can open in the workbook: emergency fund coverage, savings goals, a 6-month savings log, net worth, portfolio drift, deposit maturities, and a fixed-cost cut simulator. Figures are illustrative examples, not advice.

- The workbook ($1.99): https://pixelnotestudio.gumroad.com/l/2027wealth
- Free browser calculators (9, no sign-up): https://pixelnotestudio.github.io/seller-delivery-calculators/

## The 30-second summary — six numbers from the sample

| Item | Value | How it is calculated |
|---|---:|---|
| Monthly essentials | $3,230 | Sum of 10 essential-expense rows |
| Emergency fund balance | $4,500 | 1.4 months of coverage |
| 6-month target | $19,380 | $3,230 × 6 |
| Shortfall | $14,880 | $19,380 − $4,500 |
| At $600 saved per month | 25 months | $14,880 ÷ $600 |
| Net worth | $27,800 | Assets $37,000 − debt $9,200 (debt ratio 24.9%) |

## 1. Count the emergency fund in months, not dollars

Two formulas do the work:

- Emergency fund months = emergency fund balance ÷ monthly essential expenses
- Target fund = monthly essential expenses × target months

The sample's essentials are ten rows.

| Essential expense | Monthly amount |
|---|---:|
| Housing (rent + maintenance) | $1,400 |
| Utilities (electric, gas, water) | $220 |
| Groceries | $600 |
| Transport | $250 |
| Insurance | $320 |
| Phone + internet | $150 |
| Childcare / education | $0 |
| Medical | $80 |
| Minimum debt payments | $90 |
| Other essentials | $120 |
| **Total** | **$3,230** |

Restaurants, travel, gifts and hobbies are not essentials. Only the money that has to leave the account to keep the household running belongs here.

On the same $3,230 base, the tiers look like this.

| Tier | Target | Shortfall from $4,500 today |
|---|---:|---:|
| Starter — 3 months | $9,690 | $5,190 |
| Standard — 6 months | $19,380 | $14,880 |
| Comfortable — 9 months | $29,070 | $24,570 |
| Full year — 12 months | $38,760 | $34,260 |

At 1.4 months the verdict reads "under 3 months — fill this first." The usual default is 6 months: 3 months if income is stable and there are no dependants, 9–12 months for variable income, a single earner, or health costs.

Where to keep the emergency fund — five rules:

1. **A separate account** — a high-yield savings or parking account you can withdraw from within a day. Not the checking account, not investment money.
2. **Before investing** — minimum debt payments → one month of essentials → then investing. The fund is what stops a hard month from becoming new debt.
3. **Six months as the default** — 3 months if income is stable and no dependants; 9–12 months for variable income, one income, or health costs.
4. **Refill after you use it** — spending the fund is not failure; it worked as planned. Put the refill amount back into the monthly plan.
5. **Review once a month** — update the balance in the monthly savings sheet. When essentials rise, the target rises with them.

## 2. Turn goals into amount + date + monthly contribution

An emergency fund is measured in months; other goals are measured in "how much by when." The sample has five goals.

| Goal | Target | Target date | Saved | Monthly | Remaining | Months left | Needed per month | Status |
|---|---:|---|---:|---:|---:|---:|---:|---|
| Emergency fund | $12,000 | 2027-06-30 | $6,500 | $950 | $5,500 | 6 | $916.67 | On track |
| Japan trip | $4,000 | 2027-04-30 | $1,500 | $650 | $2,500 | 4 | $625.00 | On track |
| Home down payment | $60,000 | 2029-12-31 | $12,000 | $1,400 | $48,000 | 36 | $1,333.33 | On track |
| Car replacement | $15,000 | 2028-06-30 | $2,500 | $300 | $12,500 | 18 | $694.44 | Behind |
| Retirement booster | $50,000 | 2030-12-31 | $8,000 | $900 | $42,000 | 48 | $875.00 | On track |
| **Total** | **$141,000** | — | **$30,500** | **$4,200** | — | — | — | — |

The math: progress = saved ÷ target. Remaining = target − saved. Needed per month = remaining ÷ months left. Monthly contribution at or above that number is "On track"; below it is "Behind." A past date reads "Past due" and a fully saved goal reads "Done."

In the sample only the car replacement is behind. To save $12,500 in 18 months you need $694.44 a month; the plan puts in $300. There are three ways out: push the date later, raise the monthly amount to $694.44, or lower the target to about $7,900 ($300 × 18 months + $2,500 already saved). The tracker recalculates the status as soon as you change a number.

## 3. The monthly savings log — a 26.0% savings rate, $1,325 average

Six months entered in the Monthly_Savings sheet:

| Month | Income | Essentials | Discretionary | Saved | Savings rate | Monthly goal | Met? |
|---|---:|---:|---:|---:|---:|---:|---|
| 2026-01 | $5,000 | $2,800 | $900 | $1,300 | 26.0% | $1,000 | Met |
| 2026-02 | $5,000 | $2,750 | $1,050 | $1,200 | 24.0% | $1,000 | Met |
| 2026-03 | $5,200 | $2,900 | $800 | $1,500 | 28.8% | $1,200 | Met |
| 2026-04 | $5,000 | $3,000 | $1,100 | $900 | 18.0% | $1,000 | $100 short |
| 2026-05 | $5,000 | $2,800 | $700 | $1,500 | 30.0% | $1,000 | Met |
| 2026-06 | $5,400 | $2,900 | $950 | $1,550 | 28.7% | $1,100 | Met |
| **Total** | **$30,600** | — | — | **$7,950** | **26.0%** | — | 5 of 6 met |

- Savings rate = saved ÷ income. Six-month total: $7,950 ÷ $30,600 = 25.98% → 26.0%.
- Average monthly saved = $7,950 ÷ 6 = $1,325.
- 2026-04 saved $900 (18.0%), $100 short of the $1,000 goal.

Emergency-fund deposits were $200–$300 a month:

| Month | EF deposit | EF balance | Coverage (vs that month's essentials) |
|---|---:|---:|---:|
| 2026-01 | $300 | $4,800 | 1.71 months |
| 2026-02 | $300 | $5,100 | 1.85 months |
| 2026-03 | $300 | $5,400 | 1.86 months |
| 2026-04 | $200 | $5,600 | 1.87 months |
| 2026-05 | $300 | $5,900 | 2.11 months |
| 2026-06 | $300 | $6,200 | 2.14 months |

The fund started at $4,500 (1.4 months) and ended at $6,200 (2.1 months). The Emergency_Fund calculator's 25-month path assumed the starting $4,500 against the $3,230 essentials target; as the log accumulates, the remaining time shrinks on its own.

## 4. Net worth — $37,000 in assets minus $9,200 in debt = $27,800

| Type | Account / item | Balance | Share / rate |
|---|---|---:|---|
| Asset | Everyday checking | $2,500 | 6.8% |
| Asset | Emergency fund savings | $4,500 | 12.2% |
| Asset | Brokerage account | $12,000 | 32.4% |
| Asset | Retirement account | $18,000 | 48.6% |
| **Total assets** | | **$37,000** | 100% |
| Debt | Credit card | $1,200 | 19.9% · $100/mo |
| Debt | Auto loan | $8,000 | 5.9% · $320/mo |
| **Total debt** | | **$9,200** | |

- Net worth = assets − debt = $37,000 − $9,200 = **$27,800**.
- Debt-to-asset ratio = total debt ÷ total assets = $9,200 ÷ $37,000 = **24.9%**. Under 30% is comfortable for most households.

Six months of the 12-month history:

| Month | Total assets | Total debt | Net worth | Month-over-month |
|---|---:|---:|---:|---:|
| 2026-01 | $32,000 | $12,000 | $20,000 | — |
| 2026-02 | $33,000 | $11,500 | $21,500 | +$1,500 |
| 2026-03 | $33,500 | $11,000 | $22,500 | +$1,000 |
| 2026-04 | $34,500 | $10,500 | $24,000 | +$1,500 |
| 2026-05 | $35,500 | $10,000 | $25,500 | +$1,500 |
| 2026-06 | $36,000 | $9,600 | $26,400 | +$900 |
| Current (auto) | $37,000 | $9,200 | $27,800 | +$1,400 |

You only type total assets and total debt once a month; net worth, month-over-month change and debt-to-asset are calculated. The bottom "Current (auto)" row always shows today's date with the account totals. With the credit card at 19.9%, the order is: fill three months of emergency fund, then clear the card.

## 5. Portfolio — a $1,600 gain (10.7%), and drift as a number

| Holding | Value | Cost basis | Gain / loss | Return | Actual weight |
|---|---:|---:|---:|---:|---:|
| US index fund | $6,500 | $5,000 | +$1,500 | +30.0% | 39.2% |
| International ETF | $3,200 | $3,000 | +$200 | +6.7% | 19.3% |
| Bond fund | $2,400 | $2,500 | −$100 | −4.0% | 14.5% |
| High-yield savings | $4,500 | $4,500 | $0 | 0.0% | 27.1% |
| **Total** | **$16,600** | **$15,000** | **+$1,600** | **+10.7%** | 100% |

Drift = actual weight − target weight. Rebalance amount = (target − actual) × total value.

- US index fund: target 35% → actual 39.2% → drift **+4.2pp** → rebalance **−$690.00** (trim)
- The sheet also keeps eight asset-class target weights to compare against actual class weights.

Deposits calculate maturity date and maturity value from rate, start date and term.

| Deposit | Principal | Rate | Start | Term | Maturity value (interest) |
|---|---:|---:|---|---:|---:|
| Emergency savings | $4,500 | 4.2% | 2026-09-01 | 12 mo | $4,689.00 (+$189.00) |
| 12-month CD | $5,000 | 4.5% | 2026-06-01 | 12 mo | $5,225.00 (+$225.00) |
| Recurring savings | $1,200 | 3.8% | 2026-01-01 | 12 mo | $1,245.60 (+$45.60) |
| **Total** | **$10,700** | weighted 4.3% | — | — | **$11,159.60 (+$459.60)** |

The formula is principal × (1 + rate × term ÷ 12) — simple interest paid at maturity. Check your bank's compounding and tax treatment.

## 6. The fixed-cost cut simulator — $1,014 a month, $465.50 cut (45.9%)

The Fixed_Cost_Sim sheet comes with 20 example rows. Add usage (1–10), an action (Keep / Reduce / Cancel) and a cut %, and it returns monthly and annual savings. The main cuts in the sample:

| Fixed cost | Monthly | Usage | Action | Cut | Monthly saving |
|---|---:|---:|---|---:|---:|
| Meal kit delivery | $120 | 3 | Cancel | 100% | $120.00 |
| Storage unit | $80 | 1 | Cancel | 100% | $80.00 |
| Gym membership | $50 | 2 | Cancel | 100% | $50.00 |
| Cable / TV package | $45 | 3 | Cancel | 100% | $45.00 |
| Alcohol & snacks | $70 | 3 | Reduce | 50% | $35.00 |
| Coffee shop habit | $60 | 5 | Reduce | 50% | $30.00 |
| Online courses | $25 | 2 | Cancel | 100% | $25.00 |
| Food delivery fees | $40 | 4 | Reduce | 50% | $20.00 |
| Streaming services | $35 | 6 | Reduce | 50% | $17.50 |
| Magazine / news | $15 | 1 | Cancel | 100% | $15.00 |
| Game pass | $15 | 4 | Cancel | 100% | $15.00 |
| Software subscriptions | $30 | 7 | Reduce | 30% | $9.00 |
| Bank fees | $8 | 10 | Reduce | 50% | $4.00 |

- Monthly fixed costs $1,014 → $548.50 after the cuts
- Monthly saving $465.50 (45.9%) · annual $5,586
- Invested at 5% for 10 years: about $72,283.90
- Annual savings converted to emergency-fund months: $5,586 ÷ $3,230 = 1.73 months

The priority score is monthly cost × (11 − usage) ÷ 10. The storage unit (80 × 1.0 = 80) and the meal kit (120 × 0.8 = 96) rise to the top, along with alcohol & snacks (70 × 0.8 = 56). It ranks "expensive and barely used" ahead of "expensive."

## 7. Eight steps to set up, and a 40-point money checklist

The workbook is filled in this order:

1. Emergency_Fund — 10 essential rows, target months, current balance, monthly amount
2. Net_Worth — up to 20 assets, 10 liabilities, 12-month history
3. Portfolio — up to 12 holdings, target weights, 10 deposits
4. Savings_Goals — 3–5 goals with amount, date and monthly contribution
5. Monthly_Savings — one row a month: income, essential and discretionary spending, deposit
6. Fixed_Cost_Sim — 20 fixed costs with usage, action and cut %
7. Money_Checklist — 40 checks across six areas
8. Dashboard — net worth, EF months, savings rate, goals on track, projected net worth in 12 months, annual fixed-cost savings, checklist %

The checklist has six areas and 40 items: monthly routine, emergency fund, debt, savings & goals, investing, and annual review. Examples: "set the automatic transfer the day after payday," "rebalance when an asset class is more than 5pp off target," "keep money for goals under three years in cash or deposits," "raise contributions whenever income rises."

Projected net worth in 12 months = current net worth $27,800 + average monthly savings $1,325 × 12 = **$43,700**. It is a projection at today's pace, not a target. If the number looks low, change the savings amount or the fixed-cost cuts and watch it move.

## 8. Check the numbers with the free browser calculators first

All nine calculators are free, need no sign-up, email or install, run entirely in the browser, and their source is MIT-licensed on GitHub. Five of them are Korean-language; four are English.

- All 9 calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/
- Creator Fee & Profit: https://pixelnotestudio.github.io/seller-delivery-calculators/creator-fee-calculator/
- Freelance Rate & Quote: https://pixelnotestudio.github.io/seller-delivery-calculators/freelance-rate-calculator/
- Seller Margin & Freelancer Take-Home: https://pixelnotestudio.github.io/seller-delivery-calculators/seller-margin-calculator/
- Delivery App Fee & Owner Take-Home: https://pixelnotestudio.github.io/seller-delivery-calculators/delivery-fee-calculator/
- VAT & Freelancer Income Tax: https://pixelnotestudio.github.io/seller-delivery-calculators/tax-calculator/
- 2027 Salary Take-Home: https://pixelnotestudio.github.io/seller-delivery-calculators/salary-calculator/
- 2026 Year-End Tax Refund: https://pixelnotestudio.github.io/seller-delivery-calculators/yearend-tax-calculator/
- Fixed-Cost & Break-Even (BEP): https://pixelnotestudio.github.io/seller-delivery-calculators/bep-calculator/
- Jeonse vs Rent vs Buy & Rent Tax Credit: https://pixelnotestudio.github.io/seller-delivery-calculators/housing-calculator/
- itch.io mirror: https://pixelnotestudio.itch.io

Default runs: creator fee $19 → Gumroad $15.75 · Etsy $16.74 · Payhip $17.20 · Ko-fi $18.15; freelance rate minimum $74.17/h · recommended $85.29/h; seller margin ₩30,000 → ₩8,173; delivery ₩25,000 → ₩18,290 payout; VAT ₩50M sales → ₩3,000,000; salary ₩50M → ₩3,519,810/month; year-end refund ₩974,325; BEP ₩6,923,077/month · 34 customers/day; housing jeonse ₩879,166 · rent ₩1,140,000 · buy ₩1,646,667.

## 9. Get the tracker — 2027 Savings, Emergency Fund & Net Worth Tracker

The same math, with sample data and a 10-page guide, lives in a 9-sheet Excel workbook.

- **English edition — $1.99 (instant download)**
  - Gumroad: https://pixelnotestudio.gumroad.com/l/2027wealth
  - Payhip: https://payhip.com/b/F8pGP
  - Ko-fi: https://ko-fi.com/s/9aee947701
- **Korean edition — Kmong #967769, ₩12,000 (in approval review)**: https://kmong.com/gig/967769
- Korean templates on Naver Smart Store: https://smartstore.naver.com/pixelnotestudio

The nine sheets: Dashboard · Monthly_Savings · Savings_Goals · Emergency_Fund · Net_Worth · Portfolio · Fixed_Cost_Sim · Money_Checklist · Guide_Setup. 952 formulas, 14 data validations, no macros — works in Excel 2016+, Google Sheets and LibreOffice Calc.

Also live on Kmong: a 1:1 custom Excel / Notion build service (#943437) — https://kmong.com/gig/943437

## 10. Five things to do in January 2027

1. Write down 10 essentials and calculate the emergency-fund months. If it is under 3, fill 3 first.
2. List assets and debt, check net worth and debt-to-asset ratio. If it is above 30%, look at the highest-rate debt first.
3. Assign amount, date and monthly contribution to 3–5 goals, then adjust the numbers on any goal marked "Behind."
4. Scan 20 fixed costs and cancel the usage 1–3 items. The sample result: $465.50 a month, $5,586 a year.
5. Set the automatic transfer for the day after payday and put a 30-minute money check on the calendar once a month.

This is a working reference from PixelNoteStudio. All figures are illustrative examples; returns, taxes and fees depend on the actual product and contract. Not investment, tax or legal advice.
