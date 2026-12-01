---
tags:
 - Medium
---

https://leetcode.com/problems/the-earliest-moment-when-everyone-become-friends

## Problem Understanding

You have `n` people (labeled `0` to `n - 1`) and a list of `logs`. Each log is `[timestamp, person_i, person_j]` meaning at that timestamp `person_i` and `person_j` became friends. Friendship is transitive: if A–B and B–C are friends, then A, B, C are in the same group. The task is to find the **earliest timestamp** at which **everyone** belongs to one connected friend group. If that never happens, return `-1`.

## Solution Approach

1. **Sort logs by time** — Process events in chronological order so we know the first moment when a condition is met.
2. **Union-Find (Disjoint Set Union)** — Maintain connected components as we process each log:
   - `parent[i]`: representative of the component containing person `i`
   - `size[i]`: size of the component whose root is `i` (used for union by size)
   - For each log `(t, x, y)`: union `x` and `y`; if the size of the resulting component equals `n`, everyone is connected at time `t` → return `t`.
3. **Return `-1`** if after processing all logs no single component has size `n`.

Union uses **union by size**: attach the smaller tree under the larger one so find remains efficient.

## Why This Solution Works

- Processing logs in sorted order guarantees we return the **earliest** time when the condition holds.
- Union-Find correctly maintains connectivity: after each union, the component containing both people is updated, and we track the size of the component we merge into. When that size reaches `n`, every person is in that one component.
- Returning the timestamp the first time `connected == n` gives the earliest moment when everyone becomes friends.

## Layman Explanation

Think of people as nodes and each log as an edge that appears at a given time. We process events from earliest to latest. After each new friendship, we merge the two people’s groups. The first time the merged group contains all `n` people is the earliest moment when everyone is (transitively) friends.

## Solution

```python
class Solution:
    def earliestAcq(self, logs: List[List[int]], n: int) -> int:
        parent = list(range(n))
        size = [1] * n

        def union(x, y):
            par_x = find(x)
            par_y = find(y)
            if size[par_x] < size[par_y]:
                par_x, par_y = par_y, par_x
            if par_x != par_y:
                parent[par_y] = par_x
                size[par_x] += size[par_y]
            return size[par_x]

        def find(x):
            while parent[x] != x:
                x = parent[x]
            return x

        logs.sort()

        for t, x, y in logs:
            connected = union(x, y)
            if connected == n:
                return t

        return -1

# Time: O(L log L + L log n) — sort logs O(L log L); up to L union/find operations, each amortized O(log n) with union-by-size.
# Space: O(n) — parent and size arrays.
```
