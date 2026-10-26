# 03 — Interval / Range DP

## Recognition and generic template

Look for a range [l,r], substring, merging, cutting, bursting, parenthesization, or a split decision.

- State: dp[l][r] = optimal answer for interval [l,r].
- Size: usually n×n; with virtual boundaries, often (n+2)×(n+2) or (numberOfCuts+2)².
- Initialization: min -> INF; max -> a valid baseline or -INF; count -> 0; trivial intervals have explicit bases.
- Order: interval length increasing.
- Transition: try every split/last operation k.
- Return: usually dp[0][n-1] or a boundary state such as dp[0][m+1].

    int[][] dp=new int[n][n];
    // CHANGE: initialize base states and min/max sentinel.
    for (int len=2; len<=n; len++) {
        for (int l=0; l+len-1<n; l++) {
            int r=l+len-1;
            dp[l][r]=/* CHANGE: initial candidate */;
            for (int k=l; k<r; k++) {
                int candidate=dp[l][k]+dp[k+1][r]+/* combine cost */;
                dp[l][r]=Math.min(dp[l][r],candidate); // CHANGE min/max
            }
        }
    }
    return dp[0][n-1];

Not all interval problems use identical split boundaries. Some use dp[l][k]+dp[k+1][r]; boundary problems may use dp[l][k]+dp[k][r]. Let the state definition determine the recurrence.

## LC 312 — Burst Balloons

- Pad with virtual 1s: arr = [1, nums..., 1].
- State: dp[l][r] = max coins from balloons strictly between boundary indices l and r.
- Size: (n+2)×(n+2); initialize zero (empty interval earns zero).
- Order: gap increasing, starting at gap 2.
- Choose k as the last balloon burst in (l,r), so l and r remain when k bursts.
- Transition: dp[l][r]=max(dp[l][k]+dp[k][r]+arr[l]*arr[k]*arr[r]), l<k<r.
- Return dp[0][n+1].

    int n=nums.length;
    int[] arr=new int[n+2];
    arr[0]=arr[n+1]=1;
    for (int i=0; i<n; i++) arr[i+1]=nums[i];
    int[][] dp=new int[n+2][n+2];
    for (int gap=2; gap<n+2; gap++) {
        for (int l=0; l+gap<n+2; l++) {
            int r=l+gap;
            for (int k=l+1; k<r; k++) {
                dp[l][r]=Math.max(dp[l][r],
                    dp[l][k]+dp[k][r]+arr[l]*arr[k]*arr[r]);
            }
        }
    }
    return dp[0][n+1];

Why padding? It gives every original balloon a left/right boundary. Why return dp[0][n+1]? All original balloons lie strictly between those virtual boundaries.

## LC 1547 — Minimum Cost to Cut a Stick

- Add endpoints 0 and stick length, then sort.
- Let cuts[] include both endpoints; let m=cuts.length.
- State: dp[l][r] = minimum cost to make every cut strictly between cuts[l] and cuts[r].
- Size m×m; adjacent boundaries dp[i][i+1]=0.
- Order: gap increasing; try each cut k between l and r.
- Transition: dp[l][r]=min(dp[l][k]+dp[k][r]+cuts[r]-cuts[l]).
- Return dp[0][m-1].

    int m=cuts.length; // includes 0 and stickLength, already sorted
    int[][] dp=new int[m][m];
    for (int gap=2; gap<m; gap++) {
        for (int l=0; l+gap<m; l++) {
            int r=l+gap;
            dp[l][r]=Integer.MAX_VALUE;
            for (int k=l+1; k<r; k++) {
                dp[l][r]=Math.min(dp[l][r],
                    dp[l][k]+dp[k][r]+cuts[r]-cuts[l]);
            }
        }
    }
    return dp[0][m-1];

All smaller adjacent-boundary states are zero. Since gap>=2 guarantees at least one k, the min state gets assigned.

## LC 664 — Strange Printer

- State: dp[l][r] = minimum turns to print s[l..r].
- Size n×n; initialize dp[i][i]=1.
- Order: l decreasing, r increasing (ensures needed shorter intervals are computed).
- Baseline: print s[r] separately, dp[l][r]=dp[l][r-1]+1.
- If s[k]==s[r], the turn used for s[k] can also print s[r]. A standard recurrence is dp[l][r]=min(dp[l][r], dp[l][k]+dp[k+1][r-1]) for matching k<r, with empty middle interval treated as 0.
- Return dp[0][n-1].

    int[][] dp=new int[n][n];
    for (int l=n-1; l>=0; l--) {
        dp[l][l]=1;
        for (int r=l+1; r<n; r++) {
            dp[l][r]=dp[l][r-1]+1;
            for (int k=l; k<r; k++) {
                if (s.charAt(k)==s.charAt(r)) {
                    int middle=(k+1<=r-1) ? dp[k+1][r-1] : 0;
                    dp[l][r]=Math.min(dp[l][r],dp[l][k]+middle);
                }
            }
        }
    }
    return dp[0][n-1];

## Interval DP checklist

1. What exactly is inside [l,r]?
2. Is k a split point or the last operation?
3. Are boundaries included or excluded?
4. What are trivial intervals?
5. Does the recurrence use k+1 or k on the right?
6. Are dependencies computed first?
7. Is min/max initialization safe?
