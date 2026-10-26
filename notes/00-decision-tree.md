# 00 — DP Decision Tree and Universal Checklist

## Pattern decision tree

    Start: identify the changing information / structure
    |
    +-- One index through an array or sequence?
    |   +-- Previous positions -> 1D / Linear DP
    |   +-- Valid subsequence ending at i -> LIS-style DP
    |
    +-- Grid / matrix?
    |   +-- Paths / min cost / max score -> Grid DP, dp[r][c]
    |   +-- Strictly increasing moves -> implicit DAG; DFS+memo or topo DP
    |
    +-- Items + capacity / target sum?
    |   +-- Each item used once -> 0/1 Knapsack / Subset Sum (1D loop downward)
    |   +-- Item can be reused -> Unbounded Knapsack (1D loop upward)
    |   +-- Minimum count -> min-cost DP
    |   +-- Number of ways -> counting DP; loop order distinguishes combinations/sequences
    |
    +-- Two strings?
    |   +-- Common subsequence -> LCS
    |   +-- Insert / delete / replace -> Edit Distance
    |   +-- Deletion-only based on common subsequence -> LCS-derived formula
    |
    +-- One string and palindrome?
    |   +-- Best palindromic subsequence -> dp[l][r], short intervals first
    |   +-- Is substring palindrome / count substrings -> boolean dp[l][r]
    |
    +-- Range / interval + split, merge, cut, burst?
    |   +-- dp[l][r], try split/last operation k -> Interval DP
    |
    +-- Buy / sell / cooldown / fee / transaction limit?
    |   +-- dp[day][state] (+ transaction dimension) -> State Machine DP
    |
    +-- Tree where parent answer depends on children?
    |   +-- DFS/postorder; return one or more states -> Tree DP
    |
    +-- Directed acyclic dependencies?
        +-- Topological order + DP, or DFS + memo -> DAG DP

## Universal checklist

    PATTERN:
    STATE: dp[...] means ...
    DIMENSIONS / SIZE:
    INITIALIZATION:
    BASE CASES:
    TRANSITION:
    COMPUTATION ORDER:
    FINAL ANSWER:
    TIME / SPACE:
    VARIANT-SPECIFIC CHANGE:

## State-design prompts

- What information from earlier choices affects what I can do now?
- Is the state an index, prefix length, capacity, pair of indices, node, day, or combination?
- Does it mean an answer ending at a position, for a prefix, or inside an interval? These meanings are not interchangeable.
- Are we minimizing, maximizing, counting, or checking reachability?

## Initialization rulebook

| Goal / state meaning | Typical initialization |
|---|---|
| Max score with zero a valid baseline | 0 |
| Max score where state may be unreachable | -INF for unreachable states |
| Minimum cost | INF, then valid base states |
| Count ways | 0; seed the empty/base construction with 1 |
| Boolean reachability | false; seed dp[0] = true for sum 0 |
| LCS | zero row and column |
| Edit distance | dp[i][0]=i, dp[0][j]=j |
| LIS ending at each item | each dp[i]=1 |
| LPS | dp[i][i]=1 |
| Palindrome boolean | false initially; diagonal true |
| Coin Change minimum | INF, dp[0]=0 |
| Coin Change II | dp[0]=1 |
| Stock | hold=-prices[0], cash=0 |
| Tree DP | problem-specific null return, often zero |
| DAG longest path | 0 or 1 based on whether length counts edges or nodes |
| DAG shortest path | INF; source 0 |

Never assume Java's default zero is correct for every DP. Initialization is part of the algorithm.

## Computation order

| Pattern | Order |
|---|---|
| 1D | increasing index |
| Grid | top-to-bottom / left-to-right if dependencies point up/left |
| 0/1 1D knapsack | items forward, capacity downward |
| Unbounded 1D knapsack | items forward, capacity upward |
| Prefix-string DP | increasing prefix lengths |
| Palindrome / interval | shorter intervals before longer intervals |
| Stock | days forward; use prior-day states |
| Tree | postorder: children before parent |
| DAG | topological order, predecessors before successors |

## Common mistakes

- Ambiguous dp[i] definition.
- Mixing index i with first i elements.
- Allocating n when a prefix state needs n+1.
- Using zero as impossible in a minimization DP.
- Forgetting dp[0]=1 for counting constructions.
- Iterating upward in 0/1 knapsack and reusing an item.
- Using updated stock state instead of prior-day values.
- Computing interval states in the wrong order.
- Returning a subtree value when answer is a separate global optimum.
- Applying DAG DP when cycles may exist.
