---
tags:
 - Medium
---

https://leetcode.com/problems/smallest-subsequence-of-distinct-characters

## Problem Understanding

Given a string `s`, return the **lexicographically smallest** subsequence that contains every distinct character in `s` **exactly once**. Order must stay a subsequence of `s` (you can only drop characters, not rearrange freely).

Same idea as [Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/).

## Key Insight: Monotonic Stack

Build the answer in a stack that stays **non-decreasing** in lexicographic order when it is safe to do so:

- Prefer a **smaller** character earlier in the result.
- You may **pop** a larger character from the stack only if that character still appears **later** in `s` (so you can pick it again).
- Never include a character that is **already** in the stack (each letter once).

## Algorithm

1. **`count`**: frequency of every character in `s` (remaining occurrences as we scan).
2. **`stack`**: current candidate answer.
3. **`seen`**: characters currently in the stack.
4. For each `char` in `s`:
   - If `char` is **not** in `seen`:
     - While the top of the stack is **greater than** `char` **and** that top character still has remaining count (`count[stack[-1]] > 0`), pop it and remove it from `seen`.
     - Push `char` and add it to `seen`.
   - Always decrement `count[char]` (this character has been consumed in the scan).
5. Join the stack into a string.

## Why This Solution Works

- Decrementing `count` as you go means `count[c] > 0` means “`c` still appears later,” so popping `c` is safe.
- Skipping characters already in `seen` enforces uniqueness.
- Popping a larger letter when a smaller one arrives (and the larger one can return later) greedily improves lexicographic order without losing any required letter.

## Layman Explanation

Walk through the string once and keep a “best so far” answer on a stack. When you see a new letter that is smaller than the last letter you kept, ask: can I throw away that larger letter for now? Only if it shows up again later. If yes, remove it and put the smaller letter instead. If a letter is already in your answer, skip duplicates. At the end, the stack is the smallest unique subsequence.

Example: `s = "bcabc"`

- `b` → stack `['b']`
- `c` → stack `['b', 'c']`
- `a` → can pop `c` and `b` (both appear again) → stack `['a']`
- `b` → stack `['a', 'b']`
- `c` → stack `['a', 'b', 'c']` → `"abc"`

## Solution

```python
class Solution:
    def smallestSubsequence(self, s: str) -> str:
        stack = []
        count = Counter(s)
        seen = set()
        for char in s:
            if char not in seen:
                while stack and stack[-1] > char and count[stack[-1]] > 0:
                    seen.remove(stack.pop())
                seen.add(char)
                stack.append(char)
            count[char] -= 1
        return ''.join(stack)

# Time Complexity: O(n)
#   - Counter build: O(n)
#   - Each character is pushed and popped at most once: O(n)
# Space Complexity: O(1)
#   - For lowercase English letters, stack / seen / Counter hold at most 26 keys
```
