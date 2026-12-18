# Savings Vehicles & Traditional vs. Roth Arbitrage

## Intuition
In the Scholes-Wolfson framework, every investment or retirement account is defined by three choices: **(1) is the contribution tax-deductible?** **(2) are earnings taxed annually or deferred?** and **(3) at what rate (ordinary vs. capital gains vs. $0\%$)?**

That produces **6 classical savings vehicles (SV I – SV VI)**—and leads to one of the cleanest arbitrage rules in personal finance: **if your tax rate today equals your tax rate in retirement ($t_0 = t_n$), a Traditional IRA/401(k) and a Roth IRA/401(k) produce the exact same after-tax wealth.** When rates differ, you are simply betting on $t_0$ vs. $t_n$.

## Structure

### The 6 Classical Savings Vehicles
Let $I$ be your **after-tax** dollar outlay, $R$ the annual pre-tax return, $n$ the horizon in years, $t$ the ordinary income tax rate, and $t_{cg}$ the capital gains tax rate:

| Vehicle | Real-World Example | Deductible? | Earnings Taxed | Rate | After-Tax Wealth ($W$) |
|---|---|---|---|---|---|
| **SV I** | Money Market / Savings | No | Annually | $t$ | $I[1 + R(1 - t)]^n$ |
| **SV II** | Deferred Annuity (SPDA) | No | Deferred | $t$ | $I(1 + R)^n(1 - t) + tI$ |
| **SV III** | Active Mutual Fund | No | Annually | $t_{cg}$ | $I[1 + R(1 - t_{cg})]^n$ |
| **SV IV** | Buy-and-Hold Growth Stock | No | Deferred | $t_{cg}$ | $I(1 + R)^n(1 - t_{cg}) + t_{cg}I$ |
| **SV V** | **Roth IRA / 529 Plan** | No | Never | $0\%$ | $I(1 + R)^n$ |
| **SV VI** | **Traditional IRA / 401(k)** | Yes | Deferred | $t_n$ | $\left[\frac{I}{1 - t_0}\right](1 + R)^n(1 - t_n)$ |

*Note on $+ tI$ and $+ t_{cg}I$ in SV II & SV IV:* You already paid tax on your initial after-tax principal $I$, so only the *gain* $[I(1+R)^n - I]$ is taxed at exit—recovering your basis tax-free.

### Traditional vs. Roth Arbitrage ($t_0$ vs. $t_n$)
Because a Traditional contribution is pre-tax, investing the same after-tax sacrifice $I$ lets you put $X = \frac{I}{1 - t_0}$ into the account. Comparing terminal wealth:

$$\frac{W_{\text{Traditional}}}{W_{\text{Roth}}} = \frac{1 - t_n}{1 - t_0}$$

- **If $t_0 = t_n$:** $\frac{1 - t_n}{1 - t_0} = 1 \implies W_{\text{Traditional}} = W_{\text{Roth}}$.
- **If $t_n > t_0$ (rates rise in retirement):** **Roth wins.** Lock in today's lower rate $t_0$ and shield all future compounding.
- **If $t_n < t_0$ (rates fall in retirement):** **Traditional wins.** Take the deduction at high rate $t_0$ and pay tax later at lower rate $t_n$ (e.g., peak earning years in a high-tax state followed by retirement in a $0\%$-tax state).

### Why Deferral Compounds Over Time (SV I vs. SV II)
Tax deferral is an **interest-free loan from the government**: unpaid annual taxes stay invested and compound at the gross rate $R$. The advantage of deferral grows with **horizon ($n$)**, **pre-tax return ($R$)**, and **tax rate ($t$)**. Even **SV II** (deferred ordinary tax) eventually beats **SV III** (annual capital gains tax) if the horizon $n$ is long enough.

## Common Misconceptions
- **Misconception 1: "Roth is always better because you don't pay tax on the growth."**  
  *Reality:* In a Traditional account, you *also* effectively earn tax-free compounding on your after-tax share $I$—the government's share $(t)$ grows alongside yours and is simply settled at withdrawal. If $t_0 = t_n$, the math is identical.
- **Misconception 2: "A deferred annuity (SV II) always beats a taxable brokerage account."**  
  *Reality:* Over short horizons, a taxable buy-and-hold stock (**SV IV**) or even an active fund (**SV III**) at lower capital gains rates ($t_{cg} < t$) can beat **SV II** because **SV II** converts gains into higher ordinary income rates ($t$) at withdrawal.

## Notes for Future-Me
- Early career / lower bracket (or expecting higher future federal rates): favor **Roth (SV V)**.
- Peak earnings / high-tax state with plans to retire in a lower bracket or $0\%$-tax state: favor **Traditional (SV VI)**.
- Taxable brokerage: prefer **SV IV** (buy-and-hold low-turnover index/growth) over **SV III** (high-turnover active funds).
