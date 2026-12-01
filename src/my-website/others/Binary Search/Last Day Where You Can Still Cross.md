---
tags:
 - Hard
---

https://leetcode.com/problems/last-day-where-you-can-still-cross

## Problem Understanding

You have a grid of `row` × `col` (1-indexed). Each day, one more cell becomes water: `cells[i]` gives the cell `(r, c)` that becomes water on day `i + 1` (1-indexed). You can only walk on **land** (cells not yet flooded). Find the **last day** (1-indexed) when you can still walk from the **top row** (row 1) to the **bottom row** (row `row`) using only land cells and 4-directional moves.

## Solution Approach

1. **Binary search on the day index** — We want the largest index `m` (0-based) such that after flooding `cells[0..m]`, a path from top to bottom still exists. That last valid index + 1 is the 1-indexed day to return.
2. **Bounds**: `l = 0`, `r = len(cells) - 1`. While `l < r`: `m = (l + r) // 2`. If we can still cross after flooding up to day `m` (`canCross(m)`), search right: `l = m + 1`. Otherwise search left: `r = m`. Return `l` (which equals the 1-indexed last day we can cross under the invariant that `l - 1` was the last valid index).
3. **`canCross(i)`** — Treat `cells[0..i]` as water. Run **BFS** from every land cell in the top row (row 1). If we can reach any cell in the bottom row (row `row`) without stepping on water or out of bounds, return `True`; else `False`. Use a queue and a visited set; neighbors are 4-directional. Grid is 1-indexed: rows and columns in `[1, row]` and `[1, col]`.

## Why This Solution Works

- “Last day we can cross” is monotone: if we can cross on day `k`, we can cross on any earlier day. So binary search applies: find the largest `m` such that `canCross(m)` is true.
- BFS correctly decides whether a path exists from the top row to the bottom row when only the first `i + 1` cells are water. The rest are land.
- The binary search invariant keeps the last valid day in range; returning `l` gives the 1-indexed day (last valid 0-based index is `l - 1`, so day = `l`).

## Layman Explanation

Each day one more cell turns to water. We binary search on the day: for a given day, we flood that many cells and run a BFS from the top. If we can still reach the bottom, we try a later day; otherwise we try an earlier day. The last day for which BFS succeeds is the answer.

## Solution

```python
class Solution:
    def latestDayToCross(self, row: int, col: int, cells: List[List[int]]) -> int:
        def canCross(i):
            water = set((r, c) for r, c in cells[:i + 1])
            visited = set()
            queue = collections.deque()
            for c in range(col):
                if (1, c + 1) not in water:
                    queue.append((1, c + 1))
                    visited.add((1, c + 1))
            while queue:
                r, c = queue.popleft()
                if r == row:
                    return True
                for _r, _c in ([r - 1, c], [r + 1, c], [r, c - 1], [r, c + 1]):
                    if 1 <= _r <= row and 1 <= _c <= col and (_r, _c) not in water and (_r, _c) not in visited:
                        visited.add((_r, _c))
                        queue.append((_r, _c))
            return False

        l, r = 0, len(cells) - 1
        while l < r:
            m = (l + r) // 2
            if canCross(m):
                l = m + 1
            else:
                r = m
        return l

# Time: O(log L · (L + R·C)) — L = len(cells), R = row, C = col. Binary search O(log L) iterations; each canCross(m) builds water set O(m) and BFS O(R·C). Sum of set sizes over iterations is O(L); total O(L + log L · R·C).
# Space: O(L + R·C) — water set up to O(L), visited and queue O(R·C).
```
