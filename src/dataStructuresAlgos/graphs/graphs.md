# Learn graphs in Java

> Here’s the interview-focused Graphs guide beyond the basics, with Java patterns you should be able to write from memory.

<details><summary>2 previous messages</summary>

> I’ll build this as an interview-focused Java guide: core patterns, implementation templates, decision rules, pitfalls, and a curated question set. I’m using the visualization skill to make the algorithm-selection map easier to retain.
>
> <details><summary>Ran a command</summary>
>
> - You don't need to know what I ran.
>
> </details>
</details>

# Graphs: Complete Interview Guide (Java)

A graph models **things** (vertices/nodes) and **relationships** (edges). Most interview graph problems are really about recognizing one of a few repeatable patterns.

```mermaid
flowchart TD
    A["What is the problem asking?"] --> B{"Reach / explore / distance?"}
    B -->|"Unweighted shortest path"| C["BFS"]
    B -->|"All reachable nodes / components"| D["DFS or BFS"]
    B -->|"Weighted shortest path"| E{"Weights non-negative?"}
    E -->|"Yes"| F["Dijkstra"]
    E -->|"No / detect negative cycle"| G["Bellman-Ford"]
    A --> H{"Dependency ordering?"}
    H --> I["Topological sort (Kahn / DFS)"]
    A --> J{"Connected network at minimum cost?"}
    J --> K["MST: Kruskal / Prim"]
    A --> L{"Cycle / groups / bipartite?"}
    L --> M["DFS coloring / Union-Find"]
    A --> N{"All combinations or paths?"}
    N --> O["Backtracking + DFS"]
```

<img src="src/assets/graph.svg" />

## 1. Know the graph vocabulary

- **Directed graph**: `u → v`; direction matters.
- **Undirected graph**: `u — v`; if `u` connects to `v`, `v` connects to `u`.
- **Weighted graph**: edges have costs, distances, time, etc.
- **Unweighted graph**: every edge effectively costs one step.
- **Path**: sequence of connected vertices.
- **Cycle**: a path that returns to a previously visited vertex.
- **Connected component**: a maximal group of mutually reachable nodes in an undirected graph.
- **DAG**: directed acyclic graph—required for valid dependency ordering.
- **Tree**: connected undirected graph with `n - 1` edges and no cycles.

A useful interview translation:

| Problem wording | Likely graph concept |
|---|---|
| “Can reach”, “connected”, “friend groups” | DFS/BFS |
| “Minimum number of moves/stops” | BFS |
| “Cheapest/fastest route” | Dijkstra / Bellman-Ford |
| “Prerequisites/dependencies” | Topological sort |
| “Detect redundant connection” | Union-Find / cycle detection |
| “Divide into two groups” | Bipartite check |
| “Minimum cost to connect everything” | MST |
| “Count islands/regions” | Grid DFS/BFS |

## 2. Graph representations in Java

### Adjacency list — default choice

Best for sparse graphs. Space: `O(V + E)`.

```java
List<List<Integer>> graph = new ArrayList<>();

for (int i = 0; i < n; i++) {
    graph.add(new ArrayList<>());
}

// Undirected edge
graph.get(u).add(v);
graph.get(v).add(u);

// Directed edge
graph.get(u).add(v);
```

For weighted graphs:

```java
static class Edge {
    int to;
    int weight;

    Edge(int to, int weight) {
        this.to = to;
        this.weight = weight;
    }
}

List<List<Edge>> graph = new ArrayList<>();
for (int i = 0; i < n; i++) {
    graph.add(new ArrayList<>());
}

graph.get(u).add(new Edge(v, w));
```

### Adjacency matrix

Useful when the graph is dense, nodes are few, or edge-existence lookups must be `O(1)`.

```java
boolean[][] connected = new boolean[n][n];
connected[u][v] = true;
connected[v][u] = true; // if undirected
```

Space is `O(V²)`, so avoid it for large sparse graphs.

### Edge list

Useful for Kruskal and Bellman-Ford.

```java
int[][] edges = {
    {0, 1, 4}, // from, to, weight
    {1, 2, 3}
};
```

## 3. Traversal: DFS and BFS

