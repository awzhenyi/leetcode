---
tags:
 - Easy
---

https://leetcode.com/problems/minimum-time-visiting-all-points

## Problem Understanding

You are given a list of points `[x, y]` on a 2D plane. You must visit them **in order**. In one second you can move 1 unit in any of the 8 directions (up, down, left, right, or any diagonal) or stay. Find the **minimum total time** (in seconds) to visit all points in the given order.

## Solution Approach

Between two consecutive points, the minimum time is the **Chebyshev distance** (L∞): `max(|Δx|, |Δy|)`. Reason: you can move diagonally, so in one second you reduce both the horizontal and vertical gap by 1. The limiting factor is the larger of the two gaps; the smaller one is “used up” by diagonal moves. So the time from `(prev_x, prev_y)` to `(curr_x, curr_y)` is `max(|prev_x - curr_x|, |prev_y - curr_y|)`.

**Algorithm**: Initialize `time = 0`. For each consecutive pair of points (from index 1 to the end), add `max(|prev_x - curr_x|, |prev_y - curr_y|)` to `time`. Return `time`.

## Why This Solution Works

- Moving diagonally covers one unit of both x and y in one second. So the minimum seconds between two points is at least the time to cover the larger of the horizontal or vertical distance; the other dimension is covered along the way. Hence the cost is exactly `max(|Δx|, |Δy|)`.
- Visiting points in order and summing these costs gives the minimum total time, since each segment is minimized and there is no shorter path that respects the order.

## Layman Explanation

You can move one step diagonally in one second. So going from one point to the next takes as many seconds as the “longer” of the horizontal or vertical distance—you use diagonal steps until one coordinate matches, then straight steps for the rest. Add that for each consecutive pair of points to get the total time.

## Solution

```python
class Solution:
    def minTimeToVisitAllPoints(self, points: List[List[int]]) -> int:
        time = 0
        for i in range(1, len(points)):
            prev_x, prev_y = points[i - 1]
            curr_x, curr_y = points[i]
            time += max(abs(prev_x - curr_x), abs(prev_y - curr_y))
        return time

# Time: O(n) — one pass over the list of points; O(1) per pair.
# Space: O(1) — a few variables.
```
