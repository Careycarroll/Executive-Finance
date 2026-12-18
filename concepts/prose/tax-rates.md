# Marginal, Average, and Effective Tax Rates

## Intuition
In finance and tax planning, people casually say "our tax rate is 21%"—but three very different tax rates exist, and using the wrong one leads to bad capital budgeting and deal decisions:

- **Marginal Tax Rate (MTR):** The tax rate on the **next dollar** of taxable income (or next dollar of deduction). **This is the only rate that matters for forward-looking decisions.**
- **Average Tax Rate (ATR):** Total tax paid divided by **taxable income** (the statutory base).
- **Effective Tax Rate (ETR):** Total tax paid divided by **GAAP book income** (or broad economic income).

## Structure

### Definitions & Formulas

$$\text{Marginal Tax Rate (MTR)} = \frac{\Delta \text{Tax Liability}}{\Delta \text{Taxable Income}}$$

$$\text{Average Tax Rate (ATR)} = \frac{\text{Total Tax Liability}}{\text{Taxable Income}}$$

$$\text{Effective Tax Rate (ETR)} = \frac{\text{Total Tax Liability}}{\text{Pre-Tax GAAP / Economic Income}}$$

### Which Rate to Use When

| Rate Metric | Formula | Best Used For | Never Used For |
|---|---|---|---|
| **Marginal (MTR)** | $\Delta \text{Tax} / \Delta \text{Taxable Income}$ | Project NPV, lease vs. buy, debt tax shields, M&A cash flows, Traditional vs. Roth arbitrage | Measuring historical tax fairness |
| **Average (ATR)** | $\text{Tax} / \text{Taxable Income}$ | Checking total statutory compliance cost against the legal tax base | Evaluating an incremental project or deduction |
| **Effective (ETR)** | $\text{Tax} / \text{Book or Economic Income}$ | 10-K financial statement analysis, peer benchmarking, policy debates | Incremental capital allocation or financing decisions |

### Why MTR $\ne$ Statutory Bracket & Why ETR $\ne$ ATR
- **Progressive brackets:** In a progressive system, $\text{ATR} < \text{MTR}$ above the lowest bracket.
- **Hidden MTR traps:** Phaseouts, Net Operating Losses (NOLs), and minimum taxes can make a taxpayer's *true* economic MTR much higher—or $0\%$ if sitting on massive NOLs—than the headline statutory rate.
- **ETR vs. ATR gap:** Economic/GAAP income includes items excluded from the statutory tax base (tax-exempt municipal bond interest, accelerated depreciation timing differences, R&D credits, foreign rate differentials). A firm facing a $21\%$ statutory corporate rate can easily report a $12\%$–$15\%$ GAAP ETR.

## Common Misconceptions
- **Misconception 1: "Use the company's 10-K Effective Tax Rate (ETR) to value the interest tax shield on new debt."**  
  *Reality:* ETR is a backward-looking average across *all* past activities, credits, and foreign income. A new dollar of U.S. interest deduction saves cash taxes at the **Marginal Tax Rate (MTR)**—not the blended ETR.
- **Misconception 2: "Moving into a higher tax bracket means all of your income is taxed at the higher rate."**  
  *Reality:* Only the **marginal** dollars above the bracket threshold are taxed at the higher rate; your **Average Tax Rate (ATR)** rises smoothly and always stays below your top marginal rate.

## Notes for Future-Me
Whenever you model a decision in [Stock Valuator](../../pages/analyze/stock-valuator.html) or [Deal Workbench](../../pages/analyze/deal-workbench.html), ask: *"What is the tax on the **next** dollar of cash flow?"* Use **MTR** for incremental cash flows and debt shields, and use **ETR** only when benchmarking historical 10-K tax efficiency.
