---
tags:
 - Medium
---

https://leetcode.com/problems/path-with-maximum-probability

## Problem understanding

Given an undirected graph with `n` nodes, where each edge has a success probability, find the path from `start_node` to `end_node` with the highest **product** of edge probabilities. Return `0` if no path exists. Answers within `1e-5` are accepted.

## Key idea

This is Dijkstra, but with a product instead of a sum, and a **max** instead of a min.

- Every probability is in `[0, 1]`, so extending a path never increases its value. This is the same property as non-negative weights in normal Dijkstra, so the greedy argument holds.
- Python's `heapq` is a min-heap, so push `-prob` to pop the largest probability first.

## How and why it works

1. Build an adjacency list with `(prob, neighbour)` for both directions.
2. `max_prob[i]` is the best probability found so far for reaching node `i`. Start with `max_prob[start_node] = 1.0` and everything else `0.0`.
3. Pop the node with the highest probability. If it is already in `visited`, it is a stale heap entry from an earlier, worse push, so skip it.
4. Add the node to `visited` **when it is popped**, not when it is pushed. A node's probability is only final when it is popped.
5. If the node is `end_node`, return its probability.
6. Otherwise try to improve each neighbour with `cur_prob * edge_prob`. If it beats `max_prob[neighbour]`, update it and push it.
7. If the heap empties without reaching `end_node`, return `0.0`.

Marking nodes visited at push time is a common bug. A node first discovered through a weak edge would then never be improved by a better path found later. For example, with edges `0-1` (`0.5`), `1-2` (`0.5`), `0-2` (`0.2`), node `2` would be locked in at `0.2` instead of `0.25`.

## Layman explanation

Imagine each road has a chance of getting you through safely. You want the route with the best overall chance, which is the chances multiplied together. Always explore the safest route found so far. The first time that route reaches the destination, no other route can be safer, because every extra road can only lower the chance.

## Why not log probabilities?

Taking logs turns the product into a sum, `-log(p) >= 0`, and makes this a standard shortest-path problem. That is useful for Bellman-Ford or when avoiding underflow matters. Here the tolerance is `1e-5`, and floating-point error from direct multiplication is far below it, so plain multiplication works.

## Complexity

- **Time:** `O((V + E) log V)`, where `V = n` and `E = len(edges)`. Each edge can cause a heap push, and each push or pop costs `O(log V)`.
- **Space:** `O(V + E)` for the adjacency list, `max_prob`, `visited` and the heap.

```python
from collections import defaultdict
import heapq

class Solution:
    def maxProbability(self, n: int, edges: list[list[int]], succProb: list[float], start_node: int, end_node: int) -> float:
        graph = defaultdict(list)
        for i, (u, v) in enumerate(edges):
            graph[u].append((succProb[i], v))
            graph[v].append((succProb[i], u))

        max_prob = [0.0] * n
        max_prob[start_node] = 1.0

        heap = [(-1.0, start_node)]
        visited = set()

        while heap:
            cur_prob, node = heapq.heappop(heap)

            if node in visited:      # stale entry, node already finalized
                continue
            visited.add(node)        # finalized when popped, not when pushed

            if node == end_node:
                return -cur_prob

            for neighbour_prob, neighbour_node in graph[node]:
                if neighbour_node in visited:
                    continue
                new_prob = -cur_prob * neighbour_prob
                if new_prob > max_prob[neighbour_node]:
                    max_prob[neighbour_node] = new_prob
                    heapq.heappush(heap, (-new_prob, neighbour_node))

        return 0.0
```
