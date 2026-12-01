---
tags:
 - Medium
---

https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency

## Problem Understanding

Given an integer array `nums` and an integer `k`, find the maximum length of a contiguous subarray in which every distinct value appears at most `k` times.

## Key Insight: Sliding Window with Frequencies

Maintain a window `[l, r]` that is always valid:

- `count[value]` stores how often each value appears in the current window.
- Adding `nums[r]` can only make `nums[r]` exceed the allowed frequency.
- If `count[nums[r]] > k`, move `l` right and remove values from the frequency map until the window is valid again.
- Once valid, use its length to update the answer.

## Why This Solution Works

Before extending the window, every value appears at most `k` times. Adding `nums[r]` changes only the frequency of that one value, so it is the only value that can violate the rule. Moving `l` right removes elements until its frequency is at most `k` again.

After the shrinking loop, `[l, r]` is the longest valid window that ends at `r`, because moving `l` any farther would only make it shorter. Checking every `r` therefore finds the overall longest valid subarray.

## Layman Explanation

Imagine placing numbers into a basket from left to right. The basket may hold at most `k` copies of any number. When adding a number creates one too many copies, remove numbers from the left side until that extra copy is gone. Each time the basket follows the rule, record its size.

## Complexity

- Time: `O(n)`, because each element enters the window once and leaves it at most once.
- Space: `O(n)` in the worst case for the frequency map.

## Solution

```python
class Solution:
    def maxSubarrayLength(self, nums: List[int], k: int) -> int:
        l = 0
        maxlen = 0
        count = defaultdict(int)
        for r, num in enumerate(nums):
            while count[num] == k:
                maxlen = max(maxlen, r - l)
                count[nums[l]] -= 1
                l += 1
            count[num] += 1
        return max(r - l + 1, maxlen)
```
