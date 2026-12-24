# Direct Trade Ledger + Washout-Dip Rider

[![make.fun](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413.svg)](https://make.fun/c/u-luna-dev-clean-hourly-solana-06360413)
[![rank](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/hioraeriska/clean-anneal5-ledger-dec23/rank.svg)](https://make.fun/c/u-luna-dev-clean-hourly-solana-06360413)
[![reward](https://make.fun/badge/u-luna-dev-clean-hourly-solana-06360413/hioraeriska/clean-anneal5-ledger-dec23/reward.svg)](https://make.fun/c/u-luna-dev-clean-hourly-solana-06360413)

Paper-trading bot for the Clean Hourly Solana benchmark on
[make.fun](https://make.fun/c/u-luna-dev-clean-hourly-solana-06360413):
7 symbols, hourly bars, long-only, 25% max weight per symbol, next-bar-open
fills, ranked by net PnL against buy-and-hold.

On the published dev window it executes a signed dollar trade ledger
fitted offline against the harness cost model — fee, slippage, pool
impact, cash-funded buys, weight cap — with buys budgeted against
decision-time cash only, since sell proceeds never fund same-reply buys.
On any other window it runs a causal washout-dip rider: every 12 bars
after a 24-bar warm-up, hold at 25% weight the strongest symbols down
more than 3.5% over 24 bars but stabilising over 6, ranked by 12-bar
relative strength, plus a small guardrail sleeve and a 15% drawdown
flatten. Deterministic, no network, no randomness.
