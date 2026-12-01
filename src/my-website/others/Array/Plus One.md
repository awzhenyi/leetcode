---
tags:
 - Easy
---

https://leetcode.com/problems/plus-one

## Problem Understanding

You are given a non-empty array of decimal digits representing a non-negative integer (most significant digit first). Add one to that integer and return the result as an array of digits. No leading zero except for the number 0 itself.

Examples: `[1,2,3]` → `[1,2,4]`; `[9,9]` → `[1,0,0]`.

## Solution Approach

1. **Find the rightmost digit that is not 9** — Scan from right to left with index `i`; while `digits[i] == 9`, decrement `i`. So we stop at the first (rightmost) digit that can be incremented without a carry, or we go past the start (`i < 0`).

2. **Three cases**:
   - **All nines** (`i < 0`): The number is 99...9; adding one gives 100...0. Return `[1]` followed by `len(digits)` zeros.
   - **No carry** (`i == len(digits) - 1`): The last digit is not 9, so we only add 1 to `digits[i]` and return `digits` (in-place).
   - **Carry propagation** (else): Digits from `i+1` to the end were all 9 and become 0; digit at `i` becomes `digits[i] + 1`. Return `digits[:i] + [digits[i] + 1] + [0] * (len(digits) - i - 1)`.

## Why This Solution Works

- Adding one only changes the rightmost non-9 digit and turns all trailing 9s into 0s. Finding that rightmost non-9 in one pass identifies exactly where to increment and how many zeros to append.
- The three branches cover: (1) entire number was 9s → new leading 1 and rest zeros; (2) last digit not 9 → single increment; (3) some trailing 9s → increment at `i`, zeros after.

## Layman Explanation

Add 1 like on paper: start from the right. If the digit is 9, it becomes 0 and you “carry” left. Stop at the first digit that isn’t 9 and add 1 there. If every digit was 9, you get a new 1 at the front and all zeros (e.g. 99 + 1 = 100).

## Solution

```python
class Solution:
    def plusOne(self, digits: List[int]) -> List[int]:
        i = len(digits) - 1
        while i >= 0 and digits[i] == 9:
            i -= 1

        # all digits are 9
        if i < 0:
            return [1] + [0] * len(digits)

        # simple increment, no carry propagation
        if i == len(digits) - 1:
            digits[i] += 1
            return digits

        # carry propagation
        return digits[:i] + [digits[i] + 1] + [0] * (len(digits) - i - 1)

# Time: O(n) — one pass from right to find first non-9; building result O(n) in the all-9 or carry case.
# Space: O(1) when last digit != 9 (in-place); O(n) when all 9s or carry (new list).
```
