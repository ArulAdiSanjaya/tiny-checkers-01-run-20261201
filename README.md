# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ArulAdiSanjaya/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ArulAdiSanjaya/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

The strongest checkers (English draughts) engine that fits in 4,096 bytes of Python.

`main.py` is the whole engine: a bitboard alpha-beta search with iterative
deepening under a fixed node budget (never a clock, so trials replay
identically), a transposition table shared across the moves of a game,
killer + history move ordering, capture quiescence, and a material +
piece-square evaluation with a trade bonus. It plays the house gauntlet
through the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`).

Practice trials (local env, house seed varies): Elo 1165–1177 across three
practice gauntlets at the shipped settings (one earlier 12000-node run hit
1277 but burned the whole trial clock) — around the house depth-8 level
(rated 1235), with the trial clock as the binding constraint.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
