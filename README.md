# Tiny checkers engine

An 8x8 English-draughts engine in 4,096 bytes of Python (stdlib only).

`main.py` unpacks a compressed bitboard negamax search: alpha-beta with a
transposition table, killer/history move ordering, capture quiescence and
iterative deepening to a fixed 8,000-node budget per move (never a clock, so
replays are deterministic). Eval is material (man 100, king 160) plus
piece-square tables, a trade-when-ahead term and a mobility term. It talks
to the env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`) and plays the
gauntlet to the end.

Local practice Elo is about 1200-1230 (trials 0, 2, 3, 4), playing around
the house depth-8 / 32k-node levels.
