# tiny-checkers-engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dannytungadi5/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dannytungadi5/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in at most 4,096 bytes of Python 3.13, built for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. It plays the house ladder over the env protocol: bitboard move generation, alpha-beta search with a transposition table to a fixed node budget (fully deterministic, no clock), and a tuned evaluation.

## Run it

```sh
MAKEFUN_ENV_URL=http://localhost:8080 python3.13 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201)</sub>
