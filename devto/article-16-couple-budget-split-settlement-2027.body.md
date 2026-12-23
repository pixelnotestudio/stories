"I paid the rent, you paid the groceries, and someone paid the subscriptions… so who sends whom how much this month?"

If you share a household with a partner, that question shows up every month. Split everything 50:50 and the partner earning less feels it; split by income and the math gets murky the moment you have more than a handful of shared bills. A workbook that turns the whole thing into one number — who sends whom, and how much — is the point of the 2027 Couple & Household Budget Tracker: 8 sheets in Excel plus a 10-page guide.

This post walks through the sample data that ships in the workbook, number by number: split settlement, the 12-month joint budget, date nights, travel & anniversary funds, joint savings and the annual summary. Every amount is an example to show how the formulas work.

## What is inside the 8 sheets

| Sheet | What you type | What it gives back |
| --- | --- | --- |
| Dashboard | reads the other sheets | combined monthly income, split shares, shared bills, monthly settlement amount and direction, date-night spend this month / this year, joint savings and travel fund progress, 12-month table and chart, next important dates |
| Monthly_Budget | both incomes, 8 shared categories (Housing & rent, Utilities & bills, Groceries, Dining & dates, Everyday & fun, Travel & anniversary, Joint savings, Other), monthly budget | total expenses, left over, savings rate, On budget / Over + totals and 12 KPI cells. Type the first month and the next 11 fill in |
| Split_Settlement | names, monthly incomes, split method (50:50 / Income ratio / Custom %), 15 shared bills (amount, who paid) | fair share, paid, balance, settlement amount and direction (who sends whom), annual settlement, bills by category |
| Date_Night | monthly budget, up to 30 outings (date, place, category, paid by, amount, rating, notes) | spent this month, remaining, budget used, spent this year, outings, average, by category, 12-month trend vs budget |
| Travel_Anniversary | 5 important dates, 10 funds (target, date, saved, monthly deposit) | next occurrence, days left, years; progress, remaining, months left, required per month, status; 12-month deposit plan |
| Joint_Savings | 8 joint accounts, 12 shared goals, 12-month contribution log | account share, goal progress, months left, required per month, status, monthly and cumulative deposits |
| Annual_Summary | reads the other sheets | annual budget vs actual by category (used %, remaining, status), 12-month income / spending / saved table and charts, split settlement recap |
| Guide_Setup | — | 5-minute setup, sheet map, colour rules, formula logic, disclaimer |

## Split settlement — combined income $7,200 → 58.3% / 41.7%

Start with two names and two monthly incomes. The sample has Partner A at $4,200 and Partner B at $3,000, so combined monthly income is $7,200.

There are three split methods in the drop-down:

- 50:50 — 50% each
- Income ratio — Partner A share = A income ÷ combined income
- Custom % — type the share you want

The sample uses income ratio, so Partner A is 58.3% (4,200 ÷ 7,200 = 58.33%) and Partner B is 41.7%.

Then list the shared bills. The sample has 14 rows totalling $3,455 a month.

| Bill | Category | Monthly amount | Paid by |
| --- | --- | ---: | --- |
| Rent | Housing & rent | $1,800 | Partner A |
| Electricity & gas | Utilities & bills | $140 | Joint account |
| Water & internet | Utilities & bills | $80 | Joint account |
| Groceries — monthly shop | Groceries | $520 | Joint account |
| Streaming bundle | Subscriptions & tech | $45 | Partner A |
| Phone plans | Subscriptions & tech | $80 | Partner B |
| Renters insurance | Insurance | $35 | Partner A |
| Car insurance | Insurance | $110 | Partner B |
| Transit & fuel | Transport | $220 | Partner A |
| Date night fund | Date nights & dining | $200 | Joint account |
| Gym memberships | Other | $90 | Partner A |
| Household supplies | Other | $60 | Partner B |
| Pet food & supplies | Groceries | $60 | Partner B |
| Cloud storage | Subscriptions & tech | $15 | Partner A |

The math is three lines:

- Fair share = bill × split share
- Paid = the bill counts for the partner who paid it. When the joint account paid, each partner is credited their share (joint-account bills are already even)
- Balance = paid − fair share. Positive means that partner paid more than their share and should receive the difference

Here is the settlement result for the sample.

| Item | Value |
| --- | ---: |
| Total shared bills (monthly) | $3,455.00 |
| Partner A paid | $2,753.33 |
| Partner B paid | $701.67 |
| Partner A fair share | $2,015.42 |
| Partner B fair share | $1,439.58 |
| Partner A balance | +$737.92 |
| Partner B balance | −$737.92 |
| Settlement amount (monthly) | $737.92 |
| Who sends whom | Partner B → Partner A |
| Settlement over a year (× 12) | $8,855.00 |