### DFS: go deep

Use DFS for components, cycle detection, flood fill, backtracking, and “explore everything.”

```java
void dfs(int node, List<List<Integer>> graph, boolean[] visited) {
    visited[node] = true;

    for (int neighbor : graph.get(node)) {
        if (!visited[neighbor]) {
            dfs(neighbor, graph, visited);
        }
    }
}
```

Iterative DFS avoids stack overflow on very deep graphs:

```java
void dfsIterative(int start, List<List<Integer>> graph, boolean[] visited) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);

    while (!stack.isEmpty()) {
        int node = stack.pop();

        if (visited[node]) continue;
        visited[node] = true;

        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                stack.push(neighbor);
            }
        }
    }
}
```

### BFS: explore level by level

Use BFS for shortest path in an **unweighted** graph and anything involving minimum moves/levels.

```java
void bfs(int start, List<List<Integer>> graph) {
    boolean[] visited = new boolean[graph.size()];
    Queue<Integer> queue = new ArrayDeque<>();

    visited[start] = true;
    queue.offer(start);

    while (!queue.isEmpty()) {
        int node = queue.poll();

        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                visited[neighbor] = true;
                queue.offer(neighbor);
            }
        }
    }
}
```

### BFS shortest path + reconstruction

```java
List<Integer> shortestPath(int start, int target, List<List<Integer>> graph) {
    int n = graph.size();
    int[] parent = new int[n];
    Arrays.fill(parent, -1);

    boolean[] visited = new boolean[n];
    Queue<Integer> queue = new ArrayDeque<>();

    visited[start] = true;
    queue.offer(start);

    while (!queue.isEmpty()) {
        int node = queue.poll();

        if (node == target) break;

        for (int next : graph.get(node)) {
            if (!visited[next]) {
                visited[next] = true;
                parent[next] = node;
                queue.offer(next);
            }
        }
    }

    if (!visited[target]) return Collections.emptyList();

    List<Integer> path = new ArrayList<>();
    for (int cur = target; cur != -1; cur = parent[cur]) {
        path.add(cur);
    }
    Collections.reverse(path);
    return path;
}
```

## 4. Grid problems are graph problems

In a grid, each cell is a node; neighboring cells are edges.

```java
int[][] dirs = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};

void dfsGrid(char[][] grid, int r, int c) {
    int rows = grid.length;
    int cols = grid[0].length;

    if (r < 0 || r >= rows || c < 0 || c >= cols || grid[r][c] != '1') {
        return;
    }

    grid[r][c] = '0'; // mark visited

    for (int[] d : dirs) {
        dfsGrid(grid, r + d[0], c + d[1]);
    }
}
```

Common grid questions:

- Number of Islands
- Max Area of Island
- Rotten Oranges
- Pacific Atlantic Water Flow
- Word Search
- Surrounded Regions
- Shortest Path in Binary Matrix
- 01 Matrix

Key decision: use **BFS** when you need the minimum number of moves or a spreading process; use **DFS** for exploring/counting regions.

## 5. Connected components

For an undirected graph, count how many DFS/BFS launches are necessary.

```java
int countComponents(int n, int[][] edges) {
    List<List<Integer>> graph = new ArrayList<>();

    for (int i = 0; i < n; i++) {
        graph.add(new ArrayList<>());
    }

    for (int[] edge : edges) {
        graph.get(edge[0]).add(edge[1]);
        graph.get(edge[1]).add(edge[0]);
    }

    boolean[] visited = new boolean[n];
    int components = 0;

    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            dfs(i, graph, visited);
            components++;
        }
    }

    return components;
}
```

Time: `O(V + E)`.

## 6. Cycle detection

### Undirected graph: DFS with parent

```java
boolean hasCycleUndirected(int n, List<List<Integer>> graph) {
    boolean[] visited = new boolean[n];

    for (int i = 0; i < n; i++) {
        if (!visited[i] && dfsCycle(i, -1, graph, visited)) {
            return true;
        }
    }
    return false;
}

boolean dfsCycle(int node, int parent, List<List<Integer>> graph, boolean[] visited) {
    visited[node] = true;

    for (int next : graph.get(node)) {
        if (!visited[next]) {
            if (dfsCycle(next, node, graph, visited)) return true;
        } else if (next != parent) {
            return true;
        }
    }

    return false;
}
```

