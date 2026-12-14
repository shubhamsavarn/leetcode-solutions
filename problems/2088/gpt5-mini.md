# [Problem 2088: Count Fertile Pyramids in a Land](https://leetcode.com/problems/count-fertile-pyramids-in-a-land/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

We need to count all pyramidal and inverse pyramidal plots in a binary grid.  
A pyramid has its apex at the topmost cell and expands downward, getting wider by one cell on each side per row. An inverse pyramid has its apex at the bottommost cell and expands upward.

A brute-force approach would try every cell as an apex and every possible height, checking all cells inside the triangle. That would be far too slow for grids up to 10⁵ cells.

The key observation is that the validity of a pyramid with apex `(i, j)` and height `h` depends only on the three cells directly below it: `(i+1, j-1)`, `(i+1, j)`, and `(i+1, j+1)`. If each of those can support a pyramid of height `h-1`, then together they cover exactly the cells needed for height `h`. This suggests a dynamic programming recurrence similar to computing the largest “plus sign” or pyramid in a grid.

We can compute:
- `down[i][j]`: maximum height of a pyramid with apex at `(i,j)` extending downward.
- `up[i][j]`: maximum height of an inverse pyramid with apex at `(i,j)` extending upward.

For any cell, the number of valid pyramids with that apex is `max(0, down[i][j] - 1)` (height 1 doesn’t count because we need more than 1 cell). The same holds for inverse pyramids.

## Refining the problem, round 2 thoughts

**Recurrence for `down`:**  
Process rows from bottom to top.  
If `grid[i][j] == 0`, then `down[i][j] = 0`.  
Otherwise, at minimum we have height 1 (just the apex).  
If we are not on the last row and not on the left/right border, we can extend downward:
```
down[i][j] = 1 + min(down[i+1][j-1], down[i+1][j], down[i+1][j+1])
```
If we are on a border or last row, we cannot extend, so `down[i][j] = 1`.

**Recurrence for `up`:**  
Process rows from top to bottom, symmetric to `down`:
```
up[i][j] = 1 + min(up[i-1][j-1], up[i-1][j], up[i-1][j+1])
```
with the same boundary rules.

**Counting:**  
Sum `max(0, down[i][j] - 1) + max(0, up[i][j] - 1)` over all cells.

**Complexity:**  
Time: `O(m * n)` — we visit each cell a constant number of times.  
Space: `O(m * n)` for the two DP tables. Since `m * n <= 1e5`, this is well within limits. We could reduce space to `O(n)` by keeping only the previous row, but it is unnecessary.

**Edge cases:**  
- `m == 1` or `n == 1`: no pyramid of height ≥ 2 can exist, answer is 0. The DP naturally yields `down[i][j] = 1` everywhere, so `down - 1 = 0`.
- Cells outside the grid are barren, which is handled by the boundary checks.

## Attempted solution(s)
```python
from typing import List

class Solution:
    def countPyramids(self, grid: List[List[int]]) -> int:
        m, n = len(grid), len(grid[0])
        
        # down[i][j] = max height of a pyramid with apex at (i, j) extending downward
        down = [[0] * n for _ in range(m)]
        for i in range(m - 1, -1, -1):
            for j in range(n):
                if grid[i][j] == 1:
                    if i == m - 1 or j == 0 or j == n - 1:
                        down[i][j] = 1
                    else:
                        down[i][j] = 1 + min(
                            down[i + 1][j - 1],
                            down[i + 1][j],
                            down[i + 1][j + 1]
                        )
                else:
                    down[i][j] = 0
        
        # up[i][j] = max height of an inverse pyramid with apex at (i, j) extending upward
        up = [[0] * n for _ in range(m)]
        for i in range(m):
            for j in range(n):
                if grid[i][j] == 1:
                    if i == 0 or j == 0 or j == n - 1:
                        up[i][j] = 1
                    else:
                        up[i][j] = 1 + min(
                            up[i - 1][j - 1],
                            up[i - 1][j],
                            up[i - 1][j + 1]
                        )
                else:
                    up[i][j] = 0
        
        ans = 0
        for i in range(m):
            for j in range(n):
                # height 1 does not count (needs > 1 cell)
                ans += max(0, down[i][j] - 1)
                ans += max(0, up[i][j] - 1)
        
        return ans
```

- **Approach:** Dynamic programming from both directions (bottom-up for normal pyramids, top-down for inverse pyramids). Each cell’s maximum pyramid height is derived from the three cells directly below/above it.
- **Complexity:** Time `O(m * n)`, Space `O(m * n)`. With `m * n ≤ 10⁵`, this easily passes.
- **Details:** We subtract 1 from each maximum height because a pyramid must contain more than one cell (height ≥ 2). Each valid plot has a unique apex, so summing over all apices avoids double counting.