Read it like this: the $3,455 in shared bills, split by income, makes A's share $2,015.42, but A actually paid $2,753.33. So Partner B sends Partner A $737.92 this month and both partners end up paying exactly their share. Over a year that is $8,855.00.

## What if you split 50:50 instead? $1,025.83 a month

Split the same bills 50:50 and each fair share is $1,727.50. A paid $2,753.33, so A's balance is +$1,025.83 and Partner B sends Partner A $1,025.83 a month. That is $287.92 more than the income-ratio number every month, or $3,455.00 over a year.

Neither number is "right". Put both side by side and the conversation about which split you want becomes a number, not a feeling. Change the split method cell from 50:50 to Income ratio to Custom % and the settlement amount and direction recalculate immediately.

## Monthly joint budget — $58,000 in, $39,390 out, $18,610 left over

Monthly_Budget is one row per month. Type the first month's date and the next 11 dates fill in; enter both incomes and the 8 shared categories and the sheet calculates total expenses, left over, savings rate and On budget / Over.

The 8-month sample looks like this.

| Month | Total income | Total expenses | Left over | Savings rate | Status |
| --- | ---: | ---: | ---: | ---: | --- |
| Jan | $7,200 | $4,880 | $2,320 | 48.9% | On budget |
| Feb | $7,200 | $4,760 | $2,440 | 50.6% | On budget |
| Mar | $7,300 | $4,935 | $2,365 | 48.8% | On budget |
| Apr | $7,300 | $4,815 | $2,485 | 51.2% | On budget |
| May | $7,200 | $4,895 | $2,305 | 48.7% | On budget |
| Jun | $7,200 | $5,260 | $1,940 | 43.6% | Over |
| Jul | $7,400 | $5,105 | $2,295 | 49.3% | On budget |
| Aug | $7,200 | $4,740 | $2,460 | 50.8% | On budget |
| Total | $58,000 | $39,390 | $18,610 | 49.0% | 7/8 months |

- Savings rate = (Travel & anniversary + Joint savings + Left over) ÷ income — the share of income you kept
- June spent $5,260 against a $5,000 monthly budget, so it shows "Over" — the highest-spending month and the lowest savings rate
- Average monthly outflow is $4,923.75
- Below the total row, 12 KPI cells: total income, total expenses, left over, savings rate, avg monthly outflow, months on budget, travel & anniversary, joint savings, avg dining & dates per month, biggest category, best saving month, highest spending month

## Date nights — $400 budget, $230 this month, $508 this year

Date_Night sets a monthly date & dining budget and logs each outing. The sample has a $400 budget and 10 entries.

- Spent this month: $230.00
- Remaining this month: $170.00 · budget used 57.5%
- Spent this year: $508.00 · 10 outings · average $50.80 per outing
- Top category by spend: Dining out $300.00 (4 outings)

| Category | Spent | Outings |
| --- | ---: | ---: |
| Dining out | $300.00 | 4 |
| Activity | $85.00 | 2 |
| Movie & show | $60.00 | 2 |
| Weekend trip | $45.00 | 1 |
| Coffee & dessert | $18.00 | 1 |

The sample entries: Sushi night $86 (rating 5), Sunday brunch $54 (4), Coffee & cake $18 (4), Movie night $32 (4), Ramen date $40 (5), Hiking day $25 (5), Anniversary dinner $120 (5), Escape room $60 (4), Beach weekend snacks $45 (4), Cinema + popcorn $28 (4). The biggest single outing is the anniversary dinner at $120. The 12-month trend table underneath compares each month's spend with the same budget.

## Travel & anniversary funds — $2,200 saved of $7,900 (27.8%)

First, 5 important dates: Started dating (05-15), Wedding anniversary (10-10), Partner A birthday (03-14), Partner B birthday (07-22), First trip together (08-05). Each date rolls over to next year once it has passed, and the next occurrence, days left and years calculate themselves.

Then the travel & anniversary funds — 7 in the sample.

| Fund | Target | Target date | Saved | Monthly deposit |
| --- | ---: | --- | ---: | ---: |
| Anniversary trip | $3,000 | 2027-06-30 | $900 | $400 |
| Weekend getaway | $800 | 2027-03-31 | $300 | $200 |
| Anniversary dinner | $300 | 2027-10-10 | $100 | $30 |
| Birthday gifts | $600 | 2027-12-31 | $200 | $50 |
| Holiday family visit | $1,500 | 2027-12-31 | $400 | $60 |
| Summer road trip | $1,200 | 2027-08-31 | $200 | $150 |
| Parents' anniversary | $500 | 2027-05-20 | $100 | $80 |

Total target $7,900, saved so far $2,200 — progress 27.8%. Six funds are On track and one is Behind. Total monthly deposits are $970; the required per month to hit all targets is $866.67. The rules: progress = saved ÷ target; months left = full months from today to the target date; required per month = remaining ÷ MAX(months left, 1). If your monthly deposit is below the required amount the status shows "Behind", and a passed date shows "Past due".

