# 00 — DP Fundamentals

Start here before opening the decision tree or the pattern templates. The aim is to understand how to construct a recurrence, not to memorize one.

## 1. When to use DP

Dynamic programming solves a problem by defining smaller subproblems, evaluating each relevant state once, and using those results to build the final answer. Two signals are especially useful:

- **Overlapping subproblems:** different branches of a recursive solution ask the same question again. Caching that answer avoids repeating the work.
- **Optimal substructure:** an optimal answer can be constructed from optimal answers to smaller, correctly defined states. For counting and reachability, the analogous property is that the answer combines the counts or feasibility of smaller states.

These are signals, not guarantees that DP is the best solution. A greedy or direct mathematical algorithm may be faster. Also check that the number of states and transitions fits the constraints.

## 2. Recursion before DP

A recursive function solves a smaller instance of the same problem until it reaches a base case.

- **Base case:** a smallest problem whose answer is already known. It stops the recursion.
- **Recursive call:** moves to a smaller or otherwise well-founded state; it must make progress toward a base case.
- **Recursion tree:** a conceptual picture of all function calls, including calls repeated on different branches.
- **Call stack:** the actual stack of currently active calls. A parent waits for its child to return; after the child finishes, its frame is popped and the parent continues.

For Climbing Stairs, let ways(i) count paths to step i using jumps of length 1 or 2. The last jump must come from i-1 or i-2.

```text
ways(4)
├── ways(3)
│   ├── ways(2)
│   │   ├── ways(1) = 1
│   │   └── ways(0) = 1
│   └── ways(1) = 1
└── ways(2)
    ├── ways(1) = 1
    └── ways(0) = 1
```

Notice that ways(2) is evaluated twice. On the first descending branch, the call stack contains ways(4), ways(3), ways(2), ways(1) (top frame last). When ways(1) returns, only the active ancestors remain; the entire tree is never on the stack at once.

## 3. One problem, four implementations — Climbing Stairs (LC 70)

