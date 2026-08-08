# Learn Trees and BST in Java

> Here’s the interview-focused Tree + BST guide beyond the basics, with Java patterns you should be able to write from memory.

## 1. Core mental model

A tree problem usually becomes easy when you identify what information each subtree must return to its parent.

Typical subtree return values:

- height / depth
- whether it is balanced
- minimum / maximum value
- a node reference
- path sum
- count of nodes
- best answer within subtree

This naturally leads to postorder DFS: solve left, solve right, combine.

```java
class TreeNode {
    int val;
    TreeNode left, right;

    TreeNode(int val) {
        this.val = val;
    }
}
```

## 2. Traversals: know all forms

| Traversal | Order | Common use |
|---|---|---|
| Preorder | root, left, right | serialize, copy tree, build tree |
| Inorder | left, root, right | sorted output in BST |
| Postorder | left, right, root | height, deletion, DP on trees |
| Level order | level by level | BFS, views, shortest steps |

### Recursive templates

```java
void preorder(TreeNode root) {
    if (root == null) return;
    System.out.print(root.val + " ");
    preorder(root.left);
    preorder(root.right);
}

void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    System.out.print(root.val + " ");
    inorder(root.right);
}

void postorder(TreeNode root) {
    if (root == null) return;
    postorder(root.left);
    postorder(root.right);
    System.out.print(root.val + " ");
}
```

### Iterative inorder — extremely important

```java
List<Integer> inorder(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;

    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }

        curr = stack.pop();
        result.add(curr.val);
        curr = curr.right;
    }

    return result;
}
```

### Level order BFS

```java
List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }

        result.add(level);
    }
    return result;
}
```

## 3. BST invariants

For every node:

```text
all values in left subtree  < node.val
all values in right subtree > node.val
```

Decide how duplicates are treated before coding. Common convention: no duplicates; alternatively, always put equals on one specified side.

Key BST consequences:

- inorder traversal is sorted
- search/insert/delete: `O(h)`
- balanced BST: `O(log n)`
- skewed BST: `O(n)`

## 4. Essential BST operations

### Search

```java
TreeNode searchBST(TreeNode root, int target) {
    while (root != null) {
        if (root.val == target) return root;
        root = target < root.val ? root.left : root.right;
    }
    return null;
}
```

### Insert

```java
TreeNode insert(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);

    if (val < root.val) {
        root.left = insert(root.left, val);
    } else if (val > root.val) {
        root.right = insert(root.right, val);
    }

    return root;
}
```

### Delete — know all 3 cases

1. Leaf: remove it
2. One child: replace with its child
3. Two children: replace value with inorder successor, then delete successor

```java
TreeNode deleteNode(TreeNode root, int key) {
    if (root == null) return null;

    if (key < root.val) {
        root.left = deleteNode(root.left, key);
    } else if (key > root.val) {
        root.right = deleteNode(root.right, key);
    } else {
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;

        TreeNode successor = minNode(root.right);
        root.val = successor.val;
        root.right = deleteNode(root.right, successor.val);
    }

    return root;
}

TreeNode minNode(TreeNode node) {
    while (node.left != null) node = node.left;
    return node;
}
```

## 5. Tree techniques that solve most interviews

### A. Height / depth

```java
int maxDepth(TreeNode root) {
    if (root == null) return 0;
    return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

### B. Diameter: postorder + global answer

Diameter is the longest path between any two nodes.

```java
class Solution {
    int diameter = 0;

    int diameterOfBinaryTree(TreeNode root) {
        height(root);
        return diameter;
    }

    int height(TreeNode node) {
        if (node == null) return 0;

        int left = height(node.left);
        int right = height(node.right);

        diameter = Math.max(diameter, left + right);
        return 1 + Math.max(left, right);
    }
}
```

### C. Balanced binary tree: return failure early

```java
boolean isBalanced(TreeNode root) {
    return height(root) != -1;
}

