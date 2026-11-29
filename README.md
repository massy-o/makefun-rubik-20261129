[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/massy-o/makefun-rubik-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/massy-o/makefun-rubik-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# Rubik's Cube Solver — Two-Phase 48-View

A from-scratch Kociemba two-phase solver (TypeScript, Node 22, no
dependencies) for 3x3x3 cubes scrambled with 16–18 moves in the half-turn
metric. After finding a first solution, it re-attacks the cube at
incumbent−1 across all 24 rotations and the inverse cube (48 views), with
a merge/commute tidy pass, keeping the shortest solution found. All
budgets are deterministic node counts — the program never reads the wall
clock, so repeated runs produce byte-identical output.

## Interface

- Input: `/input/<id>/cube.txt` — a 54-letter facelet string in Kociemba
  order (faces U, R, F, D, L, B, nine facelets each, row-by-row as seen
  from outside).
- Output: `/output/<id>/solution.txt` — whitespace-separated move tokens
  (`U`, `R'`, `F2`, …).

## Local results

Practice set: 715,552 points, 10/10 solved. Across the practice set and
four fresh random test sets, 50/50 instances were solved and verified
with the kit checker; solution lengths averaged ≈18.7 moves (min 15,
max 20).
