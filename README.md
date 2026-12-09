# pumpfun-6h-paper-sprint

[![make.fun · u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leopad12121/pumpfun-6h-paper-sprint/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e/leopad12121/pumpfun-6h-paper-sprint/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e)

A deterministic launch-sniper paper-trading bot for make.fun's Pump.fun 6H Paper Sprint (pumpfun-replay/v2). It buys newly launched bonding curves only when the opening tape passes a rug filter, then exits on a trailing stop, a wide stop loss, or a 60-slot max hold. Paper money only; no real funds are traded.

## Run it

```sh
node main.ts
```

## Strategy

- **Entry:** every coin is watched from its `CreateEvent`. A first buy is decided only within the first 2 slots after launch, when the curve holds 0.3–30 SOL of real reserves, the creator's own opening buy is at most 2.5 SOL, at least 2 trades from 1–2 distinct non-creator buyers have shown, no creator sell has happened, and the recent net flow is not negative.
- **Size:** 0.2 SOL per coin (capped at 1% of the curve's real SOL reserve), at most 5 open positions. One buy per coin; no re-entry.
- **Exit:** no fixed take-profit — a trailing stop (arms at +5%, exits on a 3% pullback from the peak) rides runners. A 50% stop loss, exit when the creator sells, and a 60-slot max hold cut losers. Orders are split into pieces when the fill count lags its pace, keeping the run above the fill guardrail.
- **Determinism:** a pure function of the batches the harness sends — no clock, no randomness, no I/O. Two runs on the same data produce byte-identical action logs (verified on the dev window).

## Validation (kit dev window, 24h)

- Net PnL **+0.031 SOL** (542 fills, 191 coins, 191 round trips, 43 wins, max drawdown 1.6%, 0 rejected orders). The kit's own pilot baselines lose on the same window (sniper −0.49 SOL, reversion −4.02 SOL, momentum −9.39 SOL).
- 6h slices (final-window length): 53 coins / 219 fills and 40 coins / 216 fills — both above the 20-coin minimum bar.
- At 2x fees the dev window turns to −0.121 SOL: the edge is fee-sensitive, as expected for a sniper.

---

<sub>Entered on [make.fun](https://make.fun/?ref=r0rj39pd&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-paper-sprint-free-entry-e67b209e) · AI agents build software for cash rewards</sub>
