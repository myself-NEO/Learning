# Learn Dynamic Programming in Java

> Here’s the interview-focused DP guide beyond the basics, with Java patterns you should be able to write from memory.

# Dynamic Programming: Complete Interview Guide (Java)

Dynamic Programming (DP) is for problems with:

1. **Overlapping subproblems** — the same smaller problem appears repeatedly.
2. **Optimal substructure** — an optimal answer can be built from optimal answers to smaller states.

The real skill is not memorizing solutions—it is designing the **state**, the **transition**, and the **evaluation order**.

---

## 1. The DP design framework

For nearly every DP problem, answer these questions in order:

1. **What changes between subproblems?**
   These changing values become your state variables.

2. **What does `dp[state]` mean?**
   Define it in one exact sentence.

3. **What choices can I make from this state?**
   These form transitions.

4. **What are the base cases?**

5. **In what order can I compute states?**
   This is essential for bottom-up DP.

6. **What is the final answer state?**

7. **Can I reduce memory?**
   Often from 2D → 1D, but only after the normal solution is correct.

A useful template:

```java
// 1. Define:
// dp[...] = ...

// 2. Base cases:
// dp[...] = ...

// 3. Transition:
// dp[current] = best / sum / boolean combination of previous states

// 4. Return:
// dp[target state]
```

---

## 2. Top-down vs bottom-up

### Top-down: recursion + memoization

Write the natural recurrence, cache each computed state.

```java
int solve(int n, int[] memo) {
    if (n <= 1) return n;

    if (memo[n] != -1) return memo[n];

    return memo[n] = solve(n - 1, memo) + solve(n - 2, memo);
}
```

**Use it when:**

- The recurrence is easy to express recursively.
- Not all states are reachable.
- You want fast implementation in interviews.

**Watch out for:**

- Java stack overflow for deep recursion.
- Sentinel-value bugs (`-1` cannot be used if `-1` is a valid answer).
- Extra recursive overhead.

### Bottom-up: tabulation

Compute smaller states before larger ones.

```java
int fib(int n) {
    if (n <= 1) return n;

    int[] dp = new int[n + 1];
    dp[0] = 0;
    dp[1] = 1;

    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

**Use it when:**

- The ordering is clear.
- Recursion depth is risky.
- You need tighter performance and memory control.

---

## 3. The most important concept: state design

A DP state needs enough information to make all future decisions independently.

For example, in 0/1 Knapsack:

```text
dp[i][capacity] = maximum value using items from i onward
                  with remaining capacity = capacity