### Directed graph: three-state DFS

Use:

- `0`: unvisited
- `1`: currently visiting
- `2`: fully processed

Seeing a node with state `1` means a back edge and therefore a cycle.

```java
boolean hasCycleDirected(int n, List<List<Integer>> graph) {
    int[] state = new int[n];

    for (int i = 0; i < n; i++) {
        if (state[i] == 0 && dfsDirectedCycle(i, graph, state)) {
            return true;
        }
    }
    return false;
}

boolean dfsDirectedCycle(int node, List<List<Integer>> graph, int[] state) {
    state[node] = 1;

    for (int next : graph.get(node)) {
        if (state[next] == 1) return true;
        if (state[next] == 0 && dfsDirectedCycle(next, graph, state)) {
            return true;
        }
    }

    state[node] = 2;
    return false;
}
```

## 7. Topological sort: prerequisites and dependencies

Only works for a DAG.

### Kahn’s algorithm: BFS with indegrees

This is usually the clearest interview approach.

```java
int[] topoSort(int n, int[][] prerequisites) {
    List<List<Integer>> graph = new ArrayList<>();
    int[] indegree = new int[n];

    for (int i = 0; i < n; i++) {
        graph.add(new ArrayList<>());
    }

    for (int[] p : prerequisites) {
        int course = p[0];
        int prerequisite = p[1];

        graph.get(prerequisite).add(course);
        indegree[course]++;
    }

    Queue<Integer> queue = new ArrayDeque<>();

    for (int i = 0; i < n; i++) {
        if (indegree[i] == 0) {
            queue.offer(i);
        }
    }

    int[] order = new int[n];
    int index = 0;

    while (!queue.isEmpty()) {
        int node = queue.poll();
        order[index++] = node;

        for (int next : graph.get(node)) {
            if (--indegree[next] == 0) {
                queue.offer(next);
            }
        }
    }

    return index == n ? order : new int[0];
}
```

If processed nodes `< n`, there is a cycle.

Typical questions:

- Course Schedule I / II
- Alien Dictionary
- Build Order
- Parallel Courses
- Find Eventual Safe States

## 8. Bipartite graphs

A graph is bipartite if you can divide nodes into two groups such that every edge crosses groups. Equivalently: it has no odd-length cycle.

```java
boolean isBipartite(int[][] graph) {
    int n = graph.length;
    int[] color = new int[n];
    Arrays.fill(color, -1);

    for (int start = 0; start < n; start++) {
        if (color[start] != -1) continue;

        Queue<Integer> queue = new ArrayDeque<>();
        queue.offer(start);
        color[start] = 0;

        while (!queue.isEmpty()) {
            int node = queue.poll();

            for (int next : graph[node]) {
                if (color[next] == -1) {
                    color[next] = 1 - color[node];
                    queue.offer(next);
                } else if (color[next] == color[node]) {
                    return false;
                }
            }
        }
    }

    return true;
}
```

Common form: “Can these people be split into two incompatible groups?”

## 9. Dijkstra: shortest path with non-negative weights

Use Dijkstra when edges have weights and all weights are `≥ 0`.

```java
static class State {
    int node;
    int distance;

    State(int node, int distance) {
        this.node = node;
        this.distance = distance;
    }
}

int[] dijkstra(int n, List<List<Edge>> graph, int start) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;

    PriorityQueue<State> pq = new PriorityQueue<>(
        Comparator.comparingInt(s -> s.distance)
    );
    pq.offer(new State(start, 0));

    while (!pq.isEmpty()) {
        State cur = pq.poll();

        // Ignore outdated heap entry.
        if (cur.distance != dist[cur.node]) continue;

        for (Edge edge : graph.get(cur.node)) {
            int nextDist = cur.distance + edge.weight;

            if (nextDist < dist[edge.to]) {
                dist[edge.to] = nextDist;
                pq.offer(new State(edge.to, nextDist));
            }
        }
    }

    return dist;
}
```

