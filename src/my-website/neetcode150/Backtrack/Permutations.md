---
tags:
 - Medium

sidebar_position: 5
---

https://leetcode.com/problems/permutations/

## Problem understanding

You are given a list of **distinct** integers. A **permutation** is an ordering of **all** elements exactly once. You must return every possible ordering. With `n` distinct elements there are **`n!`** permutations.

## How and why this solution works

You build one permutation left to right in a list `accum`. When `accum` has length `n`, you have a full permutation—save a **copy** (`accum[:]`) and return.

If not done yet, try **every** number from `nums` as the next slot: for each index `i`, skip `nums[i]` if it is already in `accum` (so each value appears at most once). Otherwise append it, recurse to fill the rest, then **pop** the last element so you can try the next choice—classic backtracking.

The recursion tree has `n!` leaves (one per permutation). Along each root-to-leaf path you do `n` append/pop steps; copying at the leaf costs `O(n)` per permutation.

## Layman explanation

Imagine filling `n` empty slots in order. For the first slot you can pick any of the `n` numbers; for the second, any of the remaining `n - 1`; and so on. The code tries each allowed next number, goes deeper until the row is full, records that ordering, then **undoes** the last pick and tries the next option—like exploring every path in a decision tree.

## Time and space complexity

- **Time:** There are **`n!`** permutations. Building and storing each costs **`O(n)`** (length of list, and copy at the base case), so **`O(n · n!)`** is the usual summary for this pattern.

  **Note:** Checking `if nums[i] in accum` scans the current list, so each check is **`O(n)`** in the worst case, which can tighten the bound toward **`O(n² · n!)`**. Using a `set` or a boolean “used” array of length `n` would make each “already used?” check **`O(1)`** and keep the overall time closer to **`O(n · n!)`** without changing the idea of the solution.

- **Space (auxiliary):** Recursion depth **`O(n)`**, plus **`O(n)`** for `accum` (and the implicit stack). The **output** list holding all permutations needs **`O(n · n!)`** space in total; that is separate from the extra memory the algorithm uses while running.

---

1. Loop through all choices; skip values already placed in the current partial permutation.

```python
class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
        permutations = []
        def backtrack(accum):
            nonlocal permutations
            if len(accum) == len(nums):
                permutations.append(accum[:])
                return
            for i in range(len(nums)):
                if nums[i] in accum:
                    continue
                accum += [nums[i]]
                backtrack(accum)
                accum.pop()
        
        backtrack([])
        return permutations
# Time Complexity: O(N * N!)
# Space Complexity: O(N)
```
