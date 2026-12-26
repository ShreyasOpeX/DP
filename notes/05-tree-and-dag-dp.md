# 05 — Tree DP and DAG DP

## 1. Tree DP

Recognition: answer for a node/subtree can be computed from child-subtree answers.

### Generic template

- State: dfs(node) returns exactly what the parent needs.
- Storage: return a small array/object of states or allocate dp[node][state].
- Initialization: correct null base case.
- Order: postorder DFS, children first.
- Complexity: usually O(n) time and O(height) recursion stack.

**Intuition:** A parent's state depends on its children's summaries. Postorder visits children before combining them, and the return type carries only what the parent needs.

```java
State dfs(TreeNode node) {
    if (node == null) return /* CHANGE: null base */;
    State left=dfs(node.left);
    State right=dfs(node.right);
    return /* CHANGE: combine child states */;
}
```

### LC 337 — House Robber III

- Return int[2]: [0] = max amount if node is not robbed; [1] = max amount if robbed.
- Two states per node; no explicit n×2 array needed.
- Null returns {0,0}.
- notRob=max(left[0],left[1])+max(right[0],right[1]).
- rob=node.val+left[0]+right[0].
- Answer max(root[0],root[1]).

**Intuition:** Choosing a node changes whether its children may be chosen, so one unconditional best answer per subtree loses necessary information. Return both conditional results after recursively computing children.

```java
int[] dfs(TreeNode node) {
    if (node==null) return new int[]{0,0};
    int[] left=dfs(node.left), right=dfs(node.right);
    int notRob=Math.max(left[0],left[1])+Math.max(right[0],right[1]);
    int rob=node.val+left[0]+right[0];
    return new int[]{notRob,rob};
}
```

**Dry run — House Robber III.** Tree root A=3, children B=2 and C=3; B has right child D=3, C has right child E=1. Process D, B, E, C, A in postorder.

| Node | Value | Not robbed | Robbed |
|---|---:|---:|---:|
| D (leaf) | 3 | 0 | 3 |
| B | 2 | 3 | 2 |
| E (leaf) | 1 | 0 | 1 |
| C | 3 | 1 | 3 |
| A (root) | 3 | 6 | 7 |

Answer=max(6,7)=7. Null child states contribute zero.

### LC 124 — Binary Tree Maximum Path Sum

- dfs(node) returns max gain of a path starting at node and extending to parent; it can use at most one child.
- Global answer can use both children.
- Initialize global answer to Integer.MIN_VALUE for all-negative trees.
- Child gains: max(0,dfs(child)).
- Global candidate: node.val+left+right.
- Return: node.val+max(left,right).

**Intuition:** A path returned to a parent can follow only one branch, but a completed path through the current node may use both. Process children first to compute both the extendable gain and the best global candidate.

```java
int ans=Integer.MIN_VALUE;
int dfs(TreeNode node) {
    if (node==null) return 0;
    int left=Math.max(0,dfs(node.left));
    int right=Math.max(0,dfs(node.right));
    ans=Math.max(ans,node.val+left+right);
    return node.val+Math.max(left,right);
}
```

**Dry run — root -10 with children 9 and 20; node 20 has children 15 and 7.**

| Node | Left gain | Right gain | Through node | Return gain |
|---:|---:|---:|---:|---:|
| 9 | 0 | 0 | 9 | 9 |
| 15 | 0 | 0 | 15 | 15 |
| 7 | 0 | 0 | 7 | 7 |
| 20 | 15 | 7 | 42 | 35 |
| -10 | 9 | 35 | 34 | 25 |

Global answer=42 from path 15→20→7.

Key distinction: returned value to parent is not necessarily the global answer.

### LC 1372 — Longest ZigZag Path

Track directional states per node. Let left[node] be longest ZigZag starting at node with first edge left; right[node] similarly starts right. If going left, continue with the right-state of the left child; if going right, continue with the left-state of the right child. LeetCode counts edges, so a leaf has both values 0. Update a global max.

## Tree DP checklist

- What does the child return?
- Does parent need one state or multiple?
- Are states mutually exclusive (rob/not rob, direction)?
- Can global optimum use more branches than a parent-returned path?
- Is null base valid for every state?