Time: `O((V + E) log V)`.

Important: Java’s `PriorityQueue` has no efficient decrease-key. Insert the improved state again and skip stale entries when popped.

Do not use Dijkstra if a negative edge exists.

## 10. Bellman-Ford: negative weights and negative cycles

Bellman-Ford relaxes all edges `V - 1` times.

```java
int[] bellmanFord(int n, int[][] edges, int start) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;

    for (int i = 1; i < n; i++) {
        boolean changed = false;

        for (int[] edge : edges) {
            int from = edge[0], to = edge[1], weight = edge[2];

            if (dist[from] != Integer.MAX_VALUE &&
                dist[from] + weight < dist[to]) {
                dist[to] = dist[from] + weight;
                changed = true;
            }
        }

        if (!changed) break;
    }

    // One more relaxation means a reachable negative cycle exists.
    for (int[] edge : edges) {
        int from = edge[0], to = edge[1], weight = edge[2];

        if (dist[from] != Integer.MAX_VALUE &&
            dist[from] + weight < dist[to]) {
            throw new IllegalArgumentException("Negative cycle detected");
        }
    }

    return dist;
}
```

Time: `O(VE)`. It is slower than Dijkstra but supports negative edges.

## 11. All-pairs shortest paths

### Floyd-Warshall

Best when the graph is small and you need the shortest distance between every pair.

```java
void floydWarshall(int[][] dist) {
    int n = dist.length;

    for (int via = 0; via < n; via++) {
        for (int from = 0; from < n; from++) {
            for (int to = 0; to < n; to++) {
                if (dist[from][via] != Integer.MAX_VALUE &&
                    dist[via][to] != Integer.MAX_VALUE) {

                    dist[from][to] = Math.min(
                        dist[from][to],
                        dist[from][via] + dist[via][to]
                    );
                }
            }
        }
    }
}
```

Time: `O(V³)`, space: `O(V²)`.

## 12. Minimum spanning tree (MST)

An MST connects all vertices with the minimum possible total edge cost.

Use it for problems that say “connect every city/node with minimum total cost.”

### Union-Find / Disjoint Set Union

Essential for Kruskal and connectivity queries.

```java
static class UnionFind {
    int[] parent;
    int[] rank;

    UnionFind(int n) {
        parent = new int[n];
        rank = new int[n];

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }
    }

    int find(int x) {
        if (parent[x] != x) {
            parent[x] = find(parent[x]); // path compression
        }
        return parent[x];
    }

    boolean union(int a, int b) {
        int rootA = find(a);
        int rootB = find(b);

        if (rootA == rootB) return false;

        if (rank[rootA] < rank[rootB]) {
            parent[rootA] = rootB;
        } else if (rank[rootA] > rank[rootB]) {
            parent[rootB] = rootA;
        } else {
            parent[rootB] = rootA;
            rank[rootA]++;
        }

        return true;
    }
}
```

### Kruskal’s algorithm

Sort all edges; add an edge only when it joins two separate components.

```java
int kruskal(int n, int[][] edges) {
    Arrays.sort(edges, Comparator.comparingInt(e -> e[2]));
    UnionFind uf = new UnionFind(n);

    int totalCost = 0;
    int edgesUsed = 0;

    for (int[] edge : edges) {
        int u = edge[0], v = edge[1], cost = edge[2];

        if (uf.union(u, v)) {
            totalCost += cost;
            edgesUsed++;

            if (edgesUsed == n - 1) {
                return totalCost;
            }
        }
    }

    return -1; // Graph cannot be fully connected.
}
```

Time: `O(E log E)`.

### Prim’s algorithm

Grows one connected tree using a min-heap. Particularly convenient with an adjacency list.

## 13. Backtracking on graphs

Use DFS plus a current path and undo steps when you need to enumerate possibilities.

```java
void findPaths(
    int node,
    int target,
    List<List<Integer>> graph,
    List<Integer> path,
    List<List<Integer>> result
) {
    path.add(node);

    if (node == target) {
        result.add(new ArrayList<>(path));
    } else {
        for (int next : graph.get(node)) {
            findPaths(next, target, graph, path, result);
        }
    }

    path.remove(path.size() - 1);
}
```

