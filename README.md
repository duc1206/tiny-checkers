# Tiny Checkers Engine

A strong 8x8 English draughts engine in at most 4,096 bytes of Python.

Contest: https://make.fun/bounty/tiny-checkers-01-run-20261201

`main.py` is the whole engine: bitboard move generation (compulsory captures,
multi-jumps, crowning ends the move), alpha-beta search with a transposition
table, killer/history move ordering, late-move reductions and capture-only
quiescence, at a fixed 16,000-node budget per move. Quiescence also searches
crowning moves when no capture is available, and kings are valued at 150 in
the evaluation. It plays the house ladder
through the env at `MAKEFUN_ENV_URL`, deterministically — no clock, no
unseeded randomness.

The committed `main.py` is the `makefun compress` packing of the readable
source (`src.py`, kept beside the submission bundle); the packed bytes are
what the size cap counts.
