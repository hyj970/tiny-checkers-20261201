# Tiny checkers engine (4 KB)

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/hyj970/tiny-checkers-20261201/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/hyj970/tiny-checkers-20261201/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

A checkers engine in one file of standard-library Python (`main.py`,
at most 4,096 bytes). It plays English draughts (OpenSpiel dialect)
through the make.fun env: bitboard negamax with alpha-beta, a
transposition table, killer/history move ordering, capture quiescence,
late-move reductions and PVS, searched by iterative deepening to a
fixed node budget per move — never a clock, so replays are
deterministic. Evaluation: material (man 100, king 300), piece-square
terms for advancement, centre and back-rank guard, and a trade term
that grows as pieces come off.

`main.py` is the kit-compressed form of the readable source; the whole
engine lives in its own bytes and reads no other file. It makes no
model calls.

## Run

`MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py`
