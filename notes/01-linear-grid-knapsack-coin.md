# 01 — Linear, Grid, Knapsack, Subset Sum, Coin DP

## 1. 1D / Linear DP

Use when the answer at an index/prefix depends on earlier positions.

- State: dp[i] = answer ending at index i or for prefix i; choose one meaning explicitly.
- Size: n for index-based state; n+1 for prefix-length state.
- Initialization: problem-specific base states.
- Order: increasing index.
- Return: often dp[n-1] or dp[n], according to state definition.

    int[] dp = new int[n]; // use n+1 for prefix-length state
    dp[0] = /* CHANGE: base at index 0 */;
    if (n > 1) dp[1] = /* CHANGE: base at index 1 */;

    for (int i = 2; i < n; i++) {
        dp[i] = /* CHANGE: combine prior states */;
    }
    return dp[n - 1];

### Common variants

**LC 70 — Climbing Stairs**
- State: dp[i] = ways to reach step i.
- Size n+1; initialize dp[0]=1 and dp[1]=1 when n>=1.
- Transition dp[i]=dp[i-1]+dp[i-2]; return dp[n].
- Change: count ways with addition, not max.

**LC 746 — Min Cost Climbing Stairs**
- Prefix/landing convention: dp[i] = min cost to reach step i before paying cost[i], with virtual top n.
- Size n+1; dp[0]=dp[1]=0.
- Transition for i>=2: dp[i]=min(dp[i-1]+cost[i-1], dp[i-2]+cost[i-2]); return dp[n].
- Alternate convention: dp[i]=cost[i]+min(dp[i-1],dp[i-2]) uses different bases. Never mix conventions.

**LC 198 — House Robber**
- State: dp[i] = max money from houses 0..i.
- Size n; dp[0]=nums[0], dp[1]=max(nums[0],nums[1]) if n>1.
- Transition dp[i]=max(dp[i-1], nums[i]+dp[i-2]); return dp[n-1].
- Change: take current house or skip it.

**LC 213 — House Robber II**
- Circular constraint: solve ranges [0,n-2] and [1,n-1], take max; handle n=1 separately.
- Change: split into two linear cases; inner recurrence unchanged.

**LC 740 — Delete and Earn**
- Aggregate points[x] += x for every occurrence.
- Size maxValue+1; treat values as adjacent House Robber houses.
- Transition dp[x]=max(dp[x-1], points[x]+dp[x-2]).
- Change: compress conflicting values into value-domain states.

**LC 91 — Decode Ways**
- State dp[i] = ways to decode first i chars; size n+1.
- Initialize dp[0]=1; dp[1]=0 for leading '0', otherwise 1.
- If s[i-1] != '0', add dp[i-1]. If two-digit value s[i-2..i-1] is 10..26, add dp[i-2].
- Change: one-char and two-char contributions are conditional on valid decodings.

**LC 139 — Word Break**
- State dp[i] = whether first i chars can be segmented; size n+1; dp[0]=true.
- For each i, try j<i. If dp[j] and s[j..i) is in dictionary, dp[i]=true.
- Return dp[n]. Change: boolean reachability + dictionary membership.

**LC 53 — Maximum Subarray**
- Kadane state endingHere = best subarray ending at current index.
- Initialize endingHere=ans=nums[0], not zero (all-negative arrays).
- Update endingHere=max(nums[i], endingHere+nums[i]); ans=max(ans,endingHere).
- Change: local state plus global max.

**LC 152 — Maximum Product Subarray**
- Track maxEnding and minEnding; negative values can swap roles.
- Initialize both to nums[0]. Each step uses old max/min and current number.
- Change: two states per index.

**LC 1137 — N-th Tribonacci**
- dp[i]=dp[i-1]+dp[i-2]+dp[i-3]; size n+1.
- Seed T0, T1, T2 exactly as defined in the problem.

**LC 55 — Jump Game**
- Often best solved greedily, not by forcing DP. If using DP, state is reachability of each index.
- Lesson: compare DP against a simpler greedy invariant.

## 2. Grid / 2D DP

- State: dp[r][c] = answer for reaching/processing cell (r,c).
- Size: m×n, where m rows and n columns.
- Initialization: start cell and boundaries according to problem.
- Order: row-major if dependencies point top/left.
- Return commonly dp[m-1][n-1].

    int[][] dp = new int[m][n];
    dp[0][0] = /* CHANGE: start value */;
    for (int r = 0; r < m; r++) {
        for (int c = 0; c < n; c++) {
            if (r == 0 && c == 0) continue;
            if (/* CHANGE: blocked/invalid cell */) {
                dp[r][c] = /* usually 0 ways */;
                continue;
            }
            int top = r > 0 ? dp[r-1][c] : /* boundary */;
            int left = c > 0 ? dp[r][c-1] : /* boundary */;
            dp[r][c] = /* CHANGE: count/min/max */;
        }
    }
    return dp[m-1][n-1];

