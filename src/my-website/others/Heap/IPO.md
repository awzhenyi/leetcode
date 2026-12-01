---
tags:
 - Hard
---

https://leetcode.com/problems/ipo

## Problem Understanding

You start with capital `w` and may finish at most `k` projects. Project `i` needs capital `capital[i]` to start and adds profit `profits[i]` to your capital when finished. Choose up to `k` distinct projects to maximize final capital.

## Solution Approach

Greedy: at each step, among projects you can afford (`capital[i] <= w`), pick the one with the **largest profit**.

1. Put all projects in a **max-heap** keyed by profit: `(-p, i)`.
2. Repeat while `k > 0` and the heap is non-empty:
   - Pop projects you **cannot** afford (`capital[index] > w`) into a temporary list.
   - If nothing remains, no affordable project exists → stop.
   - Pop the top (highest profit among remaining), add that profit to `w`, decrement `k`.
   - Push the temporarily removed projects back onto the heap.
3. Return `w`.

## Why This Solution Works

- Capital only increases, so unlocking more projects later is always better served by taking the biggest profit now among currently affordable ones.
- The max-heap always exposes the best profit still in the pool; temporarily removing unaffordable projects leaves only candidates you can start.
- Restoring the temp list keeps those projects available for later rounds once `w` grows.

## Layman Explanation

You have a budget and a list of projects, each with a buy-in cost and a payout. Up to `k` times, look at every project you can currently afford and take the one that pays the most. That payout raises your budget so maybe next round you can unlock something better. Repeat until you hit `k` projects or nothing left is affordable.

## Solution

```python
class Solution:
    def findMaximizedCapital(self, k: int, w: int, profits: List[int], capital: List[int]) -> int:
        heap = [(-p, i) for i, p in enumerate(profits)]
        heapq.heapify(heap)   
        while k > 0 and heap:
            temp = []
            while heap and capital[heap[0][1]] > w:
                temp.append(heapq.heappop(heap))
            if not heap:
                break
            pick = heapq.heappop(heap)
            print(pick)
            w += -pick[0]
            k -= 1
            for item in temp:
                heapq.heappush(heap, item)
        return w

# Time: O(k * n log n) — up to k rounds; each may pop/push many heap entries.
# Space: O(n) — heap and temporary list.
```