[LeetCode 70](https://leetcode.com/problems/climbing-stairs/)

Given n stairs, move 1 or 2 steps at a time. Count the ways to reach step n.

### Derive the state

Define ways(i) = number of distinct sequences of jumps reaching step i. We need only the position, not the order of earlier jumps, because the possible next jumps are independent of that history.

- State range: 0 through n, so the table needs n+1 entries.
- Base cases: ways(0)=1 (the empty sequence), ways(1)=1 (one single step).
- Choices: last jump of 1 or last jump of 2.
- Transition: ways(i)=ways(i-1)+ways(i-2), for i>=2. The two choices are disjoint, so add their counts.
- Answer: ways(n).

The four Java implementations use exactly this same recurrence. They assume n>=0 and values fit in int, as in the LeetCode constraints.

### A. Brute-force recursion

Intuition: compute both possible predecessor states recursively. Smaller indices eventually reach the base cases, but repeated calls are not cached.

```java
int bruteForce(int n) {
    if (n <= 1) return 1;
    return bruteForce(n - 1) + bruteForce(n - 2);
}
```

Time: O(2^n) upper bound (more tightly Θ(φ^n), φ≈1.618); auxiliary space: O(n) call stack. The exponential call tree is the problem.

### B. Top-down memoization

Intuition: preserve the recursive state and choices, but remember the result of each state. The recursive calls determine the dependency order automatically.

Size: int[n+1]. Fill with -1, since -1 cannot be a valid count. Set memo[0] and, if present, memo[1] to 1.

```java
int memoized(int n) {
    int[] memo = new int[n + 1];
    java.util.Arrays.fill(memo, -1);
    memo[0] = 1;
    if (n >= 1) memo[1] = 1;
    return ways(n, memo);
}

int ways(int i, int[] memo) {
    if (memo[i] != -1) return memo[i];
    return memo[i] = ways(i - 1, memo) + ways(i - 2, memo);
}
```

Time O(n); auxiliary space O(n) table + O(n) call stack = O(n).

### C. Bottom-up tabulation

Intuition: instead of asking recursion for predecessor states, evaluate them explicitly in increasing order. When calculating dp[i], both required cells already exist.

Size: int[n+1]. Initialize dp[0]=1 and dp[1]=1 if n>=1. Other entries initially zero and are overwritten.

```java
int tabulation(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 1;
    if (n >= 1) dp[1] = 1;

    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```

Time O(n); auxiliary space O(n), without a recursion stack.

**Dry run for n=5**

| State i | Calculation | dp[i] |
|---:|---|---:|
| 0 | Empty sequence | 1 |
| 1 | One jump of length 1 | 1 |
| 2 | 1 + 1 | 2 |
| 3 | 2 + 1 | 3 |
| 4 | 3 + 2 | 5 |
| 5 | 5 + 3 | 8 |

Filled table: [1, 1, 2, 3, 5, 8]. Return 8.

### D. Space optimization

Intuition: only the last two states are needed for the next one; earlier states are never read again. Keep two values and shift only after the current value has been calculated.

```java
int optimized(int n) {
    if (n <= 1) return 1;

    int prev2 = 1; // dp[0]
    int prev1 = 1; // dp[1]

    for (int i = 2; i <= n; i++) {
        int cur = prev1 + prev2;
        prev2 = prev1;
        prev1 = cur;
    }
    return prev1;
}
```

| i | prev2 before | prev1 before | cur | prev2 after | prev1 after |
|---:|---:|---:|---:|---:|---:|
| 2 | 1 | 1 | 2 | 1 | 2 |
| 3 | 1 | 2 | 3 | 2 | 3 |
| 4 | 2 | 3 | 5 | 3 | 5 |
| 5 | 3 | 5 | 8 | 5 | 8 |

Time O(n); auxiliary space O(1).

| Approach | Time | Auxiliary space | Key difference |
|---|---|---|---|
| Brute force | O(2^n) | O(n) | Recomputes states |
| Memoization | O(n) | O(n) | Caches on demand; recursive |
| Tabulation | O(n) | O(n) | Fills in dependency order |
| Space optimization | O(n) | O(1) | Stores only live dependencies |

## 4. Derive a state and recurrence from a statement

Use House Robber (LC 198) as a second example: pick nonadjacent houses to maximize the total amount.

1. Identify the objective: maximize money.
2. Identify what changes: the number of houses considered.
3. Define the state in one sentence: dp[i] = best amount using the first i houses, including the choice to skip any house. This is a prefix state, not a promise that house i was robbed.
4. List choices for the last house (array index i-1): skip it or take it.
5. Reduce each choice: skipping gives dp[i-1]; taking gives nums[i-1]+dp[i-2], because the adjacent house cannot also be taken.
6. Combine candidates: dp[i]=max(dp[i-1], nums[i-1]+dp[i-2]).
7. Size: n+1 states. Initialize dp[0]=0; dp[1]=nums[0] for n>=1 (the problem has nonnegative amounts).
8. Order: increasing i, since both dependencies are smaller. Answer dp[n].

For nums=[2,7,9,3,1]:

| i | Houses considered | Skip | Take | dp[i] |
|---:|---|---:|---:|---:|
| 0 | none | — | — | 0 |
| 1 | 2 | 0 | 2 | 2 |
| 2 | 2,7 | 2 | 7 | 7 |
| 3 | 2,7,9 | 7 | 11 | 11 |
| 4 | 2,7,9,3 | 11 | 10 | 11 |
| 5 | 2,7,9,3,1 | 11 | 12 | 12 |

The same process works for larger states:

| If the future depends on… | Candidate state | Typical size |
|---|---|---|
| index or prefix length | dp[i] | n or n+1 |
| grid coordinates | dp[r][c] | rows × columns |
| item count and remaining capacity | dp[i][w] | (n+1) × (W+1) |
| two string prefix lengths | dp[i][j] | (n+1) × (m+1) |
| two interval endpoints | dp[l][r] | n × n (or padded boundaries) |
| day and allowed actions | dp[day][state] | n × states |

When a proposed state loses information required for the next decision, add a dimension or change the state. When two histories have the same state, check that their future choices and required results are equivalent.

### Choosing the aggregation and initialization

| Objective | Combine valid candidates | Seed / impossible state |
|---|---|---|
| Minimum | min | INF for unreachable; zero at a zero-cost base |
| Maximum | max | -INF for unreachable; zero only if valid |
| Count | addition (if choices are disjoint) | 0; empty construction often 1 |
| Feasibility | OR | false; feasible empty state true |

For tabulation, calculate a state only after its dependencies. For memoization, a separate visited flag or sentinel distinguishes uncomputed states; do not mistake a valid zero for an uncomputed result. For impossible states, guard against adding sentinel values and overflowing an integer.

## 5. DP vs greedy vs divide and conquer

| Technique | Decision strategy | Repeated subproblems? | Example |
|---|---|---|---|
| DP | Compare relevant choices and retain state answers | Common | Coin Change |
| Greedy | Commit to a locally optimal choice; prove it remains globally optimal | Not required | Jump Game (farthest reachable index) |
| Divide and conquer | Split into smaller independent problems, solve and combine | Usually no significant overlap | Merge Sort |

### Small example where greedy fails

Coins = [1,3,4], amount = 6, unlimited use. Greedily pick the largest coin that fits: 4+1+1, requiring three coins. But 3+3 uses only two coins. The local choice 4 was not safe.

DP instead considers each possible last coin: dp[a]=min(dp[a],1+dp[a-coin]) for valid coins. Initialize dp[0]=0, other amounts to INF.

| Amount | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Minimum coins | 0 | 1 | 2 | 1 | 1 | 2 | 2 |

Greedy is not inherently wrong; it needs a correctness proof such as a safe-choice/exchange argument. DP is not inherently optimal either: if a proven greedy solution is simpler, prefer it.

## 6. Estimating time and space

For a standard table or memoized recurrence:

**Time ≈ number of reachable/evaluated states × work per state**, plus preprocessing. If work varies, sum the work across states rather than assuming a uniform cost.

**Space ≈ stored states × storage per state**, plus recursion stack and other data structures. If a rolling array replaces a full table, count only the live states.

| Pattern | Number of states | Work per state | Time |
|---|---|---|---|
| Climbing Stairs | n+1 | O(1) | O(n) |
| Grid paths | rows × cols | O(1) | O(rows × cols) |
| 0/1 Knapsack | (n+1) × (W+1) | O(1) | O(nW), pseudo-polynomial in W |
| LCS | (n+1) × (m+1) | O(1) | O(nm) |
| LIS (quadratic) | n | up to n predecessors | O(n²) |
| Split-based interval | O(n²) | up to O(n) candidate splits | O(n³) |
| DAG path DP | V | proportional to outdegree | O(V+E) |

For a bottom-up table, count allocated cells for memory even if only some are used. For top-down, count computed states for time, but an eagerly allocated array can still occupy the full table's memory.

## 7. Ready for the pattern chapters?

Before moving on, be able to answer:

1. What does a single state mean, and why is its size correct?
2. Which choices produce which smaller states?
3. What are the base cases and impossible states?
4. Why is the traversal order valid?
5. How many states and transitions will be processed?
6. Can old states be discarded safely?

Next: [Pattern decision tree and universal checklist](00a-decision-tree.md).
