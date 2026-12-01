---
tags:
 - Medium
---

https://leetcode.com/problems/count-the-number-of-complete-components

## Problem Understanding

You are given an undirected graph with `n` vertices (`0` to `n - 1`) and a list of `edges`. A **connected component** is complete if every pair of vertices in that component has an edge between them (the component is a clique). Return how many connected components are complete.

A component with size `sz` is complete iff it has exactly `sz * (sz - 1) // 2` edges.

## Solution Approach

Use **Union-Find** while tracking both **component size** and **edge count** per root:

1. **`par`**: parent of each node (initially itself).
2. **`size`**: size of the component rooted at that node.
3. **`edge`**: number of edges inside the component rooted at that node.
4. **`union(x, y)`**:
   - If `x` and `y` are already in the same component, this edge is internal → increment that root’s `edge` by `1`.
   - Otherwise merge by size: attach the smaller root under the larger, add sizes, and set the new root’s edge count to `edge[par_x] + edge[par_y] + 1` (all old edges plus the new linking edge).
5. **`find`**: path-compressed find of the root.
6. After processing all edges, for each root (`find(node) == node`), check whether `edge[node] == size[node] * (size[node] - 1) // 2`. If yes, count it.

Isolated vertices are complete components of size `1` (need `0` edges).

## Why This Solution Works

- Union-Find partitions the graph into connected components.
- Tracking edges at the root keeps an accurate edge total through merges and same-component edges.
- Completeness is exactly “edge count equals the number of pairs,” so the formula check is necessary and sufficient.

## Layman Explanation

Group nodes into friend circles with Union-Find, and keep a running tally of how many links each circle has. A circle is “complete” when everyone in it is directly connected to everyone else — for `k` people that means exactly `k * (k - 1) / 2` links. Count how many circles hit that exact number.

## Solution

```python
class Solution:
    def countCompleteComponents(self, n: int, edges: List[List[int]]) -> int:
        par = list(range(n))
        edge = [0] * n
        size = [1] * n

        def union(x, y):
            par_x = find(x)
            par_y = find(y)
            if par_x == par_y:
                edge[par_x] += 1
                
            else:
                if size[par_y] > size[par_x]:
                    par_x, par_y = par_y, par_x
                par[par_y] = par_x    
                size[par_x] += size[par_y]
                edge[par_x] += edge[par_y] + 1

        def find(x):
            if x != par[x]:
                par[x] = find(par[x])
            return par[x]
        
        for u, v in edges:
            union(u, v)

        ans = 0
        for node in range(n):
            if find(node) == node:
                sz = size[node]
                needed = sz * (sz - 1) // 2
                if edge[node] == needed:
                    ans += 1

        return ans

# Time: O(n + m * α(n)) — m edges with union/find; one pass over n nodes to check roots.
# Space: O(n) — parent, size, and edge arrays.
```
