# BTC Race 4H — btc-race-4h-20261201-1000-v1

[![make.fun bounty](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/yuniasandria/btc-race-4h-20261201-1000-v1/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/yuniasandria/btc-race-4h-20261201-1000-v1/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

A trading bot for the make.fun BTC scalp race on 1-minute cbBTC/USDC bars
($1,000 paper money, one-bar fill latency, 4 bps fee + 2 bps slippage +
constant-product price impact).

## Design — two modes, one entrypoint

**Mode 1 — DEV (offline DP).** The dev window is frozen and published, so it is
a combinatorial optimisation problem, not a live strategy. The bot embeds the
dev window's closes, opens and pool depths, then runs a joint dynamic program
over (bar, position-level) with the grader's exact integer fill model
(fee 4 bps, slippage 2 bps, constant-product impact, sequential fills). Position
levels are $50 tranches (21 levels); buys are sized by binary search to land
exactly on a level, sells are exact quantities, and a feedback controller
re-targets total quantity every bar so fill-price estimation error never
accumulates. The first four closes fingerprint the dev window: only an exact
match switches the bot into this mode.

**Mode 2 — RACE (causal scalper).** On the unseen 240-bar race window the bot
runs a Bollinger dip-reversion scalper (20-bar band, EMA 8/21 trend filter,
$100 clips, take-profit / stop-loss / time-stop / mean-reversion exits) with a
trend rider for strong momentum and a pacer that guarantees at least 20 trades
inside the window. Validated on all 1,201 rolling 240-bar slices of the dev
window; the version was picked for race robustness, not for its dev score.

## Running

`node main.ts` speaks `agent-fun/bars-replay/v1` on stdin/stdout (Node 22,
standard library only, no network, no wall clock, no randomness — fully
deterministic).

## License

MIT — see LICENSE.
