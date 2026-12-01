# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ikancesi/tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ikancesi/tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic 8x8 English draughts engine in 4,095 bytes of Python 3.13 (stdlib only), built for the [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201) bounty on make.fun.

## Architecture

- 32-bit bitboards with O(1) directional move/capture detection and SWAR 16-bit half-board Texel-tuned tapered PST tables
- Exact 40-ply DTC retrograde endgame tablebases (`KvK` + `KKvK`) computed at startup
- Iterative-deepening PVS with persistent transposition table (including quiescence cutoffs), LMR, single-reply extensions, killers, and flat history table
- Checkers heuristics: back-rank bridge defense, man/king mobility, rank 3-4 support, passed-man runaways, double-corner endgame push, asymmetric trade scaling, and 40-ply draw awareness
- Strictly deterministic node-budget search with HTTP/1.1 keep-alive