**LC 62 — Unique Paths:** dp[0][0]=1; transition top+left. Java zeros work for other states.
**LC 63 — Unique Paths II:** obstacle cells are 0; if start blocked return 0; top row/left column must remain 0 after an obstacle.
**LC 64 — Minimum Path Sum:** dp[0][0]=grid[0][0]; transition grid[r][c]+min(top,left). Handle missing top/left carefully; do not let an artificial boundary incorrectly win.

## 3. 0/1 Knapsack

Use when each item can be selected at most once.

- State: dp[i][w] = best value using first i items with capacity w.
- Size: (n+1)×(capacity+1).
- Initialization: zeros are correct for max value with capacity at most w if selecting nothing is allowed.
- Order: i=1..n; capacity may be iterated either direction in 2D because prior row is used.
- Transition: skip dp[i-1][w]; take value[i-1]+dp[i-1][w-weight[i-1]].

    int[][] dp = new int[n+1][capacity+1];
    for (int i=1; i<=n; i++) {
        int wt=weights[i-1], val=values[i-1];
        for (int w=0; w<=capacity; w++) {
            dp[i][w]=dp[i-1][w]; // skip
            if (wt<=w) {
                dp[i][w]=Math.max(dp[i][w],
                                  val+dp[i-1][w-wt]); // CHANGE
            }
        }
    }
    return dp[n][capacity];

1D compression: size capacity+1, initialize zero, iterate items and capacity downward:

    int[] dp = new int[capacity+1];
    for (int i=0; i<n; i++) {
        for (int w=capacity; w>=weights[i]; w--) {
            dp[w]=Math.max(dp[w], values[i]+dp[w-weights[i]]);
        }
    }

**Critical:** descending capacity prevents reusing the same item.

## 4. Subset Sum / Partition

- State: dp[s] = whether sum s is achievable.
- Size target+1; initialize dp[0]=true, everything else false.
- Order: each number, sum descending.

    boolean[] dp = new boolean[target+1];
    dp[0]=true;
    for (int num : nums) {
        for (int s=target; s>=num; s--) {
            dp[s] = dp[s] || dp[s-num]; // CHANGE for count/value variants
        }
    }
    return dp[target];

**LC 416 — Partition Equal Subset Sum:** if total is odd return false; target=total/2; apply subset sum.
**LC 1049 — Last Stone Weight II:** find largest reachable s<=total/2; answer total-2*s.
**LC 494 — Target Sum:** derive subset transformation from P-N=target and P+N=total; use counting DP, not boolean reachability.
**LC 474 — Ones and Zeroes:** 0/1 knapsack with two capacities; size (m+1)×(n+1); both budget loops descend.
**LC 698 — Partition to K Equal Sum Subsets:** related partition family, but commonly requires backtracking/bitmask DP; don't force the simple one-dimensional subset template.

## 5. Unbounded Knapsack

Use when items can be reused.

- State dp[w] = best answer for capacity/amount w.
- Size capacity+1.
- Max-value version: often initialize zero if choosing nothing is allowed.
- Min-cost version: initialize INF and dp[0]=0.
- Capacity loop goes upward to allow reuse.

    int[] dp = new int[capacity+1];
    for (int i=0; i<n; i++) {
        for (int w=weights[i]; w<=capacity; w++) {
            dp[w] = /* CHANGE: min/max/count recurrence */;
        }
    }

## 6. LC 322 — Coin Change (minimum)

- State dp[a] = minimum coins for amount a.
- Size amount+1; initialize INF=amount+1, then dp[0]=0.
- Transition dp[a]=min(dp[a],1+dp[a-coin]); amount increasing.
- Return -1 if unreachable.

    int INF=amount+1;
    int[] dp=new int[amount+1];
    Arrays.fill(dp, INF);
    dp[0]=0;
    for (int a=1; a<=amount; a++) {
        for (int coin : coins) {
            if (coin<=a && dp[a-coin]!=INF) {
                dp[a]=Math.min(dp[a],1+dp[a-coin]);
            }
        }
    }
    return dp[amount]==INF ? -1 : dp[amount];

## 7. Counting coin DP

**LC 518 — Coin Change II (combinations)**
- Size amount+1; initialize dp[0]=1, others zero.
- Coin outer, amount ascending.

    int[] dp=new int[amount+1];
    dp[0]=1;
    for (int coin : coins)
        for (int a=coin; a<=amount; a++)
            dp[a]+=dp[a-coin];

**LC 377 — Combination Sum IV (ordered sequences)**
- Size target+1; initialize dp[0]=1.
- Amount outer, numbers inner.

    int[] dp=new int[target+1];
    dp[0]=1;
    for (int a = 1; a <= target; a++)
        for (int num : nums)
            if (num <= a) dp[a] += dp[a - num];

Loop-order rule: coin outer usually counts combinations; amount outer counts ordered sequences. dp[0]=1 means there is one way to choose nothing.

## Complexity reminders

- 1D: usually O(n) time, O(n) space; sometimes compress to O(1).
- Grid: O(mn) time and space.
- Knapsack: O(nW) time; O(nW) 2D or O(W) 1D.
- Subset sum: O(n·target) time, O(target) space.
- Coin change: O(amount × numberOfCoins) time, O(amount) space.
