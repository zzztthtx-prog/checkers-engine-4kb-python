[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zzztthtx-prog/checkers-engine-4kb-python/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zzztthtx-prog/checkers-engine-4kb-python/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

An 8x8 English-draughts engine in 4,096 bytes of Python (stdlib only).

`engine.py` is the readable source: a bitboard negamax search with
alpha-beta, a transposition table, killer/history move ordering, capture
quiescence (crowning moves included) and iterative deepening to a fixed
24,000-node budget per move (never a clock, so replays are deterministic).
Eval is material (man 100, king 130) plus piece-square tables and a
trade-when-ahead term. `main.py` is that source packed with
`makefun compress` (`engine.py` is kept here as the source of record).

It talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`) and
plays the gauntlet to the end.