int height(TreeNode node) {
    if (node == null) return 0;

    int left = height(node.left);
    if (left == -1) return -1;

    int right = height(node.right);
    if (right == -1) return -1;

    if (Math.abs(left - right) > 1) return -1;
    return 1 + Math.max(left, right);
}
```

### D. Validate BST: use ranges, not only parent comparison

A common wrong solution checks only immediate children. Every node must obey ancestor bounds.

```java
boolean isValidBST(TreeNode root) {
    return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

boolean validate(TreeNode node, long low, long high) {
    if (node == null) return true;

    if (node.val <= low || node.val >= high) return false;

    return validate(node.left, low, node.val)
        && validate(node.right, node.val, high);
}
```

### E. Lowest Common Ancestor

For a normal binary tree:

```java
TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
    if (root == null || root == p || root == q) return root;

    TreeNode left = lowestCommonAncestor(root.left, p, q);
    TreeNode right = lowestCommonAncestor(root.right, p, q);

    if (left != null && right != null) return root;
    return left != null ? left : right;
}
```

For a BST, use ordering:

```java
TreeNode lcaBST(TreeNode root, TreeNode p, TreeNode q) {
    while (root != null) {
        if (p.val < root.val && q.val < root.val) {
            root = root.left;
        } else if (p.val > root.val && q.val > root.val) {
            root = root.right;
        } else {
            return root;
        }
    }
    return null;
}
```

### F. Root-to-leaf path problems: backtracking

```java
List<List<Integer>> pathSum(TreeNode root, int targetSum) {
    List<List<Integer>> result = new ArrayList<>();
    dfs(root, targetSum, new ArrayList<>(), result);
    return result;
}

void dfs(TreeNode node, int remaining,
         List<Integer> path, List<List<Integer>> result) {
    if (node == null) return;

    path.add(node.val);

    if (node.left == null && node.right == null && remaining == node.val) {
        result.add(new ArrayList<>(path));
    } else {
        dfs(node.left, remaining - node.val, path, result);
        dfs(node.right, remaining - node.val, path, result);
    }

    path.remove(path.size() - 1);
}
```

Always copy the current path when saving it.

### G. Prefix sums: count paths with a target sum

Use this when paths may start and end at any nodes, but must go downward.

```java
int count = 0;
Map<Long, Integer> prefix = new HashMap<>();

int pathSum(TreeNode root, int targetSum) {
    prefix.put(0L, 1);
    dfs(root, 0L, targetSum);
    return count;
}

void dfs(TreeNode node, long currentSum, int target) {
    if (node == null) return;

    currentSum += node.val;
    count += prefix.getOrDefault(currentSum - target, 0);

    prefix.put(currentSum, prefix.getOrDefault(currentSum, 0) + 1);

    dfs(node.left, currentSum, target);
    dfs(node.right, currentSum, target);

    prefix.put(currentSum, prefix.get(currentSum) - 1);
}
```

The last decrement is mandatory: it removes the current branch when backtracking.

### H. Build tree from traversal arrays

Preorder identifies root first. Inorder splits left and right subtrees.

```java
Map<Integer, Integer> index = new HashMap<>();
int preIndex = 0;

TreeNode buildTree(int[] preorder, int[] inorder) {
    for (int i = 0; i < inorder.length; i++) {
        index.put(inorder[i], i);
    }
    return build(preorder, 0, inorder.length - 1);
}

TreeNode build(int[] preorder, int left, int right) {
    if (left > right) return null;

    int rootValue = preorder[preIndex++];
    TreeNode root = new TreeNode(rootValue);

    int mid = index.get(rootValue);
    root.left = build(preorder, left, mid - 1);
    root.right = build(preorder, mid + 1, right);

    return root;
}
```

This assumes unique values.

## 6. BST interview patterns

### Kth smallest: inorder

```java
int kthSmallest(TreeNode root, int k) {
    Deque<TreeNode> stack = new ArrayDeque<>();
    TreeNode curr = root;

    while (true) {
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;
        }

        curr = stack.pop();
        if (--k == 0) return curr.val;

        curr = curr.right;
    }
}
```

### Inorder successor

```java
TreeNode inorderSuccessor(TreeNode root, TreeNode p) {
    TreeNode successor = null;

    while (root != null) {
        if (p.val < root.val) {
            successor = root;
            root = root.left;
        } else {
            root = root.right;
        }
    }

    return successor;
}
```

### Two Sum in BST

Easy approach: inorder → sorted list → two pointers, `O(n)` time and space.

More advanced: two explicit iterators, one ascending and one descending, using `O(h)` space.

### Sorted array to height-balanced BST

```java
TreeNode sortedArrayToBST(int[] nums) {
    return build(nums, 0, nums.length - 1);
}

TreeNode build(int[] nums, int left, int right) {
    if (left > right) return null;

    int mid = left + (right - left) / 2;
    TreeNode root = new TreeNode(nums[mid]);

    root.left = build(nums, left, mid - 1);
    root.right = build(nums, mid + 1, right);

    return root;
}
```

## 7. Important advanced topics

### Serialize / deserialize

A standard approach uses preorder with null markers.

```java
String serialize(TreeNode root) {
    StringBuilder sb = new StringBuilder();
    serializeDfs(root, sb);
    return sb.toString();
}

