# 02 — LCS, Edit Distance, LIS, Palindrome DP

## 1. LCS / Two-String DP

- State: dp[i][j] = LCS length of first i characters of s1 and first j of s2.
- Size: (n+1)×(m+1).
- Initialization: row 0 and column 0 are zero (LCS with an empty string).
- Order: i=1..n, j=1..m; return dp[n][m].

**Intuition:** Use two prefix lengths because a match/skip decision consumes characters from one or both strings. Filling increasing prefixes makes the top, left and diagonal subproblems available.

```java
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
```

**Dry run — s1="abc", s2="ac".** Rows are prefixes of s1; columns are prefixes of s2.

| s1 / s2 | empty | a | ac |
|---|---:|---:|---:|
| empty | 0 | 0 | 0 |
| a | 0 | 1 | 1 |
| ab | 0 | 1 | 1 |
| abc | 0 | 1 | 2 |

Matching c adds 1 to the diagonal. LCS length=2. LC 583 then needs 3+2-2×2=1 deletion.

Problems:
- LC 1143 — Longest Common Subsequence.
- LC 1035 — Uncrossed Lines (LCS on integer arrays).
- LC 583 — Delete Operation for Two Strings: answer = n + m - 2*LCS(s1,s2).

Important: LC 583 can be solved with LCS. Keep the LCS recurrence unchanged, then count characters outside it. A separate direct deletion DP is also valid if the state and base cases are defined for deletion count.

## 2. LC 72 — Edit Distance

- State: dp[i][j] = minimum operations to transform first i chars of word1 into first j of word2.
- Size: (n+1)×(m+1).
- Initialization: dp[i][0]=i (delete all chars); dp[0][j]=j (insert all chars).
- Order: prefix lengths increasing; return dp[n][m].

**Intuition:** The prefix sizes describe exactly what remains to be transformed. Insert, delete and replace consume a target character, a source character, or both, respectively, so smaller prefixes must be filled first.

```java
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
```

**Dry run — word1="ab", word2="ac".**

| word1 / word2 | empty | a | ac |
|---|---:|---:|---:|
| empty | 0 | 1 | 2 |
| a | 1 | 0 | 1 |
| ab | 2 | 1 | 1 |

The final value 1 represents replacing b with c.

What changes: allowed operations and their costs. Standard Edit Distance has insert/delete/replace at cost 1 each. Deletion-only variants may be better handled through LCS.

## 3. LIS / Subsequence DP

- State: dp[i] = longest valid subsequence ending at index i.
- Size n; initialize all dp[i]=1 because each element alone is a subsequence.
- Order: i increasing, scan all j<i.
- Return max(dp), not necessarily dp[n-1].

**Intuition:** To extend a subsequence with nums[i], its last element must be some valid nums[j] with j<i. Retaining the best length ending at each j is enough; scanning indices left to right makes all predecessors available.

```java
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
```

**Dry run — nums=[3,1,2,5,4].**

| Index | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Value | 3 | 1 | 2 | 5 | 4 |
| LIS ending here | 1 | 1 | 2 | 3 | 3 |

At 5, a valid predecessor is 2 (length 2), yielding length 3. Answer=max(dp)=3.

For strict LIS, condition is nums[j] < nums[i].

- LC 300 — Longest Increasing Subsequence: O(n²) template; O(n log n) binary-search optimization exists.
- LC 673 — Number of Longest Increasing Subsequence: track length[i] and count[i], initialize both to 1.
- LC 354 — Russian Doll Envelopes: sort widths ascending and equal-width heights descending, then run strict LIS on heights.

What changes: validity condition, count vs length, sorting, and final aggregation.

## 4. Palindrome DP

### A. LC 516 — Longest Palindromic Subsequence

- State dp[l][r] = LPS length in s[l..r].
- Size n×n; initialize dp[i][i]=1.
- Order: interval length increasing.
- Return dp[0][n-1].

**Intuition:** Within a substring, matching endpoints may both join the best inner subsequence; mismatches require dropping an endpoint. Every dependency has a smaller interval, so compute by increasing length.

```java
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
```

**Dry run — s="bbab".** Dashes are unused lower-triangle cells; empty intervals have length 0.

| l / r | 0 (b) | 1 (b) | 2 (a) | 3 (b) |
|---|---:|---:|---:|---:|
| 0 (b) | 1 | 2 | 2 | 3 |
| 1 (b) | — | 1 | 1 | 3 |
| 2 (a) | — | — | 1 | 1 |
| 3 (b) | — | — | — | 1 |

For [0,3], matching b endpoints give 2+dp[1][2]=3.

### B. LC 647 — Palindromic Substrings / LC 5 — Longest Palindromic Substring

- State dp[l][r] = whether s[l..r] is a palindrome.
- Size boolean[n][n]; initialize false, diagonal true.
- Order: interval length increasing.
- Endpoints must match; length <=2 is enough, otherwise inner interval must be true.

**Intuition:** For a substring, every character between the endpoints must remain contiguous; it is not enough to find a palindromic subsequence. Shorter intervals determine whether the inner substring is valid.

```java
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
```

**Dry run — s="aba".** T=true, F=false; dashes are unused cells.

| l / r | 0 (a) | 1 (b) | 2 (a) |
|---|---|---|---|
| 0 (a) | T | F | T |
| 1 (b) | — | T | F |
| 2 (a) | — | — | T |

LC 647 returns 4 (three single characters and aba); LC 5 returns "aba" (length 3).

LC 647 returns count. LC 5 returns longest length or substring; track start/end indices if returning the substring.

## Comparison

| Pattern | State | Size | Initialization | Order |
|---|---|---|---|---|
| LCS | prefix pair | (n+1)×(m+1) | row/column zero | row-major |
| Edit Distance | min operations on prefixes | (n+1)×(m+1) | first row/column = index | row-major |
| LIS | subsequence ending at i | n | all 1 | i increasing |
| LPS | best subsequence in [l,r] | n×n | diagonal 1 | short to long |
| Palindrome substring | substring validity | n×n boolean | diagonal true | short to long |