Typical problems:

- All Paths From Source to Target
- Word Ladder II
- Reconstruct Itinerary
- Evaluate Division
- Clone Graph

Be cautious: number of paths can be exponential.

## 14. Advanced patterns worth knowing

### Multi-source BFS

Start BFS from every source at distance zero. Used in Rotten Oranges, 01 Matrix, Nearest Exit variants.

```java
Queue<int[]> queue = new ArrayDeque<>();

// Add every starting source first.
for (int r = 0; r < rows; r++) {
    for (int c = 0; c < cols; c++) {
        if (grid[r][c] == SOURCE) {
            queue.offer(new int[]{r, c});
        }
    }
}

while (!queue.isEmpty()) {
    int[] cur = queue.poll();
    // Normal BFS expansion.
}
```

### Bidirectional BFS

Run BFS from both start and end. Great for shortest transformation problems with huge branching factors, such as Word Ladder.

### 0–1 BFS

For graphs whose weights are only `0` or `1`, use a deque instead of Dijkstra.

- Weight `0` → `addFirst`
- Weight `1` → `addLast`

Time: `O(V + E)`.

### Strongly connected components

For directed graphs, SCCs are groups where each node can reach every other.

Know the names:

- Kosaraju’s algorithm
- Tarjan’s algorithm

They are less frequent in general interviews, but common in advanced graph rounds.

## 15. Important interview questions, in learning order

### Foundation

1. Number of Islands
2. Flood Fill
3. Find if Path Exists in Graph
4. Clone Graph
5. Number of Provinces
6. Max Area of Island
7. Keys and Rooms

### BFS and shortest unweighted path

8. Rotting Oranges
9. 01 Matrix
10. Shortest Path in Binary Matrix
11. Open the Lock
12. Word Ladder
13. Nearest Exit from Entrance in Maze

### Directed graphs, cycles, dependencies

14. Course Schedule
15. Course Schedule II
16. Find Eventual Safe States
17. Alien Dictionary
18. Redundant Connection II

### Union-Find and MST

19. Redundant Connection
20. Number of Connected Components in an Undirected Graph
21. Accounts Merge
22. Most Stones Removed with Same Row or Column
23. Min Cost to Connect All Points
24. Connecting Cities With Minimum Cost

### Weighted shortest paths

25. Network Delay Time
26. Cheapest Flights Within K Stops
27. Path With Minimum Effort
28. Swim in Rising Water
29. Minimum Cost to Make at Least One Valid Path in a Grid

### Advanced / high-value

30. Reconstruct Itinerary
31. Evaluate Division
32. Pacific Atlantic Water Flow
33. Critical Connections in a Network
34. Word Ladder II
35. Bus Routes

## 16. Complexity cheat sheet

| Technique | Time | Space | Use when |
|---|---:|---:|---|
| DFS / BFS | `O(V + E)` | `O(V)` | Traversal, components, reachability |
| BFS shortest path | `O(V + E)` | `O(V)` | Every edge costs one |
| Topological sort | `O(V + E)` | `O(V)` | Dependencies in a DAG |
| Dijkstra | `O((V + E) log V)` | `O(V + E)` | Non-negative weights |
| Bellman-Ford | `O(VE)` | `O(V)` | Negative weights/cycles |
| Floyd-Warshall | `O(V³)` | `O(V²)` | Small all-pairs graph |
| Kruskal | `O(E log E)` | `O(V)` | MST with edge list |
| Prim | `O(E log V)` | `O(V + E)` | MST with adjacency list |
| Union-Find operations | Nearly `O(1)` amortized | `O(V)` | Dynamic connectivity |

## 17. What interviewers expect you to say aloud

Before coding, clarify:

- Is the graph directed or undirected?
- Is it weighted?
- Can edges have negative weights?
- Is it connected?
- Are nodes indexed from `0` or `1`?
- Can there be duplicate edges, self-loops, or disconnected components?
- Do I need only the distance, or the actual path too?
- Is mutation of the input grid allowed?

Then state the recognition:

> “This is an unweighted shortest-path problem, so BFS guarantees the first time I reach a node is through the fewest edges.”

