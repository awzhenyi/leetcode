---
tags:
 - Easy
---

https://leetcode.com/problems/maximum-product-of-two-digits

## Problem Understanding

Given a positive integer `n`, return the maximum product of any two digits in `n`. The same digit may be used twice if it appears more than once (e.g. `22` → `2 * 2 = 4`).

Constraints guarantee `n >= 10`, so there are always at least two digits.

## Solution Approach

The maximum product of two digits is always the product of the **largest** and **second-largest** digits (duplicates allowed when a digit appears twice).

1. Track `top1` (largest) and `top2` (second largest), both starting at `-1`.
2. Peel digits with `n % 10` / `n //= 10`.
3. For each digit:
   - If `digit >= top1`, shift `top1` down to `top2`, then set `top1 = digit` (`>=` keeps equal digits so duplicates work).
   - Else if `digit > top2`, update `top2`.
4. Return `top1 * top2`.

## Why This Solution Works

Among non-negative digits `0`–`9`, the product of any pair is maximized by taking the two biggest values. Scanning digits once is enough; no need to check all pairs.

## Layman Explanation

Look through every digit of the number and remember the biggest and the next-biggest. Multiply those two. That’s always the best product you can get.

## Solution

```python
class Solution:
    def maxProduct(self, n: int) -> int:
        top1 = -1
        top2 = -1

        while n > 0:
            digit = n % 10

            if digit >= top1:
                top2 = top1
                top1 = digit
            elif digit > top2:
                top2 = digit

            n //= 10

        return top1 * top2

# Time: O(log n) — one pass over the digits of n.
# Space: O(1) — only two trackers.
```
