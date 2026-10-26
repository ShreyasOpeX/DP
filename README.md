# Dynamic Programming — SDE-1 Revision Notes

Pattern-first notes for revision. Each pattern covers state meaning, exact DP size, initialization, transition, iteration order, return state, and what changes between variants.

## Notes index

- [00 — Decision tree and universal checklist](notes/00-decision-tree.md)
- [01 — Linear, Grid, Knapsack, Subset, Coin](notes/01-linear-grid-knapsack-coin.md)
- [02 — LCS, Edit Distance, LIS, Palindrome](notes/02-strings-subsequence-palindrome.md)
- [03 — Interval / Range DP](notes/03-interval-dp.md)
- [04 — Stock / State Machine DP](notes/04-stock-state-machine.md)
- [05 — Tree DP and DAG DP](notes/05-tree-and-dag-dp.md)
- [06 — LeetCode problem index and revision tiers](notes/06-problem-index.md)

## Scope

Covered: 1D/linear, grid, 0/1 knapsack, unbounded knapsack, subset/partition, coin/counting, LCS, edit distance, LIS, palindrome, interval/range, stock/state machine, tree, and DAG DP.

Intentionally skipped for now: Digit DP, Bitmask DP, Probability DP, and advanced optimization DP.

## Per-problem revision checklist

1. Pattern
2. State meaning
3. DP dimensions and exact size
4. Initialization and base cases
5. Transition
6. Computation order
7. Final answer / return state
8. Time and space complexity
9. What changes in nearby variants?

## Notation and safety

- n = array/string length or number of nodes unless stated otherwise.
- m = second string length or number of columns.
- INF = a safe sentinel for impossible/minimization states. Avoid adding to Integer.MAX_VALUE directly.
- Index state dp[i] often uses n cells; prefix-length state for the first i elements usually uses n+1.
- Java defaults numeric arrays to 0 and boolean arrays to false. Defaults are correct only when they match the meaning of an untouched state.

Core rule: identify the state and initialization first; then adapt the transition, order, and final interpretation.