void serializeDfs(TreeNode node, StringBuilder sb) {
    if (node == null) {
        sb.append("#,");
        return;
    }
    sb.append(node.val).append(",");
    serializeDfs(node.left, sb);
    serializeDfs(node.right, sb);
}

TreeNode deserialize(String data) {
    Deque<String> nodes = new ArrayDeque<>(Arrays.asList(data.split(",")));
    return deserializeDfs(nodes);
}

TreeNode deserializeDfs(Deque<String> nodes) {
    String value = nodes.poll();
    if (value.equals("#")) return null;

    TreeNode node = new TreeNode(Integer.parseInt(value));
    node.left = deserializeDfs(nodes);
    node.right = deserializeDfs(nodes);
    return node;
}
```

### Morris traversal

Inorder traversal with `O(1)` extra space by temporarily threading nodes. Good to recognize, but rarely expected unless explicitly asked for constant space.

### Tree DP

Every node has “take” and “skip” states.

Classic example: House Robber III.

```java
int rob(TreeNode root) {
    int[] result = dfs(root);
    return Math.max(result[0], result[1]);
}

// result[0] = skip node, result[1] = rob node
int[] dfs(TreeNode node) {
    if (node == null) return new int[]{0, 0};

    int[] left = dfs(node.left);
    int[] right = dfs(node.right);

    int skip = Math.max(left[0], left[1]) + Math.max(right[0], right[1]);
    int take = node.val + left[0] + right[0];

    return new int[]{skip, take};
}
```

## 8. Questions you should practice

### Must know

1. Maximum Depth of Binary Tree
2. Same Tree
3. Invert Binary Tree
4. Symmetric Tree
5. Binary Tree Level Order Traversal
6. Diameter of Binary Tree
7. Balanced Binary Tree
8. Maximum Path Sum
9. Lowest Common Ancestor
10. Validate Binary Search Tree
11. Kth Smallest Element in BST
12. Construct Tree from Preorder + Inorder
13. Serialize and Deserialize Binary Tree
14. Path Sum I, II, III
15. Binary Tree Right Side View
16. Count Good Nodes
17. Subtree of Another Tree
18. Flatten Binary Tree to Linked List
19. Binary Tree Zigzag Level Order
20. Delete Node in a BST

### Strong interview set

- Vertical Order Traversal
- Top / Bottom / Left / Right View
- Boundary Traversal
- Nodes at Distance K
- Burn a Binary Tree
- Recover BST
- BST iterator
- Convert BST to sorted doubly linked list
- Largest BST in a Binary Tree
- Merge two BSTs
- Trie / segment tree / Fenwick tree basics if “tree” includes data structures broadly

## 9. Frequent mistakes

- Forgetting `root == null`.
- Treating tree height as edges in one problem and nodes in another.
- Using `int` where a path sum may overflow; use `long` if constraints require it.
- Validating a BST only against direct children.
- Forgetting to backtrack mutable state: paths, hash maps, sets.
- Reusing global variables across multiple test cases.
- Doing `O(n²)` work by recalculating subtree height repeatedly.
- Ignoring skewed trees: recursion can cause Java `StackOverflowError` for very deep trees.
- Forgetting that tree values may be negative, especially in maximum path sum.

## 10. Interview approach

When you see a tree question, ask:

1. Is this DFS or BFS?
2. Do I need preorder, inorder, postorder, or level order?
3. What should each recursive call return?
4. Is the answer a path, subtree property, ancestor relation, or BST-order problem?
5. Can I solve it in one traversal?
6. Is space `O(h)`, `O(w)`, or `O(n)`?
7. What happens for null, one node, duplicates, negative values, and a skewed tree?

The most valuable habit: before coding, state the recursive contract clearly:

> “`dfs(node)` returns the height / min-max bounds / best downward path / whether this subtree is valid.”

Once that sentence is precise, the implementation is usually straightforward.

# Code Examples
> Guide on how to think and approach a problem in an interview. 

Let’s use one classic interview problem: **Diameter of a Binary Tree**.

> Diameter = number of edges in the longest path between any two nodes.

Example:

```text
        1
       / \
      2   3
     / \
    4   5
