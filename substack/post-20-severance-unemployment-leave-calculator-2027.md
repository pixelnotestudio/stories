# A Free 2027 Korean Severance, Unemployment Benefit & Unused Leave Pay Calculator — and 12 Free Offline Calculators

*A $0+ Pay What You Want starter bundle of offline calculators, a 50% off code START50, and a ₩5,000 payroll & leave workbook on Kmong.*

If you are leaving a job in Korea — or you are the one running payroll for someone who is — three questions come up together: how much severance pay is due, how many days of job-seeker allowance you qualify for, and what the unused annual leave is worth. Most people look up three different pages and check the math by hand. So I put all three on one page.

**2027 퇴직금 · 실업급여 · 연차수당 계산기 — Severance, Unemployment Benefit & Unused Leave Pay Calculator** is the 12th free calculator in the PixelNoteStudio set. Korean and English toggle, no sign-up, no email, no tracking, one self-contained HTML file that also works offline.

- Open it: https://pixelnotestudio.github.io/seller-delivery-calculators/severance-calculator/
- itch.io (15th project): https://pixelnotestudio.itch.io/severance-unemployment-leave-calculator
- All 12 free calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/
- Source (MIT): https://github.com/pixelnotestudio/seller-delivery-calculators

Below are the defaults, the formulas and the 2026/2027 rules the page applies.

## 1. Severance pay + severance income tax

Inputs: hire date, leave date (or service days entered directly), gross pay for the last 3 months, annual bonus for the last year, unused-leave pay paid in the last year.

| Item | Default result |
|---|---:|
| Service days | 1,798 (4 yr 11 mo) |
| Average-wage window | 2026-11-01 ~ 2027-01-31 (92 days) |
| 3-month wage total | ₩13,600,000 (₩12,600,000 pay + ₩1,000,000 bonus share) |
| Average daily wage | ₩147,826 |
| **Severance pay (gross)** | **₩21,845,861** |
| Service years (for tax) | 5 (partial year rounded up) |
| Service-year deduction | ₩5,000,000 |
| Converted salary | ₩40,430,066 |
| Converted-salary deduction | ₩27,458,040 |
| Severance tax base | ₩12,972,027 |
| Severance income tax | ₩324,301 |
| Local income tax (10%) | ₩32,430 |
| **Severance take-home** | **₩21,489,130** (effective 1.6%) |

The math follows the Korean Labor Standards Act and Income Tax Act:

- Average-wage window: from the day after 3 months before the leave date through the leave date (leave 2027-01-31 → 2026-11-01 to 2027-01-31, 92 days)
- 3-month wage total = last 3 months' pay + annual bonus × 3/12 + last year's leave pay × 3/12
- Average daily wage = 3-month wage total ÷ days in the window
- Severance = average daily wage × 30 days × (service days ÷ 365); under 365 days there is no statutory severance
- Severance income tax = service-year deduction → converted salary ((severance − deduction) × 12 ÷ service years) → converted-salary deduction → 6–45% bracket → ÷12 × years → local income tax 10%

## 2. Unemployment benefit (job-seeker allowance)

Inputs: age at leave, insured months, daily contractual hours (1–8), disability flag, optional daily base-wage override, and a checkbox to preview the 2027 cap revision.

| Item | Default result |
|---|---:|
| Base daily wage (last 3-month average) | ₩147,826 |
| Base-wage cap | ₩113,500 (Enforcement Decree art. 68) |
| Daily cap (cap × 60%) | ₩68,100 |
| Daily floor (minimum wage × 8 h × 80%) | ₩68,480 |
| 60% of average wage | ₩68,100 |
| **Daily benefit applied** | **₩68,480 (floor applied)** |
| Entitlement days | 210 (under 50, 60 insured months) |
| **Total estimate** | **₩14,380,800** |
| Monthly equivalent (30 days) | ₩2,054,400 |

For 2027 leavers the minimum-wage floor (₩68,480, based on the ₩10,700 minimum wage) sits above the current cap (₩68,100), so the page explains that the floor is paid. The 2027 cap had not been published as of 2026-12-24, so the current decree applies; the proposed revision (minimum wage × 8 h × 1.374 → ₩70,568 cap) is available as a preview checkbox.

| Leave year | 2026 | 2027 |
|---|---:|---:|
| Minimum wage | ₩10,320 | ₩10,700 |
| Daily floor (8 h) | ₩66,048 | ₩68,480 |
| Daily cap (current) | ₩68,100 | ₩68,100 (not yet published) |
| Revised cap | — | ₩70,568 (checkbox) |

Entitlement days follow Annex 1 of the Employment Insurance Act.

| Insured period | Under 50 | 50+ or disabled |
|---|---:|---:|
| Under 1 year | 120 | 120 |
| 1 to 3 years | 150 | 180 |
| 3 to 5 years | 180 | 210 |
| 5 to 10 years | 210 | 240 |
| 10 years or more | 240 | 270 |

## 3. Unused annual leave payout

Inputs: monthly ordinary wage (÷209 hours) or direct hourly wage, daily hours, unused leave days.

| Item | Default result |
|---|---:|
| Monthly ordinary wage | ₩4,200,000 |
| Monthly hours | 209 |
| Ordinary hourly wage | ₩20,096 |
| Daily ordinary wage | ₩160,766 |
| Unused leave days | 8 |
| **Leave payout (gross)** | **₩1,286,124** |
| Share counted in average wage (× 3/12) | ₩321,531 |