## 2. DAG DP

Recognition: directed dependencies with no cycles. Use topological order or DFS + memoization.

### Topological order + DP

- State dp[v] = best answer reaching/completing v (define it precisely).
- Size n, or n×states if needed.
- Initialization depends on objective.
- Order: Kahn's algorithm or any topological order.
- Basic traversal complexity O(V+E).

**Intuition:** The best path ending at v is formed by extending a path ending at a predecessor u. A topological order ensures all incoming transitions finish before v propagates its answer.

```java
int[] dp=new int[n];
Queue<Integer> q=new ArrayDeque<>();
for (int v=0; v<n; v++)
    if (indegree[v]==0) q.offer(v);

while (!q.isEmpty()) {
    int u=q.poll();
    for (int v : graph[u]) {
        dp[v]=Math.max(dp[v],dp[u]+1); // CHANGE: objective/contribution
        if (--indegree[v]==0) q.offer(v);
    }
}
```

**Dry run — edges A→B, A→C, B→D, C→D.** Count longest path length in edges, allowing any node as a start. Queue order A,B,C,D (indegrees initially 0,1,1,2).

| Processed through | dp[A] | dp[B] | dp[C] | dp[D] |
|---|---:|---:|---:|---:|
| Initial | 0 | 0 | 0 | 0 |
| A | 0 | 1 | 1 | 0 |
| B | 0 | 1 | 1 | 2 |
| C | 0 | 1 | 1 | 2 |
| D | 0 | 1 | 1 | 2 |

D cannot propagate until both predecessors have been processed. Answer=2 edges.

### Objective-specific initialization and transition

- Longest path in edges: dp starts at 0; dp[v]=max(dp[v],dp[u]+1).
- Longest path in nodes: initialize base/source nodes to 1 or define dp consistently to include current node.
- Shortest path in DAG: initialize INF, source=0; relax min(dp[v],dp[u]+weight); skip unreachable u before adding.
- Count paths: dp[source]=1, others 0; dp[v]+=dp[u].
- Earliest completion with prerequisites: dp[v]=duration[v]; dp[v]=max(dp[v],dp[u]+duration[v]).

### LC 2050 — Parallel Courses III

- Edge u→v means u is prerequisite of v.
- State dp[v] = earliest completion time for course v.
- Size n; initialize dp[v]=time[v].
- Transition dp[v]=max(dp[v],dp[u]+time[v]).
- Topological processing; answer max(dp).

### LC 329 — Longest Increasing Path in a Matrix

Implicit DAG:
- Each cell is a node; edge goes from cell to strictly larger neighbor.
- Strict increase prevents cycles.
- State memo[r][c] = longest increasing path starting at cell.
- Size m×n; initialize 0 meaning not computed.
- Transition baseline 1; consider 1+dfs(larger neighbor).
- Answer maximum dfs(r,c) over all cells.

**Intuition:** A strictly increasing move cannot lead back to a previously visited value, so the implicit graph is acyclic. DFS discovers the required larger-neighbor states first, and memoization avoids computing a cell repeatedly.

```java
int dfs(int r,int c) {
    if (memo[r][c]!=0) return memo[r][c];
    int best=1;
    for (each valid neighbor nr,nc) {
        if (matrix[nr][nc]>matrix[r][c])
            best=Math.max(best,1+dfs(nr,nc));
    }
    return memo[r][c]=best;
}
```

**Dry run — matrix [[1,2],[4,3]].** A longest path is 1→2→3→4. The cell with value 4 has no larger neighbor and starts with length 1.

| State row / col | 0 | 1 |
|---|---:|---:|
| 0 (values 1,2) | 4 | 3 |
| 1 (values 4,3) | 1 | 2 |

This is the filled memo table for longest paths starting at each cell; answer=4.

## Tree vs DAG

| | Tree DP | DAG DP |
|---|---|---|
| Dependency | children → parent | predecessor → successor |
| Typical order | DFS postorder | topological order |
| State | dfs(node) / dp[node][state] | dp[node] / dp[node][state] |
| Core operation | combine child states | propagate along edges |
| Examples | LC 337, 124, 1372 | LC 329, 2050 |
