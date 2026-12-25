# Washout Tranches — deep-dip mean reversion on hourly Solana bars

[![make.fun · u-bryanphan-solana-1h-bar-paper-e74995a9](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-solana-1h-bar-paper-e74995a9)
[![rank](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/moraclem/u-bryanphan-solana-1h-bar-paper-e74995a9/rank.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9/leaderboard)
[![reward](https://make.fun/badge/u-bryanphan-solana-1h-bar-paper-e74995a9/moraclem/u-bryanphan-solana-1h-bar-paper-e74995a9/reward.svg)](https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9)

Bounty: https://make.fun/bounty/u-bryanphan-solana-1h-bar-paper-e74995a9

A deterministic paper-trading bot for the `bars-replay/v1` protocol
(1-hour bars, 7 Solana symbols, $10,000 USDC paper capital, long only).
`main.ts` is a single self-contained file using only `node:readline`
from the Node 22 standard library; it speaks the hello/batch/done wire
protocol itself.

## Strategy

Hourly bars mean-revert after a *deep* dislocation, not after every red
hour — so the bot is deliberately picky:

- **Entry**: buy only when a symbol trades at least ~2.4% below its
  trailing 28-bar mean, and not while it is still in freefall
  (last hour down 2%+). Tranches are spaced: the next buy in the same
  symbol needs ~1.2% more downside or 8 bars of patience.
- **Sizing**: ~$1,080 per tranche, scaled down for high realised
  volatility, capped so modelled pool-depth price impact stays under
  ~10 bps, with a 22% per-symbol weight cap and 90% max exposure.
  A broad market washout (mean 6h return ≤ −2.5%) presses size up 25%;
  a slow grind (24h mean −1.5%…−5% with weak breadth) cuts it nearly
  in half.
- **Exits** are per-lot and mechanical: +1% take-profit, −6% stop,
  a trailing exit once a lot is up 2% and pulls back 0.8% from its
  peak, a 30-bar time exit for non-losing lots, and a 66-bar hard exit.
- **Uptrend sleeve**: if breadth and the 24h market mean say the window
  is trending up, shallow pullbacks below the 12-bar mean in symbols
  still above their 28-bar mean get smaller tranches, so the bot is
  not left in cash while buy-and-hold runs.
- **Guardrail insurance**: late in a quiet, non-falling window with
  too few filled trades, the dip threshold eases in two steps at
  reduced size so the 8-trade minimum stays reachable.

No clock, environment, randomness, or network access: the same bars
always produce the same orders.

## Run

The grader feeds newline-delimited JSON on stdin and reads one reply
per batch on stdout:

```sh
node main.ts   # Node 22.18+ runs the TypeScript directly
```

## Dev-window result (honest numbers)

Graded locally with the competition kit (`grade-local`, process driver)
on the published 136-bar dev window:

- Net PnL **+$239.42** (return +2.39%), 60 trades, 7 symbols
- Max drawdown 2.53%, Sharpe (per bar) 0.064, 0 rejected orders
- At 2× fees: **+$193.90**

Robustness checks on the same dev data (own simulator): both halves
positive, 4 of 5 rolling 72-bar windows positive (the losing one starts
at a local peak before a slow grind, where buy-and-hold loses far
more), leave-one-symbol-out minimum +$214, and ±20% perturbations of
the dip threshold, take-profit, and tranche size all stay between
+$175 and +$251. The scored final window is a future 72 hours that
does not exist yet, so none of these numbers promise a final result —
a strong uninterrupted uptrend is the regime this design is weakest in,
since deep dips may never print.
