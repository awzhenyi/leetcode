---
tags:
 - Medium
---

Customized variant of [834. Sum of Distances in Tree](https://leetcode.com/problems/sum-of-distances-in-tree). See also [863. All Nodes Distance K in Binary Tree](https://leetcode.com/problems/all-nodes-distance-k-in-binary-tree), which uses the same parent-map idea.

## Problem understanding

Given the `root` of a binary tree (`TreeNode` with `left` and `right`, no parent pointer) and a `target` node in that tree, return the sum of the distances from `target` to every other node. Distance is the number of edges on the path between two nodes.

How it differs from 834:

- The input is a `TreeNode` binary tree, not an edge list, so there is no adjacency list. You can only walk downward unless you build parent links.
- Only **one** node's answer is needed, not an array for every node.

Example: node `0` has children `1` and `2`, and node `2` has children `3` and `4`. With `target = 2`, the distances are `0:1`, `1:2`, `3:1`, `4:1`, so the answer is `5`.

## Key observation

With one target, you do not need the full re-rooting for every node. There are two clean approaches:

1. **Parent map + BFS (simplest):** treat the tree as an undirected graph by recording each node's parent, then BFS from `target` and add up the depths.
2. **Re-root along the path (connects to 834):** compute subtree sizes and "distance sums inside the subtree" once, then walk from `root` down to `target`, applying the 834 formula once per edge on that path.

If the interviewer asks for the answer for **every** node, approach 2 extended to all nodes is the `O(n)` answer, and BFS from every node would be `O(n^2)`.

## Approach 1: parent map + BFS

1. Walk the tree once and store `parent[child] = node`. This gives every node an "up" edge.
2. BFS from `target`. The neighbours of a node are `left`, `right` and `parent`.
3. Keep a `seen` set so the BFS never walks back.
4. Add each node's BFS depth to a running total.

BFS visits nodes in order of distance, so the depth at which a node is first reached is its true distance.

## Approach 2: re-root along the root-to-target path

1. Post-order DFS stores, for each node, `size[node]` (nodes in its subtree) and `down[node]` (sum of distances from `node` to nodes inside its subtree).
   - `size[node] = 1 + size[left] + size[right]`
   - `down[node] = down[left] + size[left] + down[right] + size[right]`
2. The root's full answer is `down[root]`, since its subtree is the whole tree. Call it `total`.
3. Walk from the root toward the target. When moving to `child`, update with the 834 formula:
   - `total = total - size[child] + (n - size[child])`
   - The `size[child]` nodes on the child's side get 1 closer, and the other `n - size[child]` nodes get 1 farther.
4. When you reach `target`, `total` is the answer.

Only the nodes on the path from the root to the target are touched in step 3, so it is an `O(h)` walk after the `O(n)` preprocessing.

## Dry run (both approaches)

Tree: `0` has children `1` and `2`; `2` has children `3` and `4`. `n = 5`, `target = 2`, expected `5`.

BFS from `2`:

| Step | Pop (node, depth) | Total so far | Push |
|---|---|---|---|
| 1 | `(2, 0)` | `0` | `3`, `4`, `0` at depth `1` |
| 2 | `(3, 1)` | `1` | nothing new |
| 3 | `(4, 1)` | `2` | nothing new |
| 4 | `(0, 1)` | `3` | `1` at depth `2` |
| 5 | `(1, 2)` | `5` | nothing new |

Re-root:

| Node | `size` | `down` |
|---|---|---|
| `1`, `3`, `4` | `1` | `0` |
| `2` | `3` | `2` |
| `0` | `5` | `0 + 1 + 2 + 3 = 6` |

Here `down[0] = down[1] + size[1] + down[2] + size[2]`.

Start with `total = down[0] = 6`. Move `0 -> 2`: `6 - 3 + (5 - 3) = 5`, which matches the expected answer.

## Test plan

| Case | Input | Expected |
|---|---|---|
| Happy path | the example above, `target = 2` | `5` |
| Target is root | same tree, `target = 0` | `1 + 1 + 2 + 2 = 6` |
| Target is a leaf | same tree, `target = 1` | `0:1`, `2:2`, `3:3`, `4:3` so `9` |
| Single node | one node, target is that node | `0` |
| Skewed tree | chain `0 - 1 - 2 - 3`, `target = 0` | `1 + 2 + 3 = 6` |

## Layman explanation

Imagine standing at the target and asking everyone how far they are. Because a tree node only knows its children, first give every node a link to its parent so you can walk in any direction, then walk outward level by level and add up the steps. The second approach does the same thing without building those links: it works out the total from the root's point of view once, then adjusts that total for each step you take down toward the target.

## Complexity

- **Approach 1:** Time `O(n)`. Space `O(n)` for the parent map, `seen` set and queue.
- **Approach 2:** Time `O(n)`. Space `O(n)` for the `size` and `down` maps, plus `O(h)` recursion.
- A recursive version can hit Python's recursion limit on a skewed tree with `n` near `3 * 10^4`. Use an iterative traversal if that is a concern.

## Follow-ups

- Answers for **every** node: do approach 2 for all nodes (the 834 solution), which is `O(n)`.
- Many different targets on the same tree: precompute `size` and `down` once, then reuse the path walk for each target.
- `target` given by value instead of by node: find it with one DFS first.
- Weighted edges: BFS no longer works, so use Dijkstra, or carry weights in the re-rooting formula.

```python
from collections import deque
from typing import Optional

# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    # Approach 1: parent map + BFS from target
    def sumDistancesBFS(self, root: Optional[TreeNode], target: TreeNode) -> int:
        parent = {root: None}
        stack = [root]
        while stack:
            node = stack.pop()
            for child in (node.left, node.right):
                if child:
                    parent[child] = node
                    stack.append(child)

        seen = {target}
        queue = deque([(target, 0)])
        total = 0
        while queue:
            node, dist = queue.popleft()
            total += dist
            for nxt in (node.left, node.right, parent[node]):
                if nxt and nxt not in seen:
                    seen.add(nxt)
                    queue.append((nxt, dist + 1))
        return total

    # Approach 2: re-root from root down to target using subtree sizes
    def sumDistancesReroot(self, root: Optional[TreeNode], target: TreeNode) -> int:
        size, down = {}, {}

        def dfs(node):
            if not node:
                return 0, 0
            left_size, left_down = dfs(node.left)
            right_size, right_down = dfs(node.right)
            size[node] = 1 + left_size + right_size
            down[node] = left_down + left_size + right_down + right_size
            return size[node], down[node]

        dfs(root)
        n = size[root]

        def walk(node, total):
            if node is target:
                return total
            for child in (node.left, node.right):
                if child:
                    # child's side gets 1 closer, the rest gets 1 farther
                    res = walk(child, total - size[child] + (n - size[child]))
                    if res is not None:
                        return res
            return None

        return walk(root, down[root])

# Time Complexity: O(n) for both approaches
# Space Complexity: O(n) for the maps / queue, plus O(h) recursion for approach 2
```
