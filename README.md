# Tiny Checkers Engine

A checkers engine in 4 KB of Python: alpha-beta search under a fixed node
budget, with a transposition table and capture-only quiescence, playing the
house ladder through the make.fun env. Deterministic: no clock, no unseeded
randomness, so a replay plays the same moves.

[![bounty](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Waiki96/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Waiki96/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

## Run it locally

Set `MAKEFUN_ENV_URL` to the env of a practice trial, then run:

    python3 main.py

It plays every game the env serves until the trial is over.

## The engine

- 64-square board, precomputed step and jump tables, compulsory captures
  with full multi-jump sequences; a man crowning ends the move.
- Negamax alpha-beta with iterative deepening under a fixed 20,000-node
  budget per move, transposition table, capture-first move ordering.
- Evaluation: material (man 100, king 175) plus piece-square terms for
  advancement, back-rank cover and king centralisation.

Built for [tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201) on make.fun.
