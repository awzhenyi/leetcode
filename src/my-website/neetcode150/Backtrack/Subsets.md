---
tags:
 - Medium
sidebar_position: 3
---

https://leetcode.com/problems/subsets/

## Problem understanding

You are given a list of **distinct** integers. A **subset** is any selection of elements (including none or all). The empty set `[]` and the full array are both valid subsets. You must return **all** subsets—there are exactly `2^n` of them when there are `n` elements (each element is either in or out).

**Layman picture:** Each number is like a switch (include it or not). Every combination of switches is one subset. The algorithms below explore those combinations and record each subset; when they reuse one list and mutate it, they save a **copy** at the right time so earlier answers do not change.

---

### Solution 1 — DFS with `path + [nums[i]]` on each recurse

At every recursive call, append the current `path` to the result (so every prefix is a valid subset). Then for each index `i` from `index` onward, recurse with `path + [nums[i]]` and `i + 1` so you only add elements to the right and never reuse the same index in one branch. Using `sorted(nums)` only changes the order subsets are listed, not which subsets appear.

**Complexity:** `O(n · 2^n)` time (there are `2^n` subsets, each built/copying up to `O(n)`). Space for the answer is `O(n · 2^n)`; recursion depth is `O(n)`.

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:        
        def dfs(nums, index, path, res):
            res.append(path)
            for i in range(index, len(nums)):
                dfs(nums, i+1, path+[nums[i]], res)
        res = []
        dfs(sorted(nums), 0, [], res)
        return res

#Time Complexity: O(n * 2^n)
#Space Complexity: O(n * 2^n) for the answer; O(n) recursion depth
```

### Solution 2 — One mutable `path`, append copy to output

Same recursion shape as solution 1, but you mutate a single `path`: `append` before the recursive call, `pop` after (classic backtrack). When you record a subset you must use `path[:]` because `path` is shared and will change.

**Complexity:** Same `O(n · 2^n)` time. Output still `O(n · 2^n)`; extra `O(n)` for `path` and the call stack.

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        output = []
        def backtrack(i, path):
            output.append(path[:])
            for idx in range(i, len(nums)):
                path.append(nums[idx])
                backtrack(idx+1, path)
                path.pop()

        backtrack(0, [])
        return output
# Time Complexity: O(n * 2^n)
# Space Complexity: O(n * 2^n) for the answer; O(n) for path + call stack
```

### Solution 3 — Mutable `accum` (same idea as solution 2)

Same as solution 2, using a list `accum` instead of `path`: extend with `nums[i]`, recurse, then `pop()` to undo. Again `accum[:]` when saving.

**Complexity:** Same as solution 2: `O(n · 2^n)` time, `O(n · 2^n)` for the result plus `O(n)` for `accum` and stack.

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:        
        ans = []
        def dfs(idx, accum):
            nonlocal ans
            ans.append(accum[:])
            for i in range(idx, len(nums)):
                accum += [nums[i]]
                dfs(i+1, accum)
                accum.pop()
        dfs(0, [])
        return ans
# Time Complexity: O(n * 2^n)
# Space Complexity: O(n * 2^n) for the answer; O(n) for accum + call stack
```

### Solution 4 — Include / exclude at each index (binary choice)

At index `i`, recurse twice: first **take** `nums[i]` (push to `subset`, go to `i + 1`), then **undo** and recurse **without** taking it (`dfs(i + 1)`). When `i` reaches `len(nums)`, store `subset.copy()`. This mirrors “each element in or out” directly.

**Complexity:** Still `O(n · 2^n)` time; two branches per level give `2^n` leaves. Space: `O(n · 2^n)` for all stored subsets and `O(n)` for `subset` and recursion depth.

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
        res = []

        subset = []

        def dfs(i):
            if i >= len(nums):
                res.append(subset.copy())
                return
            subset.append(nums[i])
            dfs(i + 1)
            subset.pop()
            dfs(i + 1)

        dfs(0)
        return res

#Time Complexity: O(n * 2^n)
#Space Complexity: O(n * 2^n) for the answer; O(n) for subset + call stack
```