```

Answer: `3`
Longest path: `4 → 2 → 1 → 3` (or `5 → 2 → 1 → 3`).

## Step 1: Classify the problem

Ask: “Is this BFS or DFS?”

A diameter may pass through any node and depends on the depths of both subtrees. This makes it a **DFS / postorder** problem.

Why postorder?

```text
To calculate diameter at node 2:
I need height(left subtree)  → height of 4
I need height(right subtree) → height of 5
Then I can combine them.
```

So: process children first, then parent.

## Step 2: Decide the recursion contract

Don’t start coding yet. Say this:

> `height(node)` returns the height of the subtree rooted at `node`.

For a node:

```text
height(node) = 1 + max(height(left), height(right))
```

While calculating height, update the best diameter:

```text
diameter through node = leftHeight + rightHeight
```

Why no `+1` here? Height is counted in nodes, but diameter requires edges. The two heights combine into the number of edges.

## Step 3: Handle base case

```java
if (node == null) return 0;
```

A missing subtree has height `0`.

## Step 4: Write the code

```java
class Solution {
    private int maxDiameter = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        height(root);
        return maxDiameter;
    }

    // Returns height in number of nodes.
    private int height(TreeNode node) {
        if (node == null) {
            return 0;
        }

        int leftHeight = height(node.left);
        int rightHeight = height(node.right);

        // Longest path that passes through this node.
        int diameterThroughNode = leftHeight + rightHeight;
        maxDiameter = Math.max(maxDiameter, diameterThroughNode);

        return 1 + Math.max(leftHeight, rightHeight);
    }
}
```

## Step 5: Dry run it

For the example tree:

| Node | Left height | Right height | Diameter through node | Returned height |
|---|---:|---:|---:|---:|
| 4 | 0 | 0 | 0 | 1 |
| 5 | 0 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 | 2 |
| 3 | 0 | 0 | 0 | 1 |
| 1 | 2 | 1 | 3 | 3 |

Final answer: `3`.

## Step 6: Complexity

- Time: `O(n)` — every node is visited once.
- Space: `O(h)` — recursion stack, where `h` is tree height.
    - Balanced tree: `O(log n)`
    - Skewed tree: `O(n)`

## Step 7: Edge cases to say out loud

```text
null tree        → 0
single node      → 0
fully skewed     → n - 1
balanced tree    → works normally
```

## How this maps to the interview checklist

1. **DFS or BFS?**
   DFS, because each node needs results from its children.

2. **Which traversal?**
   Postorder: left, right, then combine at current node.

3. **What does recursion return?**
   Height of the current subtree.

4. **What kind of problem is it?**
   A subtree-combination problem: left height + right height.

5. **Can it be one traversal?**
   Yes. Calculate height and diameter together.

6. **What is the space complexity?**
   `O(h)` recursive stack.

7. **What edge cases matter?**
   Null tree, single node, and skewed tree.

## The interview explanation you can say

> “I’ll use postorder DFS because the diameter through a node depends on the heights of its left and right subtrees. My helper returns the subtree height. At every node, I update a global maximum using `leftHeight + rightHeight`, then return `1 + max(leftHeight, rightHeight)`. This visits each node once, so time is O(n), with O(h) recursion-stack space.”

That is the exact style of explanation interviewers want: approach, invariant, correctness intuition, and complexity before implementation.

A useful next example is **Validate BST**, because it teaches a different crucial pattern: carrying constraints from ancestors rather than returning a subtree result.

> ### Lets see another example: 

Let’s do **Validate Binary Search Tree**. This teaches a very important interview pattern: **carry information from ancestors downward**.

Example:

```text
        5
       / \
      1   7
         / \
        4   8
```

This is **not** a valid BST.

Why? `4` is in the right subtree of `5`, so it must be greater than `5`. Comparing `4` only with its parent `7` is not enough.

## Step 1: Identify the pattern

This is DFS, but unlike diameter:

- Diameter: children return information upward.
- BST validation: ancestors pass valid ranges downward.

For every node:

```text
low < node.val < high
```

At root:

```text
-∞ < 5 < +∞
```

When moving left from `5`:

```text
-∞ < node.val < 5
```

When moving right from `5`:

```text
5 < node.val < +∞
```

When moving left from `7`:

```text
5 < node.val < 7
```

So node `4` fails immediately because `4` is not greater than `5`.

## Step 2: State the recursion contract

> `validate(node, low, high)` returns whether the entire subtree rooted at `node` is a valid BST, assuming every node in it must be strictly between `low` and `high`.

## Step 3: Base case

```java
if (node == null) return true;
```

An empty subtree is valid.

## Step 4: Update ranges

At a node with value `x`:

```text
left subtree:  low < value < x
right subtree: x < value < high
```

## Step 5: Java implementation

```java
class Solution {
    public boolean isValidBST(TreeNode root) {
        return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }

    private boolean validate(TreeNode node, long low, long high) {
        if (node == null) {
            return true;
        }

        if (node.val <= low || node.val >= high) {
            return false;
        }

        return validate(node.left, low, node.val)
            && validate(node.right, node.val, high);
    }
}
```

## Step 6: Dry run

For this invalid tree:

| Node | Allowed range | Valid? |
|---|---|---|
| 5 | `(-∞, +∞)` | Yes |
| 1 | `(-∞, 5)` | Yes |
| 7 | `(5, +∞)` | Yes |
| 4 | `(5, 7)` | No |

Return `false`.

## Step 7: Why the common solution is wrong

This looks tempting but is incorrect:

```java
boolean wrong(TreeNode node) {
    if (node == null) return true;

    if (node.left != null && node.left.val >= node.val) return false;
    if (node.right != null && node.right.val <= node.val) return false;

    return wrong(node.left) && wrong(node.right);
}
```

It checks only parent-child relationships. It misses the fact that `4` violates the rule imposed by ancestor `5`.

## Step 8: Complexity

- Time: `O(n)`
- Space: `O(h)` because of recursion

## Interview explanation

> “I’ll use DFS with lower and upper bounds. Every node must satisfy the BST rule relative to all of its ancestors, not just its parent. For a node with value `x`, its left subtree gets an upper bound of `x`, and its right subtree gets a lower bound of `x`. Each node is visited once, so the time complexity is O(n), and recursive stack space is O(h).”

## Main takeaway

Use this distinction:

```text
Need facts from children?       → postorder / return values upward
Need rules from ancestors?      → DFS with parameters downward
Need shortest level distance?   → BFS
Need values in BST order?       → inorder
```

The next excellent problem to learn is **Lowest Common Ancestor**, because it teaches how recursive calls can return node references rather than numbers or booleans.

> ### Here is an BFS example.

A great BFS example is **Binary Tree Level Order Traversal**.

Given:

```text
        3
       / \
      9  20
         / \
        15  7
```

Return:

```java
[[3], [9, 20], [15, 7]]
```

## Step 1: Recognize BFS

The output is grouped by level:

```text
Level 0: 3
Level 1: 9, 20
Level 2: 15, 7
```

Whenever you see:

- “level by level”
- “minimum depth”
- “nearest”
- “left/right-side view”
- “nodes at distance K”

think **BFS + Queue**.

## Step 2: Decide what the queue stores

Store `TreeNode` objects.

At the beginning of each loop, `queue.size()` tells you exactly how many nodes belong to the current level.

That is the key BFS idea.

## Step 3: Java implementation

```java
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> result = new ArrayList<>();

        if (root == null) {
            return result;
        }

        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            int levelSize = queue.size();
            List<Integer> currentLevel = new ArrayList<>();

            // Process exactly one level.
            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();

                currentLevel.add(node.val);

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            result.add(currentLevel);
        }

        return result;
    }
}
```

## Step 4: Dry run

```text
Start:
queue = [3]

Iteration 1:
levelSize = 1
process: 3
add children: 9, 20
result = [[3]]
queue = [9, 20]

Iteration 2:
levelSize = 2
process: 9, 20
add children: 15, 7
result = [[3], [9, 20]]
queue = [15, 7]

Iteration 3:
levelSize = 2
process: 15, 7
result = [[3], [9, 20], [15, 7]]
queue = []
```

## Step 5: Complexity

- Time: `O(n)` — each node enters and leaves the queue once.
- Space: `O(w)` — where `w` is the maximum width of the tree.
    - A wide, balanced tree may need `O(n)` queue space.
    - This differs from DFS, which usually uses `O(h)` stack space.

## Common BFS mistake

This is wrong for level-order grouping:

```java
while (!queue.isEmpty()) {
    TreeNode node = queue.poll();
    // ...
}
```

It visits nodes correctly, but you lose the boundary between levels. Capture `int levelSize = queue.size()` before adding/processsing the next-level nodes.

## Interview explanation

> “Because the result is organized level by level, I’ll use BFS with a queue. Before processing a level, I save the queue size, which gives the exact number of nodes in that level. I process those nodes, enqueue their children, and add the collected values to the result. This is O(n) time and O(w) space, where w is the maximum tree width.”

### BFS variation: right-side view

At each level, the last node processed is visible from the right.

```java
public List<Integer> rightSideView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int levelSize = queue.size();

        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();

            if (i == levelSize - 1) {
                result.add(node.val);
            }

            if (node.left != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }

    return result;
}
```

The BFS skeleton stays the same; only the per-level rule changes.

> ### Lets see another BFS example: 

## Interview question: Minimum Depth of Binary Tree

> Given a binary tree, return the minimum number of nodes from the root down to the nearest leaf node.

A leaf has no left or right child.

Example:

```text
        3
       / \
      9  20
         / \
        15  7