## How it was checked

Playwright headless Chromium ran **21,727 checks with 0 failures** against an independent Python reference: 91 fixed scenarios (reverse dates, empty dates, service-day boundaries 364/365/366/1825/3650/7300, age 49/50, insured 11/12·35/36·59/60·119/120 months, leap years, year-end, 2025–2029 leave years, floor/60%/cap/revision boundaries), 90 random scenarios in Korean and English, and 3 chip clicks. Mobile 390×844 and desktop 1280×900 had no horizontal overflow, console errors were 0, and no i18n label was missing.

## The 12 Free Calculators — all offline, all no sign-up

| # | Calculator | Default run |
|---|---|---|
| 1 | Seller Margin & Freelancer Take-Home (KR) | ₩30,000 sale → Naver ₩8,173 (30.0%) · Coupang ₩6,373 (23.4%) |
| 2 | Delivery App Fee & Owner Take-Home (KR) | ₩25,000 order → ₩18,290 payout · ₩6,827 profit |
| 3 | VAT & Freelancer Income Tax (KR) | ₩50M sales → ₩3,000,000 VAT |
| 4 | Creator Fee & Profit (EN) | $19 sale → Gumroad $15.75 · Etsy $16.74 · Payhip $17.20 · Ko-fi $18.15 |
| 5 | Freelance Hourly Rate & Project Quote (EN) | minimum $74.17/h · recommended $85.29/h |
| 6 | 2027 Salary Take-Home, 4 Insurances & Severance (KR) | ₩50M salary → ₩3,519,810/month |
| 7 | 2026 Year-End Tax Refund & Card Golden Ratio (KR) | ₩50M sample → ₩974,325 refund |
| 8 | Fixed-Cost Break-Even (BEP) & Target Sales (KR) | ₩6,923,077/month · 34 customers/day |
| 9 | Jeonse vs Rent vs Buy, Refinance & Rent Tax Credit (KR) | ₩879,166 · ₩1,140,000 · ₩1,646,667 per month |
| 10 | Savings, Compound Growth & Emergency Fund (KR/EN) | 46 months · ₩30,530,592 after tax |
| 11 | Couple & Household Bill Split & Settlement (KR/EN) | income ratio B → A ₩120,000 · 50:50 ₩315,000 |
| 12 | **2027 Severance, Unemployment Benefit & Unused Leave Pay (KR/EN)** | **₩21,845,861 severance · ₩21,489,130 take-home · ₩14,380,800 benefit over 210 days · ₩1,286,124 leave pay** |

The landing page is now **12 Free Calculators**: https://pixelnotestudio.github.io/seller-delivery-calculators/

## $0+ Pay What You Want Starter Bundle + 50% off code START50

The 2027 Back-Office & Money Starter Pack collects the calculators as offline single-file HTML (11 files — the bundle predates calculator #12; save #12 from the browser to keep it offline), two sample Excel sheets and a 3-page start guide. Pay $0, or name a fair price.

- Gumroad ($0+ PWYW): https://pixelnotestudio.gumroad.com/l/2027starter
- Payhip ($0+ PWYW): https://payhip.com/b/ynqHG
- Ko-fi ($0+ PWYW): https://ko-fi.com/s/67a7683034

**Code `START50` takes 50% off any full workbook** at checkout: Gumroad (14 workbooks, $1.99–$9), Payhip (whole shop) and Ko-fi (whole shop). A $1.99 tracker drops to $0.99. The 1.99 trackers cover couple & household budget, savings & net worth, freelancer client pack, subscription cancel & monthly budget, seller quick-start, tax prep quick-check, content calendar & social ROI, job search & offer comparison, and rent vs buy & housing cost.

## Korean templates on Kmong — payroll & leave workbook from ₩5,000

If the severance calculator was the start and you now need payroll and leave records for a team, Kmong listing #5 pairs with it:

- **Kmong #5 — Payslip, 4 Major Insurances & Annual Leave Auto-Calculator (Excel + PDF)**, from ₩5,000: https://kmong.com/gig/928202 — 20 employees, payroll ledger, 646-row simplified tax table, payslip auto-generation
- **Kmong #9 — 1:1 custom Excel automation / Notion workspace**, from ₩30,000: https://kmong.com/gig/943437

## Quick links

1. Severance, unemployment & leave pay calculator: https://pixelnotestudio.github.io/seller-delivery-calculators/severance-calculator/
2. itch.io build: https://pixelnotestudio.itch.io/severance-unemployment-leave-calculator
3. 12 free calculators: https://pixelnotestudio.github.io/seller-delivery-calculators/
4. $0+ PWYW starter bundle: https://pixelnotestudio.gumroad.com/l/2027starter · https://payhip.com/b/ynqHG · https://ko-fi.com/s/67a7683034
5. 50% off code `START50` on any full workbook
6. Kmong #5 payroll & leave workbook (from ₩5,000): https://kmong.com/gig/928202

Everything on the page is an estimate for reference, based on Korean law and the 2026/2027 minimum wage notice as of 2026-12-24 — not legal, tax or labor advice. Actual amounts depend on your contract and the employment center's decision.

If you try it and something is missing or confusing, leave a comment.