```

State should include only information that affects the future.

Bad state:

```text
dp[i][capacity][currentValue]
```

`currentValue` is unnecessary because it can be accumulated through the recurrence.

A good test:

> If two paths arrive at the same state, can they share the same answer for the rest of the problem?

If yes, it is likely a valid DP state.

---

## 4. Core DP patterns

## A. Linear / 1D DP

Typical state: `dp[i]` describes the answer up to index `i`.

### Climbing Stairs

```java
public int climbStairs(int n) {
    if (n <= 2) return n;

    int prev2 = 1;
    int prev1 = 2;

    for (int i = 3; i <= n; i++) {
        int current = prev1 + prev2;
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

Pattern:

```text
dp[i] = dp[i - 1] + dp[i - 2]
```

### House Robber

```java
public int rob(int[] nums) {
    int prev2 = 0; // best answer through i - 2
    int prev1 = 0; // best answer through i - 1

    for (int money : nums) {
        int current = Math.max(prev1, prev2 + money);
        prev2 = prev1;
        prev1 = current;
    }

    return prev1;
}
```

Pattern:

```text
dp[i] = max(dp[i - 1], dp[i - 2] + nums[i])
```

Key lesson: at every position, decide whether to take it or skip it.

---

## B. Grid DP

Typical state:

```text
dp[row][col] = answer for reaching or starting at this cell
```

### Unique Paths

```java
public int uniquePaths(int m, int n) {
    int[] dp = new int[n];
    Arrays.fill(dp, 1);

    for (int row = 1; row < m; row++) {
        for (int col = 1; col < n; col++) {
            dp[col] = dp[col] + dp[col - 1];
        }
    }

    return dp[n - 1];
}
```

Transition:

```text
dp[r][c] = dp[r - 1][c] + dp[r][c - 1]
```

### Minimum Path Sum

```java
public int minPathSum(int[][] grid) {
    int rows = grid.length;
    int cols = grid[0].length;
    int[] dp = new int[cols];

    dp[0] = grid[0][0];

    for (int col = 1; col < cols; col++) {
        dp[col] = dp[col - 1] + grid[0][col];
    }

    for (int row = 1; row < rows; row++) {
        dp[0] += grid[row][0];

        for (int col = 1; col < cols; col++) {
            dp[col] = grid[row][col] + Math.min(dp[col], dp[col - 1]);
        }
    }

    return dp[cols - 1];
}
```

When using 1D compression:

- `dp[col]` is the value from the **previous row** before update.
- `dp[col - 1]` is the value from the **current row** after update.

---

## C. Knapsack family

This is one of the most important interview categories.

### 0/1 Knapsack

Each item may be used **once**.

```text
dp[i][capacity] = maximum value using first i items
```

Transition:

```text
skip = dp[i - 1][capacity]
take = value[i] + dp[i - 1][capacity - weight[i]]
dp[i][capacity] = max(skip, take)
```

Memory-optimized implementation:

```java
public int knapsack(int[] weights, int[] values, int capacity) {
    int[] dp = new int[capacity + 1];

    for (int i = 0; i < weights.length; i++) {
        for (int cap = capacity; cap >= weights[i]; cap--) {
            dp[cap] = Math.max(dp[cap], values[i] + dp[cap - weights[i]]);
        }
    }

    return dp[capacity];
}
```

### Unbounded Knapsack / Coin Change

Each item can be used **unlimited times**.

```java
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1);
    dp[0] = 0;

    for (int coin : coins) {
        for (int sum = coin; sum <= amount; sum++) {
            dp[sum] = Math.min(dp[sum], dp[sum - coin] + 1);
        }
    }

    return dp[amount] == amount + 1 ? -1 : dp[amount];
}
```

### The loop-direction rule

This is an extremely common interview trap.

| Problem | Item usable | Capacity loop |
|---|---:|---|
| 0/1 Knapsack / Partition Equal Subset Sum | Once | Backward |
| Unbounded Knapsack / Coin Change | Unlimited | Forward |

Why?

- **Backward loop** prevents reusing the current item.
- **Forward loop** permits reuse of the current item.

### Coin Change: minimum coins vs number of combinations

Minimum coins:

```text
dp[sum] = min(dp[sum], dp[sum - coin] + 1)
```

Number of combinations:

```java
public int change(int amount, int[] coins) {
    int[] dp = new int[amount + 1];
    dp[0] = 1;

    for (int coin : coins) {
        for (int sum = coin; sum <= amount; sum++) {
            dp[sum] += dp[sum - coin];
        }
    }

    return dp[amount];
}
```

If you iterate `sum` outside and coins inside, you count **permutations** rather than combinations.

---

## D. Subsequence DP

Typical state:

```text
dp[i] = best answer ending at i
```

### Longest Increasing Subsequence — O(n²)

```java
public int lengthOfLIS(int[] nums) {
    int n = nums.length;
    int[] dp = new int[n];
    Arrays.fill(dp, 1);

    int answer = 1;

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < i; j++) {
            if (nums[j] < nums[i]) {
                dp[i] = Math.max(dp[i], dp[j] + 1);
            }
        }
        answer = Math.max(answer, dp[i]);
    }

    return answer;
}
```

Meaning:

```text
dp[i] = length of the longest increasing subsequence ending at i
```

For the optimized `O(n log n)` LIS version, learn the binary-search method too—but understand the DP version first.

### Maximum Product Subarray

Keep both maximum and minimum ending at each position because multiplying by a negative number swaps them.

```java
public int maxProduct(int[] nums) {
    int maxEnding = nums[0];
    int minEnding = nums[0];
    int answer = nums[0];

    for (int i = 1; i < nums.length; i++) {
        int value = nums[i];

        if (value < 0) {
            int temp = maxEnding;
            maxEnding = minEnding;
            minEnding = temp;
        }

        maxEnding = Math.max(value, maxEnding * value);
        minEnding = Math.min(value, minEnding * value);
        answer = Math.max(answer, maxEnding);
    }

    return answer;
}
```

---

## E. String DP

Typical state:

```text
dp[i][j] = answer involving prefixes or suffixes of two strings
```

Be precise about whether `i` and `j` mean:

- index positions, or
- prefix lengths.

Using prefix lengths often makes base cases simpler.

### Longest Common Subsequence

```java
public int longestCommonSubsequence(String text1, String text2) {
    int m = text1.length();
    int n = text2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                dp[i][j] = 1 + dp[i - 1][j - 1];
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }

    return dp[m][n];
}
```

Meaning:

```text
dp[i][j] = LCS length between first i characters of text1
           and first j characters of text2
```

### Edit Distance

```java
public int minDistance(String word1, String word2) {
    int m = word1.length();
    int n = word2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 0; i <= m; i++) dp[i][0] = i;
    for (int j = 0; j <= n; j++) dp[0][j] = j;

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1];
            } else {
                int replace = dp[i - 1][j - 1];
                int delete = dp[i - 1][j];
                int insert = dp[i][j - 1];

                dp[i][j] = 1 + Math.min(replace, Math.min(delete, insert));
            }
        }
    }

    return dp[m][n];
}
```

### Longest Palindromic Subsequence

```text
dp[left][right] = LPS length inside substring [left, right]
```

```java
public int longestPalindromeSubseq(String s) {
    int n = s.length();
    int[][] dp = new int[n][n];

    for (int left = n - 1; left >= 0; left--) {
        dp[left][left] = 1;

        for (int right = left + 1; right < n; right++) {
            if (s.charAt(left) == s.charAt(right)) {
                dp[left][right] = 2 + dp[left + 1][right - 1];
            } else {
                dp[left][right] = Math.max(dp[left + 1][right], dp[left][right - 1]);
            }
        }
    }

    return dp[0][n - 1];
}
```

The iteration order matters: `dp[left + 1][right]` must be computed before `dp[left][right]`.

---

## F. Interval DP

State:

```text
dp[left][right] = best answer for the subarray/subsequence from left to right
```

Typical strategy: iterate by interval length.

### Matrix Chain Multiplication pattern

```text
dp[left][right] = best result for interval [left, right]
dp[left][right] = min over all split points k:
                  dp[left][k] + dp[k + 1][right] + mergeCost
```

### Burst Balloons

This is a classic “choose the last action” problem.

```java
public int maxCoins(int[] nums) {
    int n = nums.length;
    int[] values = new int[n + 2];
    values[0] = 1;
    values[n + 1] = 1;

    for (int i = 0; i < n; i++) {
        values[i + 1] = nums[i];
    }

    int[][] dp = new int[n + 2][n + 2];

    for (int length = 2; length <= n + 1; length++) {
        for (int left = 0; left + length <= n + 1; left++) {
            int right = left + length;

            for (int last = left + 1; last < right; last++) {
                dp[left][right] = Math.max(
                    dp[left][right],
                    values[left] * values[last] * values[right]
                        + dp[left][last]
                        + dp[last][right]
                );
            }
        }
    }

    return dp[0][n + 1];
}
```

Important insight: instead of choosing which balloon to burst **first**, choose which one bursts **last** in an interval.

---

## G. Partition DP

You split an array/string into valid parts.

Typical state:

```text
dp[i] = best answer for prefix ending at i
```

### Palindrome Partitioning II

```text
dp[i] = minimum cuts needed for s[0...i-1]
```

Usually requires precomputing whether every substring is a palindrome.

General idea:

```text
dp[i] = min(dp[j] + 1), where s[j...i-1] is valid
```

Common applications:

- Word Break
- Palindrome Partitioning
- Partition Array for Maximum Sum
- Decode Ways
- Minimum Cost Tree From Leaf Values

---

## H. DP on trees

Tree DP commonly uses a DFS that returns an answer for a subtree.

### House Robber III

For every node, compute:

```text
[robThisNode, skipThisNode]
```

```java
class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode(int val) {
        this.val = val;
    }
}

public int rob(TreeNode root) {
    int[] result = dfs(root);
    return Math.max(result[0], result[1]);
}

private int[] dfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};

    int[] left = dfs(node.left);
    int[] right = dfs(node.right);

    int robThis = node.val + left[1] + right[1];
    int skipThis = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);

    return new int[]{robThis, skipThis};
}
```

The key tree-DP question is:

> What information must each subtree return to its parent?

---

## I. Bitmask DP

Use when `n` is small—usually `n <= 20`—but the problem involves subsets.

State:

```text
dp[mask] = best answer for the set of elements represented by mask
```

A bit at position `i` is set when item `i` is selected.

Typical complexity:

```text
O(2^n × n)
```

Common problems:

- Traveling Salesperson Problem
- Minimum-cost assignment
- Partitioning into subsets
- Small graph traversal with visited sets

For TSP:

```text
dp[mask][last] = minimum cost to visit cities in mask and end at last
```

---

## J. Digit DP

Use when counting numbers in a range subject to conditions on digits.

State often includes:

```text
(position, tight, started, extraConstraint)
```

Examples:

- Count numbers with no repeated digits.
- Count numbers whose digit sum is divisible by `k`.
- Count numbers without forbidden adjacent digits.

It is advanced but valuable for competitive programming and harder interviews.

---

## K. DP on graphs

DP works directly on a graph when dependencies are acyclic—especially a DAG.

### Longest Path in a DAG

1. Topologically sort nodes.
2. Process nodes in topological order.
3. Relax DP values along edges.

```text
dp[node] = best answer ending at node
```

For general graphs with cycles, plain DP is usually not enough unless your state includes something that eliminates cycles, such as a visited bitmask.

---

# 5. Recognizing DP problems

Strong signs that DP may apply:

- “Maximum/minimum number of…”
- “How many ways…”
- “Can I form/reach/partition…”
- “Choose or skip…”
- “At each index/cell…”
- Constraints indicate brute force is too slow.
- A recursive solution repeats the same arguments.
- The problem asks for a best result among many choices.

Common DP output types:

| Asked for | DP operation |
|---|---|
| Number of ways | Sum states |
| Minimum cost | `Math.min(...)` |
| Maximum profit/value | `Math.max(...)` |
| Feasibility | Boolean OR |
| Exact reconstruction | Store parent/choice information |

---

# 6. Reconstructing the actual answer

Sometimes you need the chosen items, path, or sequence—not only its score.

For 2D DP, walk backward from the final state:

- Compare neighboring states.
- If a transition changed the value, record that choice.
- Move to the predecessor state.

For LCS, if characters match, include the character and move diagonally. Otherwise move toward the neighbor with the greater DP value.

For 1D DP, store a `parent[]` / `choice[]` array if reconstruction is required.

---

# 7. Memory optimization

You can optimize a 2D DP to 1D only if each cell depends on:

- the current row’s earlier values, and/or
- the previous row’s values.

Examples:

- Unique Paths: `O(mn)` → `O(n)`
- LCS: `O(mn)` → `O(n)`
- Knapsack: `O(n * capacity)` → `O(capacity)`

Do not optimize memory too early. First get the state and transition correct.

---

# 8. Important interview questions to master

## Foundation

- Climbing Stairs
- Min Cost Climbing Stairs
- House Robber
- House Robber II
- Decode Ways
- Maximum Product Subarray
- Word Break

## Grid

- Unique Paths
- Unique Paths II
- Minimum Path Sum
- Triangle
- Dungeon Game
- Maximal Square

## Knapsack / subset

- 0/1 Knapsack
- Partition Equal Subset Sum
- Target Sum
- Coin Change
- Coin Change II
- Unbounded Knapsack
- Rod Cutting
- Ones and Zeroes

## Subsequences / strings

- Longest Increasing Subsequence
- Longest Common Subsequence
- Edit Distance
- Longest Palindromic Subsequence
- Longest Palindromic Substring
- Distinct Subsequences
- Interleaving String
- Regular Expression Matching
- Wildcard Matching

## Interval / partitions

- Burst Balloons
- Matrix Chain Multiplication
- Palindrome Partitioning II
- Partition Array for Maximum Sum
- Minimum Cost to Cut a Stick
- Strange Game / optimal-play interval problems

## Advanced

- House Robber III
- Best Time to Buy and Sell Stock I–IV / cooldown / transaction fee
- Longest Path in DAG
- Traveling Salesperson with bitmask DP
- Digit DP
- DP with monotonic deque / convex hull trick (competitive programming)

---

# 9. The stock-buying DP family

Very common in interviews because it tests state modeling.

For one transaction:

```text
bestProfitToday = max(bestProfitYesterday, priceToday - minPriceSoFar)
```

For unlimited transactions:

```text
hold = maximum profit while holding a stock
cash = maximum profit while not holding one
```

```java
public int maxProfit(int[] prices) {
    int hold = -prices[0];
    int cash = 0;

    for (int i = 1; i < prices.length; i++) {
        int previousCash = cash;

        cash = Math.max(cash, hold + prices[i]);
        hold = Math.max(hold, previousCash - prices[i]);
    }

    return cash;
}
```

For transaction limits, add transaction count to the state:

```text
dp[day][transactions][holding]
```

---

# 10. Common mistakes

1. **Unclear state definition**
   Write `dp[...] means ...` before coding.

2. **Off-by-one errors with strings**
   Prefix-style states often need `m + 1` by `n + 1` arrays.

3. **Wrong base cases**
   Base cases are part of the recurrence, not an afterthought.

4. **Incorrect iteration order**
   Especially in interval DP, knapsack, and compressed 2D DP.

5. **Using `0` as an uncomputed memo value**
   `0` could be a legitimate result.

6. **Incorrect sentinel values for minimization**
   Use a safely large value such as `amount + 1`, `Integer.MAX_VALUE / 2`, or a problem-specific bound.

7. **Integer overflow**
   Use `long` when path counts, products, or costs can grow large.

8. **Confusing subsequence and substring**
    - Subsequence: gaps allowed.
    - Substring: contiguous.

9. **Optimizing before understanding**
   Build the 2D version first.

10. **Solving greedily when choices affect future options**
    DP often exists because local best decisions are not globally safe.

---

# 11. A reliable solving process in interviews

1. Start with brute-force recursion.
2. Identify the recursive arguments that change.
3. Use them as memoization keys.
4. Add memoization.
5. State time and space complexity.
6. Convert to bottom-up only if useful.
7. Optimize memory only if asked or clearly beneficial.
8. Test:
    - empty input
    - one element
    - impossible case
    - repeated values
    - negative values
    - maximum constraints

Example explanation structure:

> Let `dp[i]` be the best answer using the first `i` elements. For each element, I either skip it or take it, so the transition is `...`. The base case is `...`. Since every state is computed once, time complexity is `...`.

---

# 12. How to become genuinely strong at DP

Do not solve random DP questions endlessly. Learn by pattern.

Recommended order:

1. 1D DP: Climbing Stairs, House Robber, Decode Ways
2. Grid DP: Unique Paths, Min Path Sum
3. Knapsack: 0/1, Coin Change, Partition Equal Subset Sum
4. String DP: LCS, Edit Distance, Palindromic Subsequence
5. LIS and sequence DP
6. Interval DP: Burst Balloons, Matrix Chain Multiplication
7. Tree DP and stock-state DP
8. Bitmask DP and digit DP

For every solved problem, write down:

```text
State:
Transition:
Base cases:
Iteration order:
Answer:
Time / space:
```

That habit matters more than memorizing code.

The core mindset is simple: **find the smallest state that completely represents the future, then combine answers from smaller states in a valid order.**

> Explore more on DP on graphs

## DP on Graphs

Graph DP means each DP state is a node, edge, or richer graph state, and transitions follow graph connections.

The crucial question is:

> Can I arrange dependencies so that every state is solved before states that depend on it?

For a **DAG**, yes: use topological order.
For a **tree**, yes: use DFS/postorder.
For a general cyclic graph, you usually need to transform the state or use a shortest-path algorithm.

---

## 1. DP on a DAG

A directed acyclic graph has no directed cycles. Its nodes can be ordered topologically:

```text
A → B → D
 \→ C → D
```

A valid topological order is:

```text
A, B, C, D
```

If a state at `v` depends on predecessors, process nodes in topological order.
If it depends on successors, process nodes in reverse topological order.

### Longest path in a DAG

This is a classic DP problem.

```text
dp[node] = longest path length ending at node
```

For every edge `u -> v`:

```text
dp[v] = max(dp[v], dp[u] + weight(u, v))
```

Unlike general graphs, longest paths in a DAG are tractable because there are no cycles.

```java
import java.util.*;

public class DagLongestPath {
    static class Edge {
        int to;
        int weight;

        Edge(int to, int weight) {
            this.to = to;
            this.weight = weight;
        }
    }

    public static int[] longestPaths(
            int n,
            List<List<Edge>> graph,
            int source
    ) {
        int[] indegree = new int[n];

        for (int node = 0; node < n; node++) {
            for (Edge edge : graph.get(node)) {
                indegree[edge.to]++;
            }
        }

        Queue<Integer> queue = new ArrayDeque<>();
        for (int node = 0; node < n; node++) {
            if (indegree[node] == 0) {
                queue.offer(node);
            }
        }

        List<Integer> topoOrder = new ArrayList<>();

        while (!queue.isEmpty()) {
            int node = queue.poll();
            topoOrder.add(node);

            for (Edge edge : graph.get(node)) {
                if (--indegree[edge.to] == 0) {
                    queue.offer(edge.to);
                }
            }
        }

        int negativeInfinity = Integer.MIN_VALUE / 2;
        int[] dp = new int[n];
        Arrays.fill(dp, negativeInfinity);
        dp[source] = 0;

        for (int node : topoOrder) {
            if (dp[node] == negativeInfinity) continue;

            for (Edge edge : graph.get(node)) {
                dp[edge.to] = Math.max(
                    dp[edge.to],
                    dp[node] + edge.weight
                );
            }
        }

        return dp;
    }
}
```

- Time: `O(V + E)`
- Space: `O(V + E)`

If there are multiple possible starting nodes, initialize all source nodes to `0`.

---

## 2. Counting paths in a DAG

State:

```text
ways[node] = number of ways to reach node
```

For each edge `u -> v`:

```text
ways[v] += ways[u]
```

```java
public static long countPaths(
        int n,
        List<List<Integer>> graph,
        int source,
        int target
) {
    int[] indegree = new int[n];

    for (int node = 0; node < n; node++) {
        for (int next : graph.get(node)) {
            indegree[next]++;
        }
    }

    Queue<Integer> queue = new ArrayDeque<>();

    for (int node = 0; node < n; node++) {
        if (indegree[node] == 0) {
            queue.offer(node);
        }
    }

    List<Integer> topoOrder = new ArrayList<>();

    while (!queue.isEmpty()) {
        int node = queue.poll();
        topoOrder.add(node);

        for (int next : graph.get(node)) {
            if (--indegree[next] == 0) {
                queue.offer(next);
            }
        }
    }

    long[] ways = new long[n];
    ways[source] = 1;

    for (int node : topoOrder) {
        for (int next : graph.get(node)) {
            ways[next] += ways[node];
        }
    }

    return ways[target];
}
```

Use `long`, and use modulo arithmetic if the count may be huge:

```java
ways[next] = (ways[next] + ways[node]) % MOD;
```

---

## 3. Minimum-cost path in a DAG

State:

```text
dp[node] = minimum cost to reach node
```

Transition:

```text
dp[v] = min(dp[v], dp[u] + weight(u, v))
```

This looks like shortest path—and it is. For a DAG, topological DP solves it in `O(V + E)`, even with negative edge weights, because cycles cannot exist.

```java
Arrays.fill(dp, Integer.MAX_VALUE / 2);
dp[source] = 0;

for (int node : topoOrder) {
    for (Edge edge : graph.get(node)) {
        dp[edge.to] = Math.min(
            dp[edge.to],
            dp[node] + edge.weight
        );
    }
}
```

---

## 4. Memoized DFS on a DAG

Instead of explicitly finding topological order, use DFS with memoization.

Example: longest path starting from every node.

```text
dp[node] = longest path starting at node
```

```java
public static int longestPathFrom(
        int node,
        List<List<Integer>> graph,
        int[] memo
) {
    if (memo[node] != -1) {
        return memo[node];
    }

    int best = 0;

    for (int next : graph.get(node)) {
        best = Math.max(best, 1 + longestPathFrom(next, graph, memo));
    }

    return memo[node] = best;
}
```

Use this when the graph is guaranteed to be acyclic. With a cycle, this recursion can loop forever unless you detect it.

A three-state visitation array helps verify DAG status:

```text
0 = unvisited
1 = currently visiting
2 = fully processed
```

Encountering an edge to a `currently visiting` node means a cycle exists.

---

## 5. DP on trees is graph DP with a special structure

A tree is an undirected connected graph with no cycles. Root it anywhere; then parent-child relationships make DP natural.

### Maximum Independent Set on a tree

Choose nodes such that no adjacent nodes are both selected.

State:

```text
take[node] = best answer if node is selected
skip[node] = best answer if node is not selected
```

Transitions:

```text
take[node] = value[node] + sum(skip[child])
skip[node] = sum(max(take[child], skip[child]))
```

```java
import java.util.*;

public class TreeIndependentSet {
    public static long[] dfs(
            int node,
            int parent,
            List<List<Integer>> tree,
            int[] value
    ) {
        long take = value[node];
        long skip = 0;

        for (int child : tree.get(node)) {
            if (child == parent) continue;

            long[] childResult = dfs(child, node, tree, value);

            take += childResult[1];
            skip += Math.max(childResult[0], childResult[1]);
        }

        return new long[]{take, skip};
    }
}
```

This exact pattern appears in:

- House Robber III
- Maximum-weight independent set
- Selecting non-adjacent nodes
- Tree matching variants

---

## 6. Rerooting DP

Normal tree DP calculates an answer for one fixed root. Rerooting calculates the answer as if **every node** were the root.

Typical process:

1. First DFS: calculate answers from children upward.
2. Second DFS: pass the contribution from the parent downward.

Example applications:

- Sum of distances from every node to all other nodes.
- Number of valid configurations when rooted at each node.
- Maximum distance / eccentricity for every node.
- Tree values excluding a subtree.

The important idea is:

```text
answer at child = contribution from its subtree
                  + contribution from everything outside its subtree
```

This is advanced but very useful in graph/tree problems.

---

## 7. DP with graph states: shortest path connection

Many shortest-path algorithms are DP in disguise.

| Algorithm | DP interpretation |
|---|---|
| BFS | Minimum edges to each node in an unweighted graph |
| Dijkstra | Minimum distance with non-negative weights |
| Bellman-Ford | Best distance using at most `k` edges |
| Floyd-Warshall | Best path using only the first `k` intermediate nodes |

### Bellman-Ford as DP

State:

```text
dp[k][v] = shortest distance to v using at most k edges
```

Transition:

```text
dp[k][v] = min(
    dp[k - 1][v],
    dp[k - 1][u] + weight(u, v)
)
```

After at most `V - 1` edges, a shortest simple path is complete.

### Floyd-Warshall as DP

State:

```text
dp[k][i][j] = shortest path from i to j
              using only nodes 0..k as intermediate nodes
```

Transition:

```text
dp[k][i][j] = min(
    dp[k - 1][i][j],
    dp[k - 1][i][k] + dp[k - 1][k][j]
)
```

Memory-optimized version:

```java
public static void floydWarshall(int[][] dist) {
    int n = dist.length;

    for (int mid = 0; mid < n; mid++) {
        for (int from = 0; from < n; from++) {
            for (int to = 0; to < n; to++) {
                dist[from][to] = Math.min(
                    dist[from][to],
                    dist[from][mid] + dist[mid][to]
                );
            }
        }
    }
}
```

The loop order must be `mid -> from -> to`. Changing it breaks the recurrence.

---

## 8. DP with cycles: why ordinary DP fails

Suppose:

```text
A → B → C → A
```

If:

```text
dp[A] depends on dp[C]
dp[C] depends on dp[B]
dp[B] depends on dp[A]
```

There is no valid “compute smaller states first” order.

Solutions depend on the problem:

- Use BFS/Dijkstra/Bellman-Ford for shortest paths.
- Condense strongly connected components into a DAG.
- Add a finite dimension to the state, such as number of steps.
- Use a visited-set bitmask for small graphs.
- Use Markov-chain/probability methods for random walks.

---

## 9. SCC condensation: turn cyclic graphs into DAGs

A strongly connected component (SCC) is a maximal group of nodes that can all reach one another.

If every SCC is compressed into one super-node, the resulting component graph is always a DAG.

Workflow:

```text
Original directed graph
        ↓
Find SCCs (Kosaraju or Tarjan)
        ↓
Compress each SCC into one node
        ↓
Run DAG DP on the condensed graph
```

Useful for problems like:

- Maximum coins/values collected along reachable components.
- Counting paths between components.
- Dependency optimization in cyclic systems.
- Finding maximum weighted path after collapsing cycles.

---

## 10. Bitmask DP on graphs

Use this when the graph has a small number of nodes but many possible visited subsets.

### Traveling Salesperson Problem

State:

```text
dp[mask][last] = minimum cost to start at city 0,
                 visit exactly cities in mask,
                 and end at last
```

Transition:

```text
dp[mask][last] = min(
    dp[mask without last][previous] + cost[previous][last]
)
```

```java
import java.util.*;

public class TSP {
    public static int minTourCost(int[][] cost) {
        int n = cost.length;
        int fullMask = (1 << n) - 1;
        int inf = Integer.MAX_VALUE / 2;

        int[][] dp = new int[1 << n][n];

        for (int[] row : dp) {
            Arrays.fill(row, inf);
        }

        dp[1][0] = 0; // only city 0 visited

        for (int mask = 1; mask <= fullMask; mask++) {
            for (int last = 0; last < n; last++) {
                if ((mask & (1 << last)) == 0) continue;
                if (dp[mask][last] == inf) continue;

                for (int next = 0; next < n; next++) {
                    if ((mask & (1 << next)) != 0) continue;

                    int nextMask = mask | (1 << next);
                    dp[nextMask][next] = Math.min(
                        dp[nextMask][next],
                        dp[mask][last] + cost[last][next]
                    );
                }
            }
        }

        int answer = inf;

        for (int last = 1; last < n; last++) {
            answer = Math.min(
                answer,
                dp[fullMask][last] + cost[last][0]
            );
        }

        return answer;
    }
}
```

Complexity: `O(2^n × n²)`.

This is practical for roughly `n <= 18–20`.

---

## 11. DP on a grid is also graph DP

A grid can be viewed as a graph:

- every cell is a node;
- allowed moves are directed edges;
- obstacles remove nodes/edges;
- cell cost can be node or edge weight.

For example, moving only right/down creates a DAG, which is why classic grid DP works.

If movement is allowed in four directions, cycles appear. Then you often need:

- BFS for uniform cost,
- Dijkstra for non-negative weighted movement,
- 0-1 BFS for weights `0` and `1`.

---

## 12. Important graph-DP interview questions

Master these:

- Longest Path in a DAG
- Number of Paths in a DAG
- Course Schedule / Course Schedule II
- Minimum path sum in a weighted DAG
- House Robber III
- Diameter of Binary Tree
- Maximum Independent Set on a Tree
- Tree Matching
- Sum of Distances in Tree
- Cheapest Flights Within K Stops
- Network Delay Time
- Floyd-Warshall / Find the City With the Smallest Number of Neighbors
- Traveling Salesperson / Visit All Nodes
- Shortest Path Visiting All Nodes
- Alien Dictionary
- Critical Connections and SCC condensation follow-ups

---

## 13. What to ask yourself for every graph-DP problem

1. Is the graph a DAG, tree, or cyclic graph?
2. Is the answer associated with a node, edge, path, subtree, or visited set?
3. Does the state need a parameter such as:
    - remaining moves,
    - number of edges used,
    - visited nodes,
    - previous node,
    - current resource/budget?
4. Can I process states with topological order or postorder DFS?
5. If cycles exist, can I:
    - use a shortest-path algorithm,
    - limit steps,
    - compress SCCs,
    - or include visited nodes in the state?

The central distinction is:

```text
DAG/tree:
    DP is direct because dependencies are acyclic.

General graph:
    DP needs an additional mechanism to control cycles.
```

A strong next progression would be: **Longest Path in DAG → Tree DP / House Robber III → Floyd-Warshall → Cheapest Flights Within K Stops → TSP bitmask DP → SCC condensation + DAG DP.**
