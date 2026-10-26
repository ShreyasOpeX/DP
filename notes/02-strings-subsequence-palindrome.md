# 02 — LCS, Edit Distance, LIS, Palindrome DP

## 1. LCS / Two-String DP

- State: dp[i][j] = LCS length of first i characters of s1 and first j of s2.
- Size: (n+1)×(m+1).
- Initialization: row 0 and column 0 are zero (LCS with an empty string).
- Order: i=1..n, j=1..m; return dp[n][m].

    int[][] dp = new int[n+1][m+1];
    for (int i=1; i<=n; i++) {
        for (int j=1; j<=m; j++) {
            if (s1.charAt(i-1)==s2.charAt(j-1))
                dp[i][j]=1+dp[i-1][j-1]; // CHANGE: match
            else
                dp[i][j]=Math.max(dp[i-1][j],dp[i][j-1]); // mismatch
        }
    }
    return dp[n][m];

Problems:
- LC 1143 — Longest Common Subsequence.
- LC 1035 — Uncrossed Lines (LCS on integer arrays).
- LC 583 — Delete Operation for Two Strings: answer = n + m - 2*LCS(s1,s2).

Important: LC 583 is LCS-derived; don't replace the LCS recurrence with a deletion-cost recurrence. Compute LCS and then count characters outside it.

## 2. LC 72 — Edit Distance

- State: dp[i][j] = minimum operations to transform first i chars of word1 into first j of word2.
- Size: (n+1)×(m+1).
- Initialization: dp[i][0]=i (delete all chars); dp[0][j]=j (insert all chars).
- Order: prefix lengths increasing; return dp[n][m].

    int[][] dp = new int[n+1][m+1];
    for (int i=0; i<=n; i++) dp[i][0]=i;
    for (int j=0; j<=m; j++) dp[0][j]=j;

    for (int i=1; i<=n; i++) {
        for (int j=1; j<=m; j++) {
            if (word1.charAt(i-1)==word2.charAt(j-1)) {
                dp[i][j]=dp[i-1][j-1];
            } else {
                int insert=dp[i][j-1];      // left
                int delete=dp[i-1][j];      // top
                int replace=dp[i-1][j-1];   // diagonal
                dp[i][j]=1+Math.min(insert,Math.min(delete,replace));
            }
        }
    }
    return dp[n][m];

What changes: allowed operations and their costs. Standard Edit Distance has insert/delete/replace at cost 1 each. Deletion-only variants may be better handled through LCS.

## 3. LIS / Subsequence DP

- State: dp[i] = longest valid subsequence ending at index i.
- Size n; initialize all dp[i]=1 because each element alone is a subsequence.
- Order: i increasing, scan all j<i.
- Return max(dp), not necessarily dp[n-1].

    int[] dp=new int[n];
    Arrays.fill(dp,1);
    int ans=1;
    for (int i=0; i<n; i++) {
        for (int j=0; j<i; j++) {
            if (/* CHANGE: is j valid before i? */) {
                dp[i]=Math.max(dp[i],dp[j]+1);
            }
        }
        ans=Math.max(ans,dp[i]);
    }
    return ans;

For strict LIS, condition is nums[j] < nums[i].

- LC 300 — Longest Increasing Subsequence: O(n²) template; O(n log n) binary-search optimization exists.
- LC 673 — Number of Longest Increasing Subsequence: track length[i] and count[i], initialize both to 1.
- LC 354 — Russian Doll Envelopes: sort carefully, then reduce to LIS on widths; equal widths need height descending.

What changes: validity condition, count vs length, sorting, and final aggregation.

## 4. Palindrome DP

### A. LC 516 — Longest Palindromic Subsequence

- State dp[l][r] = LPS length in s[l..r].
- Size n×n; initialize dp[i][i]=1.
- Order: interval length increasing.
- Return dp[0][n-1].

    int[][] dp=new int[n][n];
    for (int i=0; i<n; i++) dp[i][i]=1;
    for (int len=2; len<=n; len++) {
        for (int l=0; l+len-1<n; l++) {
            int r=l+len-1;
            if (s.charAt(l)==s.charAt(r)) {
                dp[l][r]=2+(len==2 ? 0 : dp[l+1][r-1]);
            } else {
                dp[l][r]=Math.max(dp[l+1][r],dp[l][r-1]);
            }
        }
    }
    return dp[0][n-1];

### B. LC 647 — Palindromic Substrings / LC 5 — Longest Palindromic Substring

- State dp[l][r] = whether s[l..r] is a palindrome.
- Size boolean[n][n]; initialize false, diagonal true.
- Order: interval length increasing.
- Endpoints must match; length <=2 is enough, otherwise inner interval must be true.

    boolean[][] dp=new boolean[n][n];
    int count=0, longest=0;
    for (int len=1; len<=n; len++) {
        for (int l=0; l+len-1<n; l++) {
            int r=l+len-1;
            if (s.charAt(l)==s.charAt(r) &&
                (len<=2 || dp[l+1][r-1])) {
                dp[l][r]=true;
                count++;                         // LC 647
                longest=Math.max(longest,len);   // LC 5
            }
        }
    }

LC 647 returns count. LC 5 returns longest length or substring; track start/end indices if returning the substring.

## Comparison

| Pattern | State | Size | Initialization | Order |
|---|---|---|---|---|
| LCS | prefix pair | (n+1)×(m+1) | row/column zero | row-major |
| Edit Distance | min operations on prefixes | (n+1)×(m+1) | first row/column = index | row-major |
| LIS | subsequence ending at i | n | all 1 | i increasing |
| LPS | best subsequence in [l,r] | n×n | diagonal 1 | short to long |
| Palindrome substring | substring validity | n×n boolean | diagonal true | short to long |
