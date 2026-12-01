## Problem understanding

We want the **minimum number of single-character edits** (insert, delete, or replace) to change `word1` into `word2`. This is the classic **Levenshtein distance**.

## How and why the solution works

- **State**: `dp[i][j]` = minimum edits to turn `word1[0..i)` into `word2[0..j)`.
- **Base cases**:  
  - `dp[i][0] = i`: delete all `i` characters of `word1` to get the empty string.  
  - `dp[0][j] = j`: insert all `j` characters of `word2` into the empty string.
- **Transition**:
  - If `word1[i-1] == word2[j-1]`: no edit needed for this character → `dp[i][j] = dp[i-1][j-1]`.
  - Else we take one edit and choose the best of:
    - **Delete** from `word1`: `dp[i-1][j]` + 1  
    - **Insert** (into `word1`, equivalent to “skip” in `word2`): `dp[i][j-1]` + 1  
    - **Replace**: `dp[i-1][j-1]` + 1  

So we fill a 2D table from top-left to bottom-right; the answer is `dp[m][n]`. The recursive solution does the same recurrence with `@cache` (memoization) instead of an explicit table.

## Layman explanation

Imagine you have two words and can only add a letter, remove a letter, or change a letter. The algorithm builds a table where each cell answers: “how many such steps do I need to change the first so many letters of word1 into the first so many letters of word2?” It reuses previous answers: if the last letters match, we don’t need an edit there; otherwise we pick the cheapest of delete, insert, or replace and add one step. The bottom-right cell is the minimum edits for the full words.

## Complexity

- **Iterative DP**: Time and space are **O(m·n)** for the `(m+1)×(n+1)` table and two nested loops.
- **Memoized recursion**: Time **O(m·n)** (each `(i,j)` computed once). Space **O(m·n)** for the cache plus **O(m + n)** recursion stack depth.

---

### Solution 1: Iterative DP

```python
class Solution:
    def minDistance(self, word1: str, word2: str) -> int:
        m, n = len(word1), len(word2)
        dp = [[inf] * (n + 1) for _ in range(m + 1)]
        for i in range(m + 1):
            dp[i][0] = i         
        for i in range(n + 1):
            dp[0][i] = i
        for i in range(1, m + 1):
            for j in range(1, n + 1):
                if word1[i - 1] == word2[j - 1]:
                    dp[i][j] = dp[i - 1][j - 1]
                else:
                    dp[i][j] = 1 + min(dp[i - 1][j], dp[i][j - 1], dp[i - 1][j - 1])
        return dp[m][n]
# Time Complexity: O(m * n)
# Space Complexity: O(m * n)
```

### Solution 2: Memoized recursion

```python
class Solution:
        @cache
        def dp(i, j):
            if i == 0:
                return j
            if j == 0:
                return i
            ans = 0
            if word1[i - 1] == word2[j - 1]:
                ans = dp(i - 1, j - 1)
            else:
                ans = 1 + min(dp(i - 1, j), dp(i, j - 1), dp(i - 1, j - 1))
            return ans
            
        return dp(len(word1), len(word2))
# Time Complexity: O(m * n)
# Space Complexity: O(m * n) for cache, O(m + n) call stack
```