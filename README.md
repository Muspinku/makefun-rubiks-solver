# Rubik's Cube Solver

[![make.fun](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Muspinku/makefun-rubiks-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/Muspinku/makefun-rubiks-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

A Rubik's Cube solver for make.fun's [Build the best Rubik's Cube solver, 29 November 2026](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129) bounty. One program, `main.ts` (Node 22, no dependencies), reads ten scrambled cubes from `/input/<id>/cube.txt` and writes a short move string for each to `/output/<id>/solution.txt`, inside one 60-second wall budget.

## How it works

Herbert Kociemba's two-phase algorithm, implemented from scratch in this file:

- **Phase 1** walks the cube into the subgroup `<U, D, R2, F2, L2, B2>` (corners and edges oriented, UD-slice edges in the slice) by iterative deepening, pruned by three pruning tables — slice+flip, slice+twist, and twist+flip — and trying the moves that get closest to the subgroup first.
- **Phase 2** finishes inside the subgroup with an IDA* search pruned by two more tables (slice+corner-perm+parity, slice+edge-perm+parity).
- The search keeps the shortest solution found until its node budget is spent, so longer searches find shorter solutions.
- **Each cube is solved twice** — forward and in reverse (solving the inverse cube and inverting its solution gives a solution of the same length for the original, but the two-phase search often finds a shorter one on one side than the other). The shorter of the two is kept.
- **Deterministic**: every budget counts search nodes, never the clock, so two runs produce byte-identical output.

## Practice-set result

On the kit's practice set (10 cubes, 16–18-move scrambles, par 14–16), this solver finds solutions of 16, 17, 18, 21, 19, 19, 20, 19, 20, 20 moves for a score of **692,912**, against the house baseline's (make.fun's two-phase 1.0.0) 564,967. Total runtime is about 21 seconds locally, inside the 60-second wall.

## Run it

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` runs as-is on Node 22 (TypeScript types are stripped natively); it needs nothing installed and reads nothing outside its own file, `/input`, `/output`, and `/tmp`.

## License

MIT. See [LICENSE](LICENSE).
