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
