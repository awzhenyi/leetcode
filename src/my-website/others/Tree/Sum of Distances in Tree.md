---
tags:
 - Hard
---

https://leetcode.com/problems/sum-of-distances-in-tree

## Problem understanding

Given an undirected tree with `n` nodes (labelled `0` to `n - 1`) and `n - 1` edges, return an array `answer` where `answer[i]` is the sum of the distances between node `i` and all other nodes.

Constraints: `1 <= n <= 3 * 10^4`.

A BFS from every node costs `O(n^2)`, about `9 * 10^8` operations at the maximum `n`, which is too slow. The target is `O(n)` or `O(n log n)`.

## Key idea: compute the root once, then re-root

- Root the tree at `0`.
- Compute the answer for the root (easy, one bottom-up pass).
- Derive each child's answer from its parent's answer in `O(1)` by "moving the viewpoint" across one edge.

Two arrays are used:

- `count[x]`: number of nodes in the subtree of `x` (rooted at `0`), including `x`.
- `ans[x]`: after pass 1, the sum of distances from `x` to nodes **inside its own subtree**. After pass 2, the full answer.

## How and why it works

**Pass 1 (`dfs`, bottom-up)**

```python
count[node] += count[child]
ans[node]   += ans[child] + count[child]
```

- `count` is the sum of child subtree sizes.
- Every node in a child's subtree is exactly 1 step farther from `node` than from `child`. So that child contributes `ans[child]` plus one extra step for each of its `count[child]` nodes.
- After this pass `ans[0]` is correct, because the root's subtree is the whole tree.

**Pass 2 (`dfs2`, top-down)**

Assume `ans[node]` is already final and move the viewpoint from `node` to its `child`. Cutting the edge between them splits the tree into two groups:

- Child's side: `count[child]` nodes, each now 1 closer, so subtract `count[child]`.
- Parent's side: `n - count[child]` nodes, each now 1 farther, so add `n - count[child]`.

```python
ans[child] = ans[node] - count[child] + n - count[child]
```

`dfs2` visits the parent before its children, so the parent's answer is final when each child uses it. Nothing in the tree is changed and `count[]` is never recomputed. The original rooting at `0` only supplies the group sizes of each cut.

## Dry run

`n = 6`, `edges = [[0,1],[0,2],[2,3],[2,4],[2,5]]`, expected `[8, 12, 6, 10, 10, 10]`.

Pass 1:

| Node | `count` | `ans` | Reason |
|---|---|---|---|
| `1`, `3`, `4`, `5` | `1` | `0` | leaves |
| `2` | `4` | `3` | three leaf children, each adds `0 + 1` |
| `0` | `6` | `8` | child `1` adds `0 + 1`, child `2` adds `3 + 4` |

Pass 2, starting from `ans[0] = 8`:

| Move | Computation | Result |
|---|---|---|
| `0 -> 1` | `8 - 1 + (6 - 1)` | `12` |
| `0 -> 2` | `8 - 4 + (6 - 4)` | `6` |
| `2 -> 3`, `2 -> 4`, `2 -> 5` | `6 - 1 + (6 - 1)` | `10` each |

Result: `[8, 12, 6, 10, 10, 10]`.

## Layman explanation

Stand at the root and add up the total walking distance to everyone. When you step to a neighbouring node, everyone on the side you walk toward saves one step and everyone behind you loses one step. So you can update the total instantly using the two group sizes, instead of recounting from scratch for every node.

## Complexity

- **Time:** `O(n)`. Each pass visits every node and edge once.
- **Space:** `O(n)` for the adjacency list, `count`, `ans` and the recursion stack.

## Things to watch

- A path-shaped tree has recursion depth up to `3 * 10^4`, but Python's default limit is about `1000`, which raises `RecursionError`. Use `sys.setrecursionlimit` or rewrite both passes iteratively.
- `n = 1` has no edges; the answer is `[0]`.
- Use `None` as the root's parent. Node labels are integers, so there is no clash.

```python
from collections import defaultdict

class Solution:
    def sumOfDistancesInTree(self, n: int, edges: list[list[int]]) -> list[int]:
        graph = defaultdict(list)
        for u, v in edges:
            graph[u].append(v)
            graph[v].append(u)

        ans = [0] * n
        count = [1] * n
        def dfs(node, parent):
            for child in graph[node]:
                if child != parent:
                    dfs(child, node)
                    count[node] += count[child]
                    ans[node] += ans[child] + count[child]
        
        def dfs2(node, parent):
            for child in graph[node]:
                if child != parent:
                    ans[child] = ans[node] - count[child] + n - count[child]
                    dfs2(child, node)
        
        dfs(0, None)
        dfs2(0, None)
        return ans
```
