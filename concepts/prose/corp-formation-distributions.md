# Corporate Formation (§351), Distributions & Liquidations

## Intuition
Moving assets *into* a corporation, moving cash *out* to shareholders, and shutting a corporation *down* each follow specialized tax rules designed to prevent either **prohibitive upfront taxes on startup formation** or **triple/quadruple taxation** across corporate tiers.

## Structure

### 1. Tax-Free Corporate Formation (IRC §351)
Normally, swapping appreciated property for stock is a taxable sale. **Section 351** defers that gain if three tests are met:
1. **Transfer of "Property"** (cash, IP, equipment, real estate—**services do NOT count** and trigger immediate ordinary income).
2. **Exchange for Stock** of the corporation.
3. **80% Control Immediately After:** The transferor group owns $\ge 80\%$ of voting power and $\ge 80\%$ of all other share classes.

- **Boot (Cash / Non-Stock Received):** If a founder receives cash ("boot"), they recognize gain up to the lesser of realized gain or boot received:
  $$\text{Recognized Gain} = \min(\text{Realized Gain},\, \text{FMV of Boot})$$
  *(Losses are never recognized under §351.)*
- **Dual Basis & Gain Duplication:** The shareholder takes a **substituted basis** in the stock (IRC §358) and the corporation takes a **carryover basis** in the asset (IRC §362)—meaning the deferred pre-contribution gain is **duplicated** at both the corporate and shareholder levels.

### 2. Corporate Distributions: The 3-Tier Waterfall (IRC §301)
Cash distributed by a C-Corp to shareholders is not automatically a dividend—it flows through **Earnings & Profits (E&P)**:
1. **Tier 1 — Taxable Dividend:** Up to Current + Accumulated E&P (taxed at qualified dividend rates).
2. **Tier 2 — Tax-Free Return of Capital:** Once E&P is exhausted, distributions reduce shareholder stock basis dollar-for-dollar.
3. **Tier 3 — Capital Gain:** Once stock basis hits zero, excess distributions are taxed as capital gain.

### 3. Intercompany Dividends Received Deduction (DRD — IRC §243)
To stop earnings from being taxed 3+ times across corporate parent-subsidiary chains, C-Corps deduct a share of dividends received from other domestic corporations:

| Corporate Ownership Tier | DRD % | Effective Rate (at $21\%$ Corp Rate) | Consolidation Rule |
|---|---|---|---|
| **$< 20\%$ (Portfolio)** | **$50\%$** | $10.50\%$ | Separate tax return |
| **$20\%$–$79\%$ (Significant)** | **$65\%$** | $7.35\%$ | Separate tax return (even though GAAP consolidates at $>50\%$) |
| **$\ge 80\%$ (Affiliated Group)** | **$100\%$** | $0.00\%$ | Eligible for **Tax Consolidation** (IRC §1501)—nets Sub losses vs. Parent profits |

### 4. Complete Corporate Liquidations (IRC §§336 & 331)
When a C-Corp liquidates and distributes assets, **two levels of tax** trigger simultaneously:
- **Corporate Level (§336):** Treated as if the corp *sold* all assets at FMV, paying corporate tax on built-in gains.
- **Shareholder Level (§331):** Treated as selling stock for the net liquidation proceeds ($\text{FMV} - \text{Stock Basis}$).
*(Exception: Liquidating an $\ge 80\%$-owned subsidiary into its parent under **§332** is tax-free at both levels.)*

## Common Misconceptions
- **Misconception 1: "A founder who contributes 'sweat equity' (services) alongside cash investors qualifies for tax-free §351 treatment."**  
  *Reality:* Services are explicitly excluded from "property" under §351(d). Receiving stock for services creates immediate ordinary wage income—which is why founders use restricted stock + **Section 83(b)** elections early when share value is near zero.
- **Misconception 2: "If a parent owns 60% of a subsidiary, they file a consolidated tax return just like GAAP."**  
  *Reality:* GAAP consolidates at **$> 50\%$**, but IRS tax consolidation requires **$\ge 80\%$ of both voting power and equity value**. At $60\%$, the subsidiary files separately and dividends still face a $7.35\%$ effective tax ($65\%$ DRD).

## Notes for Future-Me
- **Forming a startup:** Watch out for **services-for-stock** and **liabilities exceeding basis** under §351.
- **Corporate M&A / restructuring:** Remember the $80\%$ cliff—crossing $80\%$ unlocks **100% DRD**, **consolidated loss netting**, and **tax-free §332 subsidiary liquidations**.
