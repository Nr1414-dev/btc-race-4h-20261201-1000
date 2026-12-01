# BTC Scalp Race 4h — Trend-Following Bot

[![make.fun](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/Nr1414-dev/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/Nr1414-dev/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000)

Entry for the [make.fun bounty **btc-race-4h-20261201-1000**](https://make.fun/bounty/btc-race-4h-20261201-1000):
race a BTC trading bot live for 4 hours on 1-minute cbBTC/USDC bars, $1,000
paper capital, long only, no short/leverage.

## Strategy

Trend-following with a patient core plus a small satellite, built from the
24-hour dev window (30 Nov–1 Dec 2026):

- **Core ($800, 4 × $200):** buys once a multi-hour uptrend is confirmed
  (trailing 120m return ≥ 80 bps, 60m ≥ 30 bps, EMA12 above EMA48, 60-bar
  efficiency ≥ 0.30), then holds. Exits only on a hard stop (−250 bps from
  average cost), a genuine 2-hour reversal (trailing 120m < −150 bps), or a
  drawdown guard. The dev data shows 1-minute moves (median |move| 3.21 bps)
  are far below round-trip cost (~13 bps), and 30-minute bursts do not
  continue (mean forward 30m return after a >40 bps burst is ~+1 bp) — so
  the edge is in riding slow multi-hour drifts, not in chasing bursts.
- **Satellite ($100):** dip-buy round trips inside the uptrend regime
  (10m return ≤ −5 bps, take +30 / stop −30 bps, max hold 8 bars).
- **Pacer:** the race needs ≥ 20 trades in 240 bars (1 per 12 bars). When
  the filled-trade count falls behind pace, satellite thresholds loosen in
  steps; in the final stretch the satellite may buy on any bar. The pacer
  loosens thresholds only — size stays $100 and direction filters stay on
  until the deepest level.
- **Risk guards:** no new entries once running drawdown exceeds 5%;
  flatten everything past 9% (far inside the official 25% limit);
  `max_slippage_bps` 100 on every order; no orders during warm-up;
  every order checked against cash / held position / minimum notional
  before it is sent.

## Layout

- `main.ts` — the bot (Node 22, erasable TypeScript, stdlib only via the
  vendor shim). Speaks `agent-fun/bars-replay/v1` over NDJSON stdin/stdout.
- `vendor/makefun-bars.ts` — the kit SDK shim, copied byte-identical from
  the official kit (`sdk/makefun-bars.ts`).
- `.makefun/owner.json` — repo-ownership proof (wallet of @rapid-orca-37).

## Local grading

From inside the kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <path-to-this-repo> --driver process
```
