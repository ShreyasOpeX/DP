# 06 — LeetCode Problem Index

Consolidated list of problems mentioned during DP preparation. Grouped by pattern; duplicates are listed once where practical.

## 1D / Linear DP

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 70 | Climbing Stairs | https://leetcode.com/problems/climbing-stairs/ | Core |
| 1137 | N-th Tribonacci Number | https://leetcode.com/problems/n-th-tribonacci-number/ | Extra |
| 746 | Min Cost Climbing Stairs | https://leetcode.com/problems/min-cost-climbing-stairs/ | Core |
| 198 | House Robber | https://leetcode.com/problems/house-robber/ | Core |
| 213 | House Robber II | https://leetcode.com/problems/house-robber-ii/ | Variant |
| 740 | Delete and Earn | https://leetcode.com/problems/delete-and-earn/ | Variant |
| 91 | Decode Ways | https://leetcode.com/problems/decode-ways/ | Variant |
| 139 | Word Break | https://leetcode.com/problems/word-break/ | Variant |
| 55 | Jump Game | https://leetcode.com/problems/jump-game/ | Extra; greedy often better |
| 53 | Maximum Subarray | https://leetcode.com/problems/maximum-subarray/ | Extra |
| 152 | Maximum Product Subarray | https://leetcode.com/problems/maximum-product-subarray/ | Extra |
| 121 | Best Time to Buy and Sell Stock | https://leetcode.com/problems/best-time-to-buy-and-sell-stock/ | Also Stock DP |

## Grid / 2D DP

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 62 | Unique Paths | https://leetcode.com/problems/unique-paths/ | Core |
| 63 | Unique Paths II | https://leetcode.com/problems/unique-paths-ii/ | Core |
| 64 | Minimum Path Sum | https://leetcode.com/problems/minimum-path-sum/ | Core |

## Knapsack / Subset / Coin

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 416 | Partition Equal Subset Sum | https://leetcode.com/problems/partition-equal-subset-sum/ | Core |
| 494 | Target Sum | https://leetcode.com/problems/target-sum/ | Variant |
| 474 | Ones and Zeroes | https://leetcode.com/problems/ones-and-zeroes/ | Variant |
| 1049 | Last Stone Weight II | https://leetcode.com/problems/last-stone-weight-ii/ | Variant |
| 698 | Partition to K Equal Sum Subsets | https://leetcode.com/problems/partition-to-k-equal-sum-subsets/ | Extra/advanced |
| 322 | Coin Change | https://leetcode.com/problems/coin-change/ | Core |
| 518 | Coin Change II | https://leetcode.com/problems/coin-change-ii/ | Core |
| 377 | Combination Sum IV | https://leetcode.com/problems/combination-sum-iv/ | Variant |

## LCS / Edit Distance

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 1143 | Longest Common Subsequence | https://leetcode.com/problems/longest-common-subsequence/ | Core |
| 1035 | Uncrossed Lines | https://leetcode.com/problems/uncrossed-lines/ | Variant |
| 583 | Delete Operation for Two Strings | https://leetcode.com/problems/delete-operation-for-two-strings/ | Variant |
| 72 | Edit Distance | https://leetcode.com/problems/edit-distance/ | Core |

## LIS / Palindrome

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 300 | Longest Increasing Subsequence | https://leetcode.com/problems/longest-increasing-subsequence/ | Core |
| 673 | Number of Longest Increasing Subsequence | https://leetcode.com/problems/number-of-longest-increasing-subsequence/ | Variant |
| 354 | Russian Doll Envelopes | https://leetcode.com/problems/russian-doll-envelopes/ | Variant |
| 516 | Longest Palindromic Subsequence | https://leetcode.com/problems/longest-palindromic-subsequence/ | Core |
| 5 | Longest Palindromic Substring | https://leetcode.com/problems/longest-palindromic-substring/ | Variant |
| 647 | Palindromic Substrings | https://leetcode.com/problems/palindromic-substrings/ | Variant |

## Interval DP

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 312 | Burst Balloons | https://leetcode.com/problems/burst-balloons/ | Core |
| 1547 | Minimum Cost to Cut a Stick | https://leetcode.com/problems/minimum-cost-to-cut-a-stick/ | Core |
| 664 | Strange Printer | https://leetcode.com/problems/strange-printer/ | Variant |

## Stock / State Machine

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 121 | Best Time to Buy and Sell Stock | https://leetcode.com/problems/best-time-to-buy-and-sell-stock/ | Core |
| 122 | Best Time to Buy and Sell Stock II | https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/ | Core |
| 309 | Best Time to Buy and Sell Stock with Cooldown | https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/ | Core |
| 714 | Best Time to Buy and Sell Stock with Transaction Fee | https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-transaction-fee/ | Variant |
| 123 | Best Time to Buy and Sell Stock III | https://leetcode.com/problems/best-time-to-buy-and-sell-stock-iii/ | Core |

## Tree DP

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 337 | House Robber III | https://leetcode.com/problems/house-robber-iii/ | Core |
| 124 | Binary Tree Maximum Path Sum | https://leetcode.com/problems/binary-tree-maximum-path-sum/ | Core |
| 1372 | Longest ZigZag Path in a Binary Tree | https://leetcode.com/problems/longest-zigzag-path-in-a-binary-tree/ | Variant |

## DAG DP

| LC | Problem | Link | Priority |
|---:|---|---|---|
| 329 | Longest Increasing Path in a Matrix | https://leetcode.com/problems/longest-increasing-path-in-a-matrix/ | Core |
| 2050 | Parallel Courses III | https://leetcode.com/problems/parallel-courses-iii/ | Core |

## Suggested revision tiers

### Tier 1 — Rebuild from scratch
70, 198, 62, 64, 416, 322, 1143, 72, 300, 516, 312, 122, 309, 337, 329.

### Tier 2 — Recognize variants
746, 213, 740, 91, 63, 494, 1049, 518, 377, 583, 673, 354, 5, 647, 1547, 664, 714, 123, 124, 1372, 2050.

### Tier 3 — Extra pattern breadth
1137, 55, 53, 152, 139, 474, 698, 1035.

## Recommended revision order

Linear → Grid → Knapsack → Subset → Coin → LCS → Edit Distance → LIS → Palindrome → Interval → Stock/State Machine → Tree → DAG.

For each problem: identify pattern and state, write size and initialization, derive recurrence, then check order and final answer.
