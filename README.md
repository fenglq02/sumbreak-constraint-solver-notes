# Sumbreak Constraint Solver Notes

Notes on modeling row-and-column sum puzzles, pruning infeasible states early, and choosing fast backtracking heuristics for daily grid puzzles.

## 1. Problem Formulation

A standard grid sum puzzle places integers (or selects active cells) on an `N x N` board so that:

1. Every row `i` matches its target sum `R[i]`.
2. Every column `j` matches its target sum `C[j]`.
3. Optional region or parity constraints hold without duplicate conflicts.

## 2. Constraint Propagation Before Search

Rather than branching blindly over `2^(N*N)` subsets, compute remaining slack per row and column after each assignment:

- **Forced Exclude**: If `current_sum + cell_value > target`, prune immediately.
- **Forced Include**: If `remaining_sum == sum(unassigned_cells)` for positive entries, lock every remaining cell in that line.
- **Most-Constrained Line Heuristic**: Branch next on the row or column with the fewest valid subset combinations.

```python
def feasible_line(current: int, unassigned: list[int], target: int) -> bool:
    if current > target:
        return False
    return current + sum(unassigned) >= target
```

## 3. Verifying Daily Solutions

You can test the rules and check step-by-step moves on the [Daily Sumbreak Grid Solver](https://sumbreaksolver.com/) or review the mechanics guide in [Sumbreak Solver](https://sumbreaksolver.com/how-to-play) when debugging edge-case boards with negative or repeated values.

## Complexity Notes

For `6 x 6` to `8 x 8` grids, combining line-level subset precomputation with MRV (minimum remaining values) typically reduces node visits by over 95% compared to naive DFS.

## License

MIT — algorithm notes for puzzle enthusiasts and developers.

- [Generating Balanced Sumbreak Practice Grids](https://fenglq02.github.io/sumbreak-constraint-solver-notes/unlimited-practice-generator.html) — Reverse construction, branching targets, and client-side difficulty gating.
