---
tags:
 - Easy
---

https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores

## Problem Understanding

You are given an array `nums` (e.g., scores) and an integer `k`. You must pick **exactly** `k` elements from the array. The **difference** for that set is (maximum of the chosen elements) − (minimum of the chosen elements). Return the **minimum possible difference** over all choices of `k` elements.

## Solution Approach

1. **Sort** `nums` — So we can consider “windows” of consecutive values. In sorted order, the smallest range among `k` numbers is achieved when those `k` numbers are **consecutive** in the sorted array (any gap can only increase the range).

2. **Fixed-size window** — For each ending index `i` with `i >= k - 1`, the window of `k` consecutive elements is `nums[i - k + 1]` to `nums[i]`. The difference for that window is `nums[i] - nums[i - k + 1]` (max − min in the window).

3. **Answer** — Return the minimum of these differences: `min(nums[i] - nums[i - k + 1] for i in range(k - 1, len(nums)))`.

## Why This Solution Works

- Sorting doesn’t change the set of possible “choose k” subsets; it only reorders. The minimum difference over all subsets of size `k` is the same.
- For a sorted array, the subset of `k` elements with the smallest range is always `k` consecutive elements. So we only need to check every contiguous window of size `k` and take the minimum of their ranges.

## Layman Explanation

Sort the list. The best way to pick `k` numbers with the smallest spread is to pick `k` numbers that sit next to each other in the sorted list. Slide a window of size `k` from left to right and take the smallest “last − first” in that window.

## Solution

```python
class Solution:
    def minimumDifference(self, nums: List[int], k: int) -> int:
        nums.sort()
        return min( nums[i] - nums[i - k + 1] for i in range(k - 1, len(nums)))

# Time: O(n log n) — sorting dominates; one pass over windows O(n).
# Space: O(1) if sort is in-place; O(n) for the generator if materialized (min consumes one at a time, so O(1) extra).
```