or:

> “This is a dependency-ordering problem, so I’ll use topological sort and verify whether every node can be processed.”

## 18. Frequent mistakes to avoid

- Using DFS when the task asks for an unweighted shortest path.
- Using Dijkstra with negative edges.
- Forgetting to build both directions for undirected edges.
- Marking a BFS node visited too late—mark it when enqueuing.
- Missing disconnected components by starting traversal only from node `0`.
- Forgetting the parent check in undirected cycle detection.
- Using just `visited` instead of three states for directed cycle detection.
- Treating a topological order as possible without checking whether all nodes were processed.
- Overflowing with `Integer.MAX_VALUE + weight`; check reachability first.
- Forgetting stale-entry skipping in Java Dijkstra.
- Recursing over a huge grid and causing `StackOverflowError`; use iterative DFS/BFS.
- Accidentally reusing mutable `path` when adding a result; use `new ArrayList<>(path)`.
- Not distinguishing “minimum number of edges” from “minimum total weight.”

## 19. The fastest way to master graphs

Practice in this sequence:

1. DFS/BFS traversal and grid traversal
2. Components, cycle detection, bipartite checking
3. Topological sort
4. Union-Find and MST
5. Dijkstra, then Bellman-Ford
6. Multi-source and bidirectional BFS
7. Advanced path enumeration / SCC / bridges

For each problem, force yourself to answer:

1. What are the nodes?
2. What are the edges?
3. Directed or undirected?
4. Weighted or unweighted?
5. Do I need reachability, shortest distance, ordering, grouping, or minimum total connection cost?

Once those answers are clear, the correct algorithm is usually obvious.

> ### Example code to how to approach in interview

Let’s simulate a real interview using **Course Schedule II**. It teaches the most important graph-interview habit: convert the story into nodes, edges, and an algorithm choice before coding.

Problem:

> There are `numCourses` courses labeled `0` to `numCourses - 1`.
> `prerequisites[i] = [a, b]` means you must take course `b` before course `a`.
> Return a valid order to finish all courses. If impossible, return an empty array.

Example:

```text
numCourses = 4
prerequisites = [[1,0], [2,0], [3,1], [3,2]]
```

A correct answer is:

```text
[0, 1, 2, 3]
```

# 1. Clarify the problem aloud

In an interview, start here—not with code.

You can say:

> “I want to confirm a few things. Courses are labeled from `0` to `numCourses - 1`, correct? Each prerequisite pair `[a, b]` means `b` must happen before `a`? And if there are multiple valid orders, any one is acceptable?”

Then identify edge cases:

- No prerequisites → every order is valid.
- A cycle such as `[0, 1], [1, 0]` → impossible.
- Disconnected courses → they must still appear in the answer.
- Duplicate prerequisite pairs → ideally should not affect correctness.

# 2. Translate the story into a graph

Say:

> “Each course is a node. A prerequisite `[a, b]` becomes a directed edge `b → a`, because `b` must come before `a`.”

For the example:

```text
0 → 1
0 → 2
1 → 3
2 → 3
```

```mermaid
flowchart LR
    C0["Course 0"] --> C1["Course 1"]
    C0 --> C2["Course 2"]
    C1 --> C3["Course 3"]
    C2 --> C3
```

This is a **directed graph**. We need an ordering that respects every directed edge: a **topological sort**.

# 3. Pick an algorithm and justify it

Two valid choices:

- DFS + three states
- BFS + indegree counting, also called **Kahn’s algorithm**

For interviews, Kahn’s algorithm is especially clear.

Say:

> “I’ll use topological BFS. A course with zero prerequisites can be taken immediately. After taking it, I reduce the prerequisite count of the courses unlocked by it. If I process all courses, a valid ordering exists; otherwise, a cycle prevented some courses from becoming available.”

# 4. Work it manually before coding

Construct:

```text
Graph:
0 -> [1, 2]
1 -> [3]
2 -> [3]
3 -> []

Indegree:
0: 0
1: 1
2: 1
3: 2
```

Initially enqueue every course with indegree `0`:

```text
Queue = [0]
Order = []
```

