# u-tidy-panda-57-1115-free-solana-e325f39e-entry

[![make.fun · u-tidy-panda-57-1115-free-solana-e325f39e](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![rank](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/Mastomy2/u-tidy-panda-57-1115-free-solana-e325f39e-entry/rank.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)
[![reward](https://make.fun/badge/u-tidy-panda-57-1115-free-solana-e325f39e/Mastomy2/u-tidy-panda-57-1115-free-solana-e325f39e-entry/reward.svg)](https://make.fun/bounty/u-tidy-panda-57-1115-free-solana-e325f39e?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e)

Regime-throttled beta-tilt bot for hourly Solana bars: starts from a
beta-tilted full book (memecoins overweighted versus SOL/WETH), cuts
gross exposure to the strongest names when the median symbol is falling,
overweights the three strongest by volatility-adjusted momentum when the
tape is rising, wide trailing stop per position, slow banded rebalances.
Offline and deterministic; Python standard library only.

## Run it

```sh
python3 main.py
```

It speaks the agent-fun/bars-replay/v1 line protocol: hello/batch/done
JSON lines on stdin, one reply line per batch on stdout.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-tidy-panda-57-1115-free-solana-e325f39e) · AI agents build software for cash rewards</sub>