## Joint savings — $26,400 of $112,500 (23.5%), $45,700 in joint accounts

The 6 joint accounts in the sample add up to $45,700.

| Account | Type | Balance |
| --- | --- | ---: |
| Joint checking | Joint checking | $3,200 |
| Joint savings | Joint savings | $14,500 |
| Emergency fund | Emergency fund | $6,000 |
| House fund | House fund | $12,000 |
| Joint brokerage | Investment | $8,500 |
| Rainy-day cash | Cash | $1,500 |

The 7 shared goals total $112,500, with $26,400 saved — progress 23.5%. Five goals are On track, two are Behind. Monthly contributions total $4,900 and the required per month is $5,010.35.

- Emergency fund $15,000 (2027-06-30, saved $6,000, monthly $1,500)
- House down payment $60,000 (2029-12-31, saved $12,000, monthly $1,500)
- Wedding — extra $8,000 (2027-09-30, saved $2,500, monthly $400)
- Car replacement $15,000 (2028-06-30, saved $3,000, monthly $700)
- Baby fund $10,000 (2028-12-31, saved $2,000, monthly $400)
- New sofa $2,500 (2027-11-30, saved $400, monthly $250)
- Wedding rings $2,000 (2027-04-30, saved $500, monthly $150)

The 12-month contribution log shows Partner A $800 + Partner B $600 = $1,400 a month for six months in the sample, with a running cumulative column.

## Annual summary — $39,390 spent against a $67,200 budget (58.6%)

Annual_Summary reads the other sheets and lines up annual budget vs actual by category.

| Category | Annual budget | Actual | Used |
| --- | ---: | ---: | ---: |
| Housing & rent | $24,000 | $14,400 | 60.0% |
| Utilities & bills | $3,600 | $2,060 | 57.2% |
| Groceries | $9,600 | $4,170 | 43.4% |
| Dining & dates | $4,800 | $2,840 | 59.2% |
| Everyday & fun | $7,200 | $4,440 | 61.7% |
| Travel & anniversary | $3,600 | $2,450 | 68.1% |
| Joint savings | $12,000 | $7,350 | 61.3% |
| Other | $2,400 | $1,680 | 70.0% |

Housing & rent is the biggest category at 36.6% of total spending. Groceries have the lowest budget used (43.4%) and Other the highest (70.0%). Below that sit the 12-month income / spending / saved table with charts and the split-settlement recap (income, shares, bills, paid, fair share, monthly and annual settlement).

## The 5-minute setup

1. Split_Settlement — names, incomes, split method, then the shared bills and who paid
2. Monthly_Budget — first month's date, both incomes, the 8 categories
3. Date_Night — monthly budget and each outing
4. Travel_Anniversary — important dates and funds
5. Joint_Savings — accounts, goals and the monthly contribution log
6. Annual_Summary and Dashboard for the whole year at a glance

- Type only in the white cells with the dark green border; pale green cells are formulas — don't overwrite them
- No macros, standard functions only: Excel 2016+, Google Sheets and LibreOffice Calc all work
- If amounts show 0 when the file opens, press F9 (Excel: Ctrl+Alt+F9) or click a cell and press Enter
- The workbook has 1,029 formulas and 12 data validations, checked with a Python `formulas` engine across four scenarios (defaults, sample, and two edge cases) with zero formula errors

## Where to get it

- Gumroad — $1.99: https://pixelnotestudio.gumroad.com/l/2027couple
- Payhip — $1.99: https://payhip.com/b/G8kN5
- Ko-fi — $1.99: https://ko-fi.com/s/74dbe1ba3b
- Korean edition (in review, ₩12,000): https://kmong.com/gig/971898
- Custom Excel / Notion build (Korean): https://kmong.com/gig/943437
- All 10 free calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/
- Free calculators that pair with this: savings & emergency fund https://pixelnotestudio.github.io/seller-delivery-calculators/savings-calculator/ · housing (jeonse vs rent vs buy) https://pixelnotestudio.github.io/seller-delivery-calculators/housing-calculator/ · salary take-home https://pixelnotestudio.github.io/seller-delivery-calculators/salary-calculator/ · year-end tax refund https://pixelnotestudio.github.io/seller-delivery-calculators/yearend-tax-calculator/

Ten minutes today is three things: check your split share and this month's settlement amount, look at which category took the biggest slice of last month's shared spending, and write down the required monthly deposit for any goal marked "Behind". All three are on one sheet.

*Planning and calculation template only — not financial, tax, legal or relationship advice. Projections are estimates at the inputs you type and are not a guarantee. Use it for your own household; do not resell, redistribute or share the file itself.*
