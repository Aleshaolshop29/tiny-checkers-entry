# Tiny Checkers Engine — make.fun tiny-checkers-01-run-20261201

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python
(`main.py`, standard library only). It plays the house ladder through the
env at `MAKEFUN_ENV_URL`.

Engine: negamax alpha-beta with iterative deepening to a fixed node budget
(deterministic — no clock, no randomness), transposition table, killer +
history move ordering, capture quiescence, and a material + piece-square
evaluation (men advance, promotion-proximity bonus, back-rank guard, centre; kings gain value in the
endgame). Move generation is validated against pydraughts (perft 1–5 and
300 random games, zero mismatches).

Strength (local harness, Python 3.12): depth 9 from the start at 25,000
nodes/move; vs a plain depth-6 alpha-beta 3W/5D/0L in 8 games; vs a plain
depth-8 alpha-beta 1W/1D/4L in 6 games at 40,000 nodes/move; vs a random
mover 3W/0D/0L in 3 games. Average thinking ~0.2 s/move, worst observed
~0.8 s/move — inside the 10 s/move and 360 s/trial limits.

Build: `python3 build_main.py` minifies `engine.py`, lzma-compresses it and
wraps it as `main.py` (3,558 bytes). The compressed payload is the same
code; `engine.py` is the readable source (dev only, not submitted).

License: MIT. Entry for the make.fun competition
tiny-checkers-01-run-20261201 (deadline 8 Dec 2026 11:00 WIB, $250, 10 paid
places).
