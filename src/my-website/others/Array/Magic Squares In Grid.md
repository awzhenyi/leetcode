---
tags:
 - Medium
---

https://leetcode.com/problems/magic-squares-in-grid

## Problem Understanding

You are given a 2D `grid`. A **3x3 magic square** is a 3x3 subgrid such that:

1. It contains **all digits from 1 to 9 exactly once** (no duplicates, no 0 or numbers outside 1–9).
2. The sums of the **three rows**, **three columns**, and **two diagonals** are all **equal** (for 1–9 that sum is always 15).

The task is to count how many 3x3 subgrids in `grid` are magic squares.

## Solution Approach

1. **Iterate over all possible top-left corners** of a 3x3 subgrid: `r` in `range(ROWS - 2)`, `c` in `range(COLS - 2)`.
2. **For each 3x3 subgrid** starting at `(r, c)`:
   - **`checkValid`**: Ensure all 9 values are in `[1, 9]` and form a set of size 9 (i.e., distinct and in range). If not, the subgrid cannot be a magic square.
   - **`isMagicSquare`**: If valid, compute the sum of each of the 3 rows, 3 columns, and 2 diagonals. Put these 8 sums in a set; if the set has size 1, all sums are equal → magic square. Return 1 if magic, else 0.
3. **Sum** the results for all subgrids and return the count.

Edge case: if `ROWS < 3` or `COLS < 3`, there is no 3x3 subgrid, so return 0.

## Why This Solution Works

- A magic square must use exactly 1–9 once each; `checkValid` enforces that. Any duplicate or value outside 1–9 disqualifies the subgrid.
- For a 3x3 grid with digits 1–9, if all eight line sums (3 rows + 3 cols + 2 diags) are equal, they must equal 15. Checking that the set of these sums has size 1 is equivalent to “all sums equal.”
- Every 3x3 subgrid is checked exactly once; the count is correct.

## Layman Explanation

Slide a 3x3 window over the grid. For each window, check that it has the numbers 1 through 9 with no repeats, then check that every row, column, and diagonal adds up to the same number. Count how many windows pass both checks.

## Solution

```python
class Solution:
    def numMagicSquaresInside(self, grid: List[List[int]]) -> int:
        def checkValid(r_start, col_start):
            magic = set()
            for r in range(r_start, r_start + 3):
                for c in range(col_start, col_start + 3):
                    if 1 <= grid[r][c] <= 9:
                        magic.add(grid[r][c])
            return len(magic) == 9

        def isMagicSquare(r_start, col_start):
            if checkValid(r_start, col_start):
                first_row = grid[r_start][col_start] + grid[r_start][col_start + 1] + grid[r_start][col_start + 2]
                second_row = grid[r_start + 1][col_start] + grid[r_start + 1][col_start + 1] + grid[r_start + 1][col_start + 2]
                third_row = grid[r_start + 2][col_start] + grid[r_start + 2][col_start + 1] + grid[r_start + 2][col_start + 2]
                first_col = grid[r_start][col_start] + grid[r_start + 1][col_start] + grid[r_start + 2][col_start]
                second_col = grid[r_start][col_start + 1] + grid[r_start + 1][col_start + 1] + grid[r_start + 2][col_start + 1]
                third_col = grid[r_start][col_start + 2] + grid[r_start + 1][col_start + 2] + grid[r_start + 2][col_start + 2]
                first_diag = grid[r_start][col_start] + grid[r_start + 1][col_start + 1] + grid[r_start + 2][col_start + 2]
                second_diag = grid[r_start][col_start + 2] + grid[r_start + 1][col_start + 1] + grid[r_start + 2][col_start]
                magic_num = set([first_row, second_row, third_row, first_col, second_col, third_col, first_diag, second_diag])
                return len(magic_num) == 1
            return 0

        ROWS = len(grid)
        COLS = len(grid[0])
        count = 0
        if ROWS < 3 or COLS < 3:
            return count
        for r in range(ROWS - 2):
            for c in range(COLS - 2):
                count += isMagicSquare(r, c)
        return count

# Time: O(R · C) — each of (ROWS - 2)(COLS - 2) subgrids checked in O(1) (fixed 9 cells + 8 sums).
# Space: O(1) — a few sets and variables of fixed size per subgrid.
```
