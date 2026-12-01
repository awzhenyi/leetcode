---
tags:
 - Easy
---

https://leetcode.com/problems/trionic-array-i/description

## Problem Understanding

You are given an array `nums`. The array is **trionic** if it has exactly three segments in order:

1. **Strictly increasing** segment (from the start)
2. **Strictly decreasing** segment (after the first peak)
3. **Strictly increasing** segment again (after the valley)

So the shape is **up → down → up** over the **entire** array. Each segment must have at least one element, and no two adjacent elements may be equal (strict comparisons). The task is to return whether the **whole** array is trionic.

For example, `[1, 3, 5, 4, 2, 6]` is trionic: up `[1,3,5]`, down `[5,4,2]`, up `[2,6]`. An array like `[1, 2]` is not (no down-then-up), and `[1, 2, 1]` is not (the last segment has only one element but we need a valid third “up” segment that actually increases).

## Solution Approach

The solution does a **single left-to-right pass** and tracks three indices:

1. **First increasing segment**: Walk while `nums[i - 1] < nums[i]`; when we stop, `p = i - 1` is the **peak** (last index of the first up segment).
2. **Decreasing segment**: From there, walk while `nums[i - 1] > nums[i]`; when we stop, `q = i - 1` is the **valley** (last index of the down segment).
3. **Second increasing segment**: Walk while `nums[i - 1] < nums[i]` again; when we stop, `flag = i - 1` is the last index of the second up segment.

The array is trionic if and only if:

- `p != 0`: the first increasing part has at least two elements (so there is a real “up” before the peak).
- `q != p`: the decreasing part has at least one element (peak and valley are different).
- `flag == n - 1`: we consumed the entire array in the third phase (the last segment reaches the end).
- `flag != q`: the second increasing part has at least one element (valley and end are different).

So we need at least: one up segment (length `>= 2`), one down segment (length `>= 1`), one final up segment (length `>= 1`), and no leftover elements.

## Why This Solution Works

- A trionic array has a unique shape: one peak, one valley, and the rest determined by strict comparisons. A single pass is enough to detect that shape.
- The three `while` loops exactly partition the array into the first increase, the decrease, and the second increase. If the array is trionic, we will finish at `i == n` and `flag == n - 1`.
- The four conditions ensure: (1) we don’t start with an empty or single-element “first increase”, (2) we have a non-empty drop from peak to valley, (3) we cover the whole array, and (4) we have a non-empty final increase. Any violation means the array is not trionic.

## Layman Explanation

Imagine a path that goes up a hill, down into a valley, then up again. The array is trionic if it does exactly that: values go strictly up, then strictly down, then strictly up, and we use every element. The code walks through the array once, finds where the first “up” ends (peak), where the “down” ends (valley), and where the second “up” ends. It then checks that we have real up/down/up segments and that we reached the end of the array.

## Solution

```python
class Solution:
    def isTrionic(self, nums: List[int]) -> bool:
        n = len(nums)
        i = 1

        while i < n and nums[i - 1] < nums[i]:
            i += 1
        p = i - 1

        while i < n and nums[i - 1] > nums[i]:
            i += 1
        q = i - 1

        while i < n and nums[i - 1] < nums[i]:
            i += 1
        flag = i - 1

        return p != 0 and q != p and flag == n - 1 and flag != q

# Time: O(n) — one pass over nums; each index visited at most once.
# Space: O(1) — only a few variables (i, p, q, flag, n).
```
