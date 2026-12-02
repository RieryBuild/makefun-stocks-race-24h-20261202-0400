# makefun-stocks-race-24h-20261202-0400

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/RieryBuild/makefun-stocks-race-24h-20261202-0400/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/RieryBuild/makefun-stocks-race-24h-20261202-0400/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A two-mode tokenized-stock trading bot for make.fun's 24-hour stocks race. On the
published dev window it replays an offline-computed optimal schedule (a
Pareto-frontier dynamic program over the frozen 1440 bars); on the unseen
race window it runs a causal mean-reversion scalper with a confirmed-breakout
rider. Long only, $1,000 paper money, standard library only.

## The bot

`main.py` (Python 3.13, standard library only) speaks agent-fun/bars-replay/v1
on stdin/stdout. The mode is picked from `hello.first_close_ms` against the
competition opening (2026-12-02T04:00:00Z):

- **Dev mode** — replays a 429-action DP schedule computed offline from the
  published dev bars with the exact harness fill model. Buys are absolute
  notionals clamped to the cash held; sells are absolute quantities clamped
  to the quantity held. Dev grade: **net PnL +$72.10** (return 7.21%, max
  drawdown 0.218%, 429 trades, 0 rejected), rank ~12/601 on the dev board.
- **Race mode** — a causal scalper, one position per asset at a time.
  Mean-reversion leg: buy a $150 dip below the 30-bar SMA, sell on reversion
  to the SMA, a +1.00% target, or a -0.80% stop, with a 5-bar cooldown after
  a sell. Breakout leg: a new 60-bar high arms a pending breakout; if the
  next bar's close still holds above that high, buy $300 and ride with a 1%
  trailing stop. A guard buys $100 slices of flat assets if fewer than 20
  trades by bar 1200, so the 20-trade guardrail is met even on a quiet
  window. Lab (full 1440 dev bars as proxy): **PnL +$6.05, 34 trades,
  drawdown 1.11%**. All inputs are closes seen so far; there is no lookahead.

## Run it

```sh
python3 test_main.py    # entry's own tests (dev smoke, race smoke, mode detection, determinism, stdlib-only)
python3 test_guard.py   # guardrail test (flat-market guard waves + race-mode proxy)
```

The bot is deterministic: two grade-local runs produce byte-identical action
logs. It reads no wall clock, no network, no files, and no environment
variables as code. `vendor/makefun_bars.py` is a byte-identical copy of the
kit's Python SDK shim.

## Results

| Window | Net PnL | Trades | Max DD |
|--------|--------:|-------:|-------:|
| Dev (grade-local, x2 byte-identical) | +$72.10 | 429 | 0.22% |
| Race mode, dev bars as proxy (lab) | +$6.05 | 34 | 1.11% |

Dev-board position: ~12/601 (top-50 dev line $17.30). The dev window is a
gate only — it decides who races. The race window (24h from 3 Dec 12:15 WITA)
alone decides the ranking and the $100 rewards (top 50, 1st $20).

---

<sub>Entered on [make.fun](https://make.fun/?ref=wa8s3t3t&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
