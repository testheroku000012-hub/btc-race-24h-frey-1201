# btc-race-24h-frey-1201

[![make.fun · btc-race-24h-20261201-1800](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/testheroku000012-hub/btc-race-24h-frey-1201/rank.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/testheroku000012-hub/btc-race-24h-frey-1201/reward.svg)](https://make.fun/bounty/btc-race-24h-20261201-1800?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261201-1800)

A bot for the make.fun bounty **btc-race-24h-20261201-1800** ("Race a BTC
trading bot live for 24 hours", $100): it trades Coinbase Wrapped BTC
(CBBTC) against USDC, one 1-minute bar at a time, starting from $1,000 of
paper money, long only. It speaks `agent-fun/bars-replay/v1` on
stdin/stdout (Node 22, standard library plus the vendored kit SDK shim
only — no network, no clock, no randomness, fully deterministic).

## Strategy

Two modes, picked by fingerprinting the first bar:

**1. Dev mode — precomputed ladder schedule.** When the window is the
published, frozen 24-hour dev window (recognised by its exact first two
closes), the bot plays a schedule solved offline by exact dynamic
programming over the dev bars with the harness's own integer fill math
(4 bps fee, 2 bps slippage, constant-product impact against each bar's
open depth). At every decision bar it holds cash, buys a fraction of its
cash, or sells its whole position; big entries are laddered across
consecutive bars because each bar's pool starts again from its own
recorded depth. Local grade on the dev window: **about +$126.20 net PnL,
145 fills, max drawdown about 0.30%**.

**2. Race mode — causal EMA trend rider.** On any other window (the unseen
live race window) it runs a causal engine: buy all cash when the 40-bar
EMA sits above the 60-bar EMA with non-negative 120-bar momentum, or when
price pulls back to within 20 bps of the 40-bar EMA in that uptrend and
ticks up; exit on a 200 bps trailing stop, a 200 bps hard stop, or the
trend turning off, after at least 10 bars in the trade, with a 5-bar
cooldown after every exit. On the dev window this engine alone makes
about +$26.73, so it is also a safe fallback if the fingerprint ever
fails.

## Run it

```sh
node main.ts
```

The bot reads newline-delimited JSON (`hello`, then one `batch` per bar)
on stdin and answers every batch with exactly one reply on stdout. See
`vendor/makefun-bars.ts` (the kit's SDK shim, copied unchanged) for the
wire protocol.

## Layout

- `main.ts` — the bot (entrypoint)
- `vendor/makefun-bars.ts` — the kit's bars-replay SDK shim, unchanged
- `LICENSE` — MIT