Process:

| Step | Take | New indegrees | Queue | Order |
|---|---:|---|---|---|
| 1 | `0` | `1: 0`, `2: 0`, `3: 2` | `[1, 2]` | `[0]` |
| 2 | `1` | `3: 1` | `[2]` | `[0, 1]` |
| 3 | `2` | `3: 0` | `[3]` | `[0, 1, 2]` |
| 4 | `3` | — | `[]` | `[0, 1, 2, 3]` |

All `4` courses were processed, so the answer is valid.

# 5. Write the Java implementation

```java
import java.util.*;

class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        // 1. Build adjacency list.
        List<List<Integer>> graph = new ArrayList<>();
        for (int i = 0; i < numCourses; i++) {
            graph.add(new ArrayList<>());
        }

        // 2. indegree[course] = prerequisites still required.
        int[] indegree = new int[numCourses];

        // [course, prerequisite] means prerequisite -> course.
        for (int[] pair : prerequisites) {
            int course = pair[0];
            int prerequisite = pair[1];

            graph.get(prerequisite).add(course);
            indegree[course]++;
        }

        // 3. Courses with no prerequisites can be taken first.
        Queue<Integer> queue = new ArrayDeque<>();

        for (int course = 0; course < numCourses; course++) {
            if (indegree[course] == 0) {
                queue.offer(course);
            }
        }

        // 4. Process courses in valid order.
        int[] order = new int[numCourses];
        int index = 0;

        while (!queue.isEmpty()) {
            int current = queue.poll();
            order[index++] = current;

            // Taking current course may unlock later courses.
            for (int nextCourse : graph.get(current)) {
                indegree[nextCourse]--;

                if (indegree[nextCourse] == 0) {
                    queue.offer(nextCourse);
                }
            }
        }

        // 5. If not every course was processed, there is a cycle.
        return index == numCourses ? order : new int[0];
    }
}
```

# 6. Explain the code as you write it

A polished explanation:

> “First, I build an adjacency list from each prerequisite to the course it unlocks. I also count each course’s incoming edges—its remaining prerequisites. Then I enqueue every course whose indegree is zero. Each time I take a course, I decrement the indegrees of its dependent courses. When one reaches zero, it becomes available. Finally, if I processed fewer than `numCourses`, the remaining courses must be part of a cycle.”

# 7. Analyze complexity

Say this before the interviewer asks:

> “Each course and prerequisite edge is processed once, so time complexity is `O(V + E)`. The adjacency list, indegree array, queue, and answer array use `O(V + E)` space.”

Here:

- `V = numCourses`
- `E = prerequisites.length`

# 8. Handle follow-up questions

### “How do you only check whether completion is possible?”

Return `index == numCourses` instead of returning `order`.

```java
public boolean canFinish(int numCourses, int[][] prerequisites) {
    return findOrder(numCourses, prerequisites).length == numCourses;
}
```

### “What happens with a cycle?”

```text
prerequisites = [[1, 0], [0, 1]]
```

Both courses have indegree `1`, so the initial queue is empty. We process `0` courses instead of `2`, and return an empty array.

### “Why does processing fewer than `n` nodes prove a cycle?”

If nodes remain but none has indegree zero, every remaining node needs another remaining node first. Following prerequisites indefinitely must eventually revisit a node—this is a directed cycle.

# 9. Reusable interview approach for every graph problem

Use this exact mental checklist:

```text
1. What represents a node?
2. What represents an edge?
3. Is it directed or undirected?
4. Is it weighted or unweighted?
5. What is the goal?
   - reachability / components → DFS or BFS
   - fewest edges / fewest moves → BFS
   - prerequisites / ordering → topological sort
   - cheapest weighted path → Dijkstra
   - negative edges → Bellman-Ford
   - connect all nodes at minimum cost → MST
   - dynamic groups / redundant edge → Union-Find
6. What are the edge cases?
7. State complexity before finishing.
```

The most valuable interview line is:

> “The key is that the word ‘prerequisite’ gives a directed dependency edge, and the required ordering tells me this is topological sorting.”

That kind of recognition is what makes graph problems feel systematic rather than random.
