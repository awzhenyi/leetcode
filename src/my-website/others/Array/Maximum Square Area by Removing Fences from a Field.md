---
tags:
 - Medium
---

https://leetcode.com/problems/maximum-square-area-by-removing-fences-from-a-field

## Problem Understanding

You have a field of size `m` × `n` (rows 1 to `m`, columns 1 to `n`). There are horizontal fences (between rows) and vertical fences (between columns). By **removing** some fences you can obtain rectangular regions. The task is to choose removals so that one of the regions is a **square**, and return the **maximum possible area** of that square. If no square can be formed, return `-1`. The answer must be returned modulo `10^9 + 7`.

A square requires the same side length in both dimensions. So we need a **horizontal segment length** (distance between two horizontal fence lines, including boundaries) that equals a **vertical segment length** (distance between two vertical fence lines). The maximum such common length, squared, is the answer.

## Solution Approach

1. **Include boundaries** — Append `1` and `m` to `hFences`, and `1` and `n` to `vFences`, so we have all horizontal and vertical “fence” positions (including the field edges).

2. **All horizontal segment lengths** — Build a set of all pairwise differences between horizontal positions: `abs(hFences[i] - hFences[j])` for `i <= j`. These are the possible horizontal side lengths we can get by removing fences.

3. **Maximum common length** — For each pair of vertical positions, compute the length `abs(vFences[i] - vFences[j])`. If this length is in the horizontal set, we can form a square with that side. Track the **maximum** such common length.

4. **Result** — If no common length exists (`max_common == 0`), return `-1`. Otherwise return `(max_common ** 2) % (10**9 + 7)`.

## Why This Solution Works

- Any rectangular region after removals has horizontal side = difference of two horizontal fence positions and vertical side = difference of two vertical fence positions. For a square, these two must be equal. So we need a length that appears in both the set of horizontal segment lengths and the set of vertical segment lengths.
- Taking all pairs of horizontal positions (and vertical positions) gives all achievable segment lengths. The maximum common length gives the largest square area.

## Layman Explanation

The field is divided by horizontal and vertical fences. You can remove some fences to get a rectangle. To get a square, the width and height of that rectangle must be equal. So we list all possible “widths” (distances between horizontal lines) and all possible “heights” (distances between vertical lines). The biggest number that appears in both lists is the side of the largest square we can form; its area (squared, mod `10^9+7`) is the answer.

## Solution

```python
class Solution:
    def maximizeSquareArea(self, m: int, n: int, hFences: List[int], vFences: List[int]) -> int:
        hFences += [1, m]
        vFences += [1, n]
        max_common = 0

        length_set = {
            abs(hFences[i] - hFences[j]) for i in range(len(hFences)) for j in range(i, len(hFences))
        }

        for i in range(len(vFences)):
            for j in range(i + 1, len(vFences)):
                length = abs(vFences[i] - vFences[j])
                if length in length_set:
                    max_common = max(max_common, length)
        
        if max_common == 0:
            return -1
        
        MOD = 10 ** 9 + 7
        return (max_common ** 2) % MOD

# Time: O(H^2 + V^2) — H = len(hFences)+2, V = len(vFences)+2. Set of horizontal lengths O(H^2); vertical double loop O(V^2) with O(1) set lookups.
# Space: O(H^2) — set of horizontal lengths.
```
