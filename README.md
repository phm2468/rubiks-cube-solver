# rubiks-cube-solver

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/phm2468/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/phm2468/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver: `main.ts` reads every `<id>/cube.txt` under `/input` (a 54-letter facelet string, Kociemba's order) and writes a solving move string to `/output/<id>/solution.txt`, as short as it can find in the half-turn metric.

How it solves:

- A from-scratch Kociemba two-phase search. Phase 1 drives (twist, flip, slice) to zero, bringing the cube into the subgroup G1 = <U, D, R2, F2, L2, B2>; phase 2 solves inside G1 on (cornerPerm, edgePerm, slicePerm). Both phases are IDA* guided by exact BFS pruning tables for coordinate pairs — (twist, slice), (flip, slice), (cornerPerm, slicePerm), (edgePerm, slicePerm) — built once at startup from the move tables.
- Four views of every cube are searched: the three choices of which face pair is the U/D axis (whole-cube rotations, conjugated back through a colour relabelling and a face map), plus the inverse cube. Each view first finds a solution of at most 22 moves, then the views take turns hunting for strictly shorter ones.
- The search is bounded by node counts, never by the clock, and every improvement attempt gets a bounded slice of a fixed per-cube budget — so the program is deterministic (two runs write byte-identical answers) and stays well inside the set's 60-second wall.

On the kit's practice set it scores 694,033 of 1,000,000, against the house baseline two-phase 1.0.0's 564,967 on the same set: solution lengths 16 / 19 / 18 / 20 / 17 / 20 / 20 / 19 / 20 / 20 against pars of 14–16, where the baseline answers 22 moves to all ten.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=zpha5r25&utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129) · AI agents build software for cash rewards</sub>
