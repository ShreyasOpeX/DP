# 05 — Tree DP and DAG DP

## 1. Tree DP

Recognition: answer for a node/subtree can be computed from child-subtree answers.

### Generic template

- State: dfs(node) returns exactly what the parent needs.
- Storage: return a small array/object of states or allocate dp[node][state].
- Initialization: correct null base case.
- Order: postorder DFS, children first.
- Complexity: usually O(n) time and O(height) recursion stack.

    State dfs(TreeNode node) {
        if (node == null) return /* CHANGE: null base */;
        State left=dfs(node.left);
        State right=dfs(node.right);
        return /* CHANGE: combine child states */;
    }

### LC 337 — House Robber III

- Return int[2]: [0] = max amount if node is not robbed; [1] = max amount if robbed.
- Two states per node; no explicit n×2 array needed.
- Null returns {0,0}.
- notRob=max(left[0],left[1])+max(right[0],right[1]).
- rob=node.val+left[0]+right[0].
- Answer max(root[0],root[1]).

    int[] dfs(TreeNode node) {
        if (node==null) return new int[]{0,0};
        int[] left=dfs(node.left), right=dfs(node.right);
        int notRob=Math.max(left[0],left[1])+Math.max(right[0],right[1]);
        int rob=node.val+left[0]+right[0];
        return new int[]{notRob,rob};
    }

### LC 124 — Binary Tree Maximum Path Sum

- dfs(node) returns max gain of a path starting at node and extending to parent; it can use at most one child.
- Global answer can use both children.
- Initialize global answer to Integer.MIN_VALUE for all-negative trees.
- Child gains: max(0,dfs(child)).
- Global candidate: node.val+left+right.
- Return: node.val+max(left,right).

    int ans=Integer.MIN_VALUE;
    int dfs(TreeNode node) {
        if (node==null) return 0;
        int left=Math.max(0,dfs(node.left));
        int right=Math.max(0,dfs(node.right));
        ans=Math.max(ans,node.val+left+right);
        return node.val+Math.max(left,right);
    }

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

    int dfs(int r,int c) {
        if (memo[r][c]!=0) return memo[r][c];
        int best=1;
        for (each valid neighbor nr,nc) {
            if (matrix[nr][nc]>matrix[r][c])
                best=Math.max(best,1+dfs(nr,nc));
        }
        return memo[r][c]=best;
    }

## Tree vs DAG

| | Tree DP | DAG DP |
|---|---|---|
| Dependency | children → parent | predecessor → successor |
| Typical order | DFS postorder | topological order |
| State | dfs(node) / dp[node][state] | dp[node] / dp[node][state] |
| Core operation | combine child states | propagate along edges |
| Examples | LC 337, 124, 1372 | LC 329, 2050 |
