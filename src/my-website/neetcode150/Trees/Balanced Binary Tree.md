---
tags:
 - Easy
---

https://leetcode.com/problems/balanced-binary-tree/

1. A tree is balanced if, at **every** node, the heights of the left and right subtrees differ by at most 1.
2. Let the recursion return a single number: the **height** of the subtree, or `-1` if the subtree is **unbalanced**. `-1` acts as a sentinel because a real height is never negative.
3. Base case: `if not node`, return `0`. An empty tree is balanced with height 0.
4. Compute `left = getHeight(node.left)`. If `left == -1`, return `-1` immediately (early stop), so we never visit the right subtree.
5. Do the same for `right = getHeight(node.right)`.
6. If `abs(left - right) > 1`, this node is unbalanced, so return `-1`.
7. Otherwise return the height `1 + max(left, right)`.
8. The tree is balanced if `getHeight(root) != -1`.

**Why this is better than returning `[isBalanced, height]`**
- One return value instead of a pair, so no list allocation or indexing at every node.
- The `-1` is passed straight up the call stack, so the first imbalance found stops all remaining recursion. This is an early exit, instead of always visiting every node.
- No shared state is needed (no `nonlocal` flag).

```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right
class Solution:
    def isBalanced(self, root: Optional[TreeNode]) -> bool:
        # returns the height of the subtree, or -1 if the subtree is unbalanced
        def getHeight(node):
            if not node:
                return 0
            left = getHeight(node.left)
            if left == -1:
                return -1
            right = getHeight(node.right)
            if right == -1:
                return -1
            if abs(left - right) > 1:
                return -1
            return 1 + max(left, right)

        return getHeight(root) != -1
# Time Complexity: O(N), each node is visited at most once (worst case when the tree is balanced)
# Space Complexity: O(H), recursion stack where H is the height of the tree (O(N) worst case for a skewed tree)
```