```

Answer: `2`

The nearest leaf is `9`:

```text
3 → 9
```

## Step 1: Identify the keyword

The phrase **minimum depth** means:

> Find the nearest leaf from the root.

Whenever you need the nearest / shortest number of steps in an unweighted tree or graph, BFS is a strong choice.

Why? BFS explores in layers:

```text
Depth 1: 3
Depth 2: 9, 20
Depth 3: 15, 7
```

The first leaf BFS encounters is guaranteed to be the nearest leaf.

## Step 2: Decide what the queue contains

We need:

- the node
- its depth

There are two valid patterns:

1. Store a pair: `(node, depth)`
2. Process level by level and increment `depth` after each level

For trees, the second is cleaner.

## Step 3: Base case

```java
if (root == null) {
    return 0;
}
```

No nodes means depth `0`.

## Step 4: Key BFS insight — return early

When you remove a leaf node from the queue, return immediately.

```java
if (node.left == null && node.right == null) {
    return depth;
}
```

You do not need to visit the rest of the tree.

## Step 5: Java implementation

```java
class Solution {
    public int minDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }

        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);

        int depth = 1;

        while (!queue.isEmpty()) {
            int levelSize = queue.size();

            // Process one complete depth level.
            for (int i = 0; i < levelSize; i++) {
                TreeNode node = queue.poll();

                // First leaf found by BFS has minimum depth.
                if (node.left == null && node.right == null) {
                    return depth;
                }

                if (node.left != null) {
                    queue.offer(node.left);
                }

                if (node.right != null) {
                    queue.offer(node.right);
                }
            }

            depth++;
        }

        return 0; // Unreachable for a non-null tree.
    }
}
```

## Step 6: Dry run

```text
        3
       / \
      9  20
         / \
        15  7
```

```text
Start:
queue = [3]
depth = 1

Level 1:
remove 3
3 is not a leaf
add 9, 20
queue = [9, 20]
depth = 2

Level 2:
remove 9
9 has no children → leaf found
return 2
```

We never need to inspect `20`, `15`, or `7`.

## Step 7: Common trap

Do not confuse “a node with one missing child” with a leaf.

For this tree:

```text
    1
     \
      2
```

The minimum depth is `2`, not `1`.

Incorrect condition:

```java
if (node.left == null || node.right == null) {
    return depth; // Wrong
}
```

Correct condition:

```java
if (node.left == null && node.right == null) {
    return depth; // Correct
}
```

A leaf must have **both** children missing.

## Step 8: Complexity

- Worst-case time: `O(n)`
  In the worst case, the nearest leaf could be at the bottom.

- Best-case time: `O(1)`
  If the root itself is a leaf.

- Space: `O(w)`
  `w` is the maximum width of the tree—the most nodes held in the queue at once.

## What to say in an interview

> “This asks for the nearest leaf from the root, so I’ll use BFS. BFS processes nodes in increasing depth order, which means the first leaf I dequeue must be at the minimum depth. I use the queue size to process one level at a time and track the current depth. In the worst case, time is O(n), and queue space is O(w), where w is the maximum width of the tree.”

## Interview checklist applied

| Question to ask | Answer |
|---|---|
| DFS or BFS? | BFS |
| Why? | Need the nearest leaf / minimum depth |
| What does the queue hold? | Tree nodes |
| How do we track depth? | Process `queue.size()` nodes per level |
| When can we stop? | At the first leaf |
| Time complexity? | `O(n)` worst case |
| Space complexity? | `O(w)` |
| Edge cases? | Empty tree, root is leaf, one-child chain |

The reusable rule is:

```text
Nearest / shortest path in an unweighted tree or graph
→ BFS
→ return when the target is first removed from the queue
```
