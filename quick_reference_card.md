# Graph Algorithms Quick Reference Card

Linked from: `index.html` (Study Material section)

## Category: Graph Algorithms

## BFS (Breadth-First Search)
**What it does:** Visits nodes level by level from a start node, so the first time you reach a node is the shortest path (in edge count) in an unweighted graph.
**When to use it:** Unweighted shortest path, minimum moves, level-order traversal, connected components.
**Logic Steps:**
1. Mark start node visited and push it into a queue.
2. Pop front node, process it, then push all unvisited neighbors.
3. Repeat until queue is empty.
**Time Complexity:** O(V + E)  
**Space Complexity:** O(V)
**Quick Example:** `0-1, 0-2, 1-3, 2-4` from `0` → traversal: `0 1 2 3 4`
**Key Things to Remember:**
- Queue = level by level.
- Mark visited when pushing (not when popping).

## DFS (Depth-First Search)
**What it does:** Goes as deep as possible along a path, then backtracks.
**When to use it:** Path existence, cycle checks, connected components, topological sort base.
**Logic Steps:**
1. Start at a node and mark it visited.
2. Recursively visit each unvisited neighbor.
3. Backtrack when no neighbors remain.
**Time Complexity:** O(V + E)  
**Space Complexity:** O(V) (recursion stack + visited)
**Quick Example:** `0->[1,2], 1->[3]` from `0` → one valid DFS order: `0 1 3 2`
**Key Things to Remember:**
- DFS order is not unique.
- Forgetting visited causes infinite loops in cyclic graphs.

## Dijkstra's Algorithm
**What it does:** Finds shortest distance from one source to all nodes (with non-negative edge weights).
**When to use it:** Routing, maps, network latency, least-cost paths.
**Logic Steps:**
1. Set all distances to INF, source to 0.
2. Repeatedly pick unprocessed node with smallest distance.
3. Relax outgoing edges (`dist[v] = min(dist[v], dist[u] + w)`).
**Time Complexity:** O((V + E) log V) with min-heap  
**Space Complexity:** O(V + E)
**Quick Example:** `0->1(4), 0->2(1), 2->1(2)` from `0` → `dist[1]=3, dist[2]=1`
**Key Things to Remember:**
- Do **not** use with negative weights.
- Greedy choice works only with non-negative edges.

## Floyd-Warshall
**What it does:** Finds shortest paths between **all pairs** of nodes using dynamic programming.
**When to use it:** Dense/small graphs where you need every pair distance.
**Logic Steps:**
1. Start with adjacency matrix as distance matrix.
2. Pick each node `k` as an intermediate.
3. Update `dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])`.
**Time Complexity:** O(V^3)  
**Space Complexity:** O(V^2)
**Quick Example:** `0->1(5), 1->2(3), 0->2(20)` → shortest `0->2 = 8`
**Key Things to Remember:**
- Loop order matters: `k` must be outer loop.
- Use a large `INF` carefully to avoid overflow in additions.

## Topological Sort
**What it does:** Produces a linear order of nodes in a DAG so every directed edge `u->v` appears with `u` before `v`.
**When to use it:** Task scheduling, prerequisites, dependency resolution.
**Logic Steps (DFS version):**
1. Run DFS from every unvisited node.
2. After finishing a node, push it to stack/order.
3. Reverse finish order (or pop stack) to get topological order.
**Time Complexity:** O(V + E)  
**Space Complexity:** O(V)
**Quick Example:** `5->0, 5->2, 4->0, 4->1, 2->3, 3->1` → one order: `5 4 2 3 1 0`
**Key Things to Remember:**
- Works only for DAGs.
- If cycle exists, topological order is impossible.

## Prim's Algorithm (MST)
**What it does:** Grows one minimum spanning tree by always taking the cheapest edge that connects a new node.
**When to use it:** Building low-cost connected networks (roads, cables, pipelines).
**Logic Steps:**
1. Start from any node (usually 0), key[source]=0.
2. Repeatedly pick node with smallest key not in MST.
3. Update keys of its neighbors with smaller edge weights.
**Time Complexity:** O(V^2) with matrix, O(E log V) with heap  
**Space Complexity:** O(V) (+ graph storage)
**Quick Example:** Graph edges `(0-1:2, 1-2:3, 1-4:5, 0-3:6, ...)` → MST cost `16`
**Key Things to Remember:**
- Prim builds from one connected component.
- Check `!inMST[v]` before key updates.

## Kruskal's Algorithm (MST)
**What it does:** Sorts edges by weight and keeps adding the next lightest edge that does not form a cycle.
**When to use it:** Sparse graphs and edge-list-based input.
**Logic Steps:**
1. Sort all edges by weight ascending.
2. Use Union-Find to track connected components.
3. Add edge if endpoints are in different sets; union them.
**Time Complexity:** O(E log E)  
**Space Complexity:** O(V + E)
**Quick Example:** Sorted edges `(2,3,5,6,...)` → pick non-cycling edges until `V-1` edges chosen.
**Key Things to Remember:**
- Cycle check must be Union-Find (fast).
- Stop after selecting `V-1` edges.

## Bellman-Ford
**What it does:** Finds single-source shortest paths even when edge weights can be negative.
**When to use it:** Graphs with negative edges; detecting negative cycles.
**Logic Steps:**
1. Set all distances INF, source=0.
2. Relax all edges exactly `V-1` times.
3. One extra pass: if any edge still relaxes, negative cycle exists.
**Time Complexity:** O(V * E)  
**Space Complexity:** O(V)
**Quick Example:** `0->1(1), 1->2(-1), 0->2(4)` from `0` → `dist[2]=0`
**Key Things to Remember:**
- Slower than Dijkstra but handles negative weights.
- A negative cycle means shortest path is undefined.

## Category: Backtracking

## N-Queens
**What it does:** Places N queens on an N×N board so no two queens attack each other.
**When to use it:** Constraint satisfaction and recursive search practice.
**Logic Steps:**
1. Place one queen per row.
2. For each row, try every column and keep only safe moves.
3. Recurse to next row; if stuck, backtrack and try another column.
**Time Complexity:** O(N!) (worst case)  
**Space Complexity:** O(N)
**Quick Example:** `N=4` → `2` valid arrangements
**Key Things to Remember:**
- Safety check = same column or diagonal.
- Always undo choices while backtracking.

## TSP (Backtracking)
**What it does:** Tries all tours from a start city and keeps the minimum total cycle cost.
**When to use it:** Small-size route optimization where exact answer is needed.
**Logic Steps:**
1. Start at city 0 and mark it visited.
2. Recursively try each unvisited city and add travel cost.
3. When all cities are visited, add return edge to city 0 and update minimum.
**Time Complexity:** O((V-1)!)  
**Space Complexity:** O(V)
**Quick Example:** 4-city matrix → minimum tour cost `80`
**Key Things to Remember:**
- Must include return edge to start city.
- Works for small inputs only (explodes quickly).
