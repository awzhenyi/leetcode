---
tags:
 - Easy
---

https://leetcode.com/problems/range-addition-ii

## Problem Understanding

You start with an `m x n` matrix of `0`s. Each operation `[r, c]` adds `1` to every cell `(i, j)` with `0 <= i < r` and `0 <= j < c`. Return how many cells contain the maximum value after all operations.

If there are no operations, every cell is `0`, so the answer is `m * n`.

## How and Why It Works

Every operation covers a rectangle anchored at the top-left corner `(0, 0)`. Rectangles that share this corner always overlap at the top-left.

1. **The max cells are the overlap.** The cells that get incremented by every operation are the ones covered by all rectangles. Since all rectangles start at `(0, 0)`, their overlap is the smallest rectangle.
2. **The smallest rectangle has the smallest `r` and smallest `c`.** So the overlap is `[0, min r) x [0, min c)`.
3. **Count the cells.** That rectangle has `min r * min c` cells.

The code starts with `x, y = m, n`, which handles the empty `ops` case. Each operation then shrinks `x` and `y` to the smallest values seen so far.

Example with `m = 3`, `n = 3`, `ops = [[2, 2], [3, 3]]`:

```
after [2, 2]:  x = 2, y = 2
after [3, 3]:  x = min(2, 3) = 2, y = min(2, 3) = 2
answer: 2 * 2 = 4
```

## Layman Explanation

Each operation is a sheet of paper laid over the top-left corner of a grid. The cells where every sheet overlaps are the ones with the highest count. Find the smallest sheet, and count the cells under it.

## Complexity

- **Time:** `O(k)`, where `k` is the number of operations. Each operation takes `O(1)`.
- **Space:** `O(1)`.

```python
class Solution:
    def maxCount(self, m: int, n: int, ops: list[list[int]]) -> int:
        x, y = m, n
        for r, c in ops:
            x = min(x, r)
            y = min(y, c)
        return x * y
```

## Follow-up: Return the Matrix

If the question asks for the full matrix after all operations, the minimum trick no longer works, because every cell's value is needed, not just the maximum.

1. **Brute force:** for each operation, add `1` to every cell in its rectangle. This costs `O(k * m * n)`.
2. **2D difference array:** mark only the four corners of each rectangle, then recover every cell with a 2D prefix sum.

Each operation changes four corners. The `+1` at `(0, 0)` and `(r, c)`, together with the `-1` at `(0, c)` and `(r, 0)`, leaves a `+1` exactly inside `[0, r) x [0, c)`. The padded row and column allow `r = m` or `c = n` without bounds checks.

The prefix sum uses inclusion-exclusion. `diff[i][j]` gets the running total from above and from the left, and the top-left overlap is counted twice, so it's subtracted once.

Example with `m = 3`, `n = 3`, `ops = [[2, 3], [3, 2]]`:

```
[2, 2, 1]
[2, 2, 1]
[1, 1, 0]
```

Complexity: `O(k + m * n)` time and `O(m * n)` space for the output.

```python
class Solution:
    def rangeAddition(self, m: int, n: int, ops: list[list[int]]) -> list[list[int]]:
        diff = [[0] * (n + 1) for _ in range(m + 1)]
        for r, c in ops:
            diff[0][0] += 1
            diff[0][c] -= 1
            diff[r][0] -= 1
            diff[r][c] += 1

        for i in range(m + 1):
            for j in range(n + 1):
                if i > 0:
                    diff[i][j] += diff[i - 1][j]
                if j > 0:
                    diff[i][j] += diff[i][j - 1]
                if i > 0 and j > 0:
                    diff[i][j] -= diff[i - 1][j - 1]

        return [row[:n] for row in diff[:m]]
```
