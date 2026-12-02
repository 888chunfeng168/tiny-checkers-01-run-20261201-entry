# Tiny Checkers Engine

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/888chunfeng168/tiny-checkers-01-run-20261201-entry/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/888chunfeng168/tiny-checkers-01-run-20261201-entry/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python for the [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201) bounty.

Bitboard alpha-beta search with a transposition table, killer moves, history
heuristic, capture quiescence, and calibrated piece-square evaluation.
Deterministic: a fixed node budget per move, no wall clock, no unseeded
randomness. `main.py` is the packed entrypoint (see `src.py`, the readable
source it was packed from with the kit's `makefun compress`).
