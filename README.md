# DCA vs. Martingale: A Ruin-Theory View of Trading Strategies

A simulation study applying actuarial ruin theory to two position-sizing strategies that are commonly confused with each other in retail trading: Dollar Cost Averaging (DCA) and the Martingale doubling strategy.

## Overview

DCA and Martingale both involve adding to a position over time, which is why they get lumped together — but the sizing rule behind each is fundamentally different, and so is the risk profile. This project simulates both strategies on a simulated fair random-walk price process (a genuine martingale, in the stochastic-process sense) to isolate the effect of position sizing from any assumed market edge, then quantifies the difference using tools from ruin theory: probability of ruin, terminal outcome distributions, and payoff shape.

The core result: even in a perfectly fair game with zero expected value per bet, Martingale's exponential bet-doubling produces a strictly positive — often high — probability of total ruin over a realistic number of trades. Its terminal P&L distribution is bimodal: frequent small gains funding a rare but severe loss, structurally the same shape as a short-volatility or reinsurance-writer position. DCA, by contrast, is bounded in its downside and carries no ruin risk, since its risk is simply the underlying asset's ordinary market variance.

This connects to Vanderbei's (1989) martingale system theorem, which proves that DCA offers no expected-value advantage over any other non-clairvoyant strategy under a fair (martingale) price process — the argument for DCA is behavioral and structural, not statistical edge.

## Methodology

1. **Price process** — simulate a symmetric random walk (zero-drift martingale) to isolate strategy effects from market drift; a positive-drift variant is used separately to test DCA under realistic market conditions.
2. **DCA simulation** — fixed contribution per period, tracking cumulative units, average cost basis, portfolio value, and P&L.
3. **Martingale simulation** — base bet doubled after each loss and reset after each win, with ruin defined as insufficient capital to cover the next required bet or hitting a maximum consecutive-loss cap (proxy for a broker margin limit).
4. **Monte Carlo ruin analysis** — ruin probability estimated across a range of starting capital levels (1,500–2,000 simulations per level) to trace out the classic gambler's-ruin curve.
5. **Distribution comparison** — 3,000 simulated terminal outcomes per strategy, compared by shape, mean, median, and tail behaviour.

## Key Results

- Martingale's ruin probability stays high unless starting capital is very large relative to the base bet size, since required bet size grows as `base_bet × 2^k` after `k` consecutive losses.
- DCA's terminal P&L distribution is roughly continuous and bounded below by total capital invested.
- Martingale's terminal P&L distribution is bimodal — a spike of small consistent gains plus a separate mass at the ruin outcome.

## Tech Stack

`Python` · `NumPy` · `pandas` · `matplotlib` · `Jupyter`

## Repository Structure

```
├── dca_vs_martingale.ipynb   # Full simulation, Monte Carlo ruin analysis, and plots
├── requirements.txt
└── README.md
```

## Next Steps

- Add the closed-form gambler's ruin probability (classical absorbing random walk formula) alongside the simulated estimate, to validate simulation against theory
- Extend the price process to geometric Brownian motion with realistic drift/volatility calibrated to an equity index
- Test a "Martingale with capped doublings" variant (common in retail grid-bots) to see how much it actually reduces ruin risk versus reverting to plain DCA
- Frame the Martingale payoff explicitly in reinsurance terms (expected shortfall / VaR at a given confidence level) for a more direct actuarial comparison

---
*Rose Nguyen — Bachelor of Actuarial Studies (Actuarial Risk Management and Analytics), UNSW*
