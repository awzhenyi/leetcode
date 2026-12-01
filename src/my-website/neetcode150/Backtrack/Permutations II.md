---
tags:
 - Medium

sidebar_position: 6
---

https://leetcode.com/problems/permutations-ii/

## Problem understanding

Same as **Permutations I**, but `nums` may contain **duplicates**. You must return **all unique permutations**—each distinct ordering exactly once (no repeated rows in the output).

## How and why this solution works

You still build a permutation left to right with backtracking: when `accum` has length `n`, save a copy and return.

**Sort first** so equal values sit next to each other. That lets you reason about “duplicate indices” as a group.

**`used[i]`** marks whether index `i` is already in the current partial permutation (since values can repeat, you track **positions**, not just values).

**Skip duplicates without changing the code shape:** for `i > 0`, if `nums[i] == nums[i-1]` and **`used[i-1]` is false**, skip `i`. In words: for identical values in sorted order, only try the **second** copy after the **first** copy has been chosen on this path. Otherwise you would build the same multiset of picks in a different index order and get the same permutation twice.

The `used[i]` check avoids reusing the same index; the duplicate rule avoids reusing the same **value pattern** twice.

## Layman explanation

Sort the numbers so repeats are neighbors. When you have two identical numbers, treat them like labeled copies: only pick the “right” copy after the “left” copy is already in your current draft. That way you never count the same arrangement twice. The `used` array is just “which positions are already taken in this draft.”

## Time and space complexity

- **Time:** In the worst case (all distinct), you still explore on the order of **`n!`** leaves, and each full permutation costs **`O(n)`** to copy, so **`O(n · n!)`** is the usual upper bound for this style of backtracking. With many duplicates, **many branches are pruned**, so the real runtime is often much smaller; the worst-case asymptotic bound is still dominated by the all-distinct case.

- **Space (auxiliary):** **`O(n)`** for `accum`, the `used` array, and recursion depth. Storing every unique permutation in the answer needs additional space proportional to **(number of unique permutations) × `n`**, on top of that.

---

1. Sort `nums` and use a `used` array so duplicate values at different indices are handled in a fixed order—skip a duplicate index until the previous equal index is already used on this path.

```python
class Solution:
    def permuteUnique(self, nums: List[int]) -> List[List[int]]:
        nums.sort()
        used = [0] * len(nums)
        permutations = []
        def backtrack(accum):
            nonlocal permutations
            if len(accum) == len(nums):
                permutations.append(accum[:])
                return
            for i in range(len(nums)):
                if used[i] or (i > 0 and nums[i] == nums[i-1] and not used[i - 1]):
                     continue
                accum += [nums[i]]
                used[i] = True
                backtrack(accum)
                used[i] = False
                accum.pop()
        backtrack([])
        return permutations

# Time Complexity: O(N * N!) worst case without duplicate will have N! permutations, in each permutation iterate over N elements
# Space Complexity: O(N) recursion stack space, if considering output then same as time complexity
```
