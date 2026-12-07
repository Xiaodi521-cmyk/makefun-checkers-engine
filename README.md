[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Xiaodi521-cmyk/makefun-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Xiaodi521-cmyk/makefun-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

Built for the [make.fun bounty: The strongest checkers engine in 4 KB of Python](https://make.fun/bounty/tiny-checkers-01-run-20261201).

An 8x8 English draughts engine in 4 KB of Python (standard library only).
It talks to the env at `MAKEFUN_ENV_URL` (`/game`, `/move`, `/resign`)
and plays every game of the trial.

How it plays: bitboard move generation (compulsory captures, multi-jumps,
crowning ends the move), alpha-beta search with iterative deepening to a
fixed node budget per move (deeper in the middlegame, up to 20 plies in
the endgame), a transposition table with mate-distance adjustment, killer
moves, a history table, late-move reductions and principal-variation
search, capture extensions and incremental evaluation
(material + piece-square terms + a trade bonus as pieces come off).
Practice trials with the official scorer: 1257, 1288 and 1341 Elo.

Deterministic: every move comes from a fixed node count, never a clock,
so a replay plays the same game.
