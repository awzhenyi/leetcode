---
tags:
 - Medium
---

https://leetcode.com/problems/range-addition

## Problem Understanding

Start with an array of `length` zeros. You're given `updates`, where each `[start, end, incre]` means add `incre` to every element from index `start` to index `end`, inclusive. Return the array after all updates.

Doing each update directly costs `O(length)`, so with many updates the total work gets large.

## How and Why It Works

This uses a **difference array**. Instead of changing the whole range, store only the changes at its edges:

1. **Mark the start.** `res[start] += incre` means every position from `start` onward gets `incre` added to its running total.
2. **Cancel after the end.** `res[end + 1] -= incre` undoes that effect after `end`, so only `[start, end]` keeps the change. If `end + 1 == length`, there's nothing after the range to cancel, so the check skips it.
3. **Restore with a prefix sum.** Walking left to right, `res[i] += res[i - 1]` turns the markers back into real values. The marker at `i` is the change from position `i - 1` to position `i`, so each position becomes the previous final value plus its own change. The loop starts at `1` because `res[0]` has nothing before it.

Example with `length = 5`, `updates = [[1, 3, 2], [2, 4, 3], [0, 2, -2]]`:

```
markers after all updates: [-2, 2, 3, 2, -2]
running sum:               [-2, 0, 3, 5,  3]
```

## Layman Explanation

Instead of repainting an entire wall for every update, write a note at the start and end of each stripe: "add 2 from here", "stop adding 2 here". Walk along the wall once at the end, carrying a running total of the notes to get each position's final value.

## Complexity

- **Time:** `O(length + m)`, where `m` is the number of updates. Each update is applied in `O(1)`, and the final prefix sum is one pass over the array.
- **Space:** `O(1)` extra, not counting the output array of size `length`.

```python
class Solution:
    def getModifiedArray(self, length: int, updates: list[list[int]]) -> list[int]:
        res = [0] * length
        for start, end, incre in updates:
            res[start] += incre
            if end + 1 < length:
                res[end + 1] -= incre
        for i in range(1, length):
            res[i] += res[i - 1]
        
        return res
```
