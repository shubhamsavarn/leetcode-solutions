# [Problem 1992: Find All Groups of Farmland](https://leetcode.com/problems/find-all-groups-of-farmland/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks us to identify rectangular groups of farmland (1s) in a binary matrix. Key constraints: each group is a perfect rectangle, and no two groups are four-directionally adjacent.

If I scan the matrix row by row, left to right, the first time I encounter an unvisited `1`, it must be the **top-left corner** of a new group. Why? Because any cell above it or to its left would have been processed already (and if it were part of the same rectangle, it would have been marked visited). Also, since groups don't touch, this `1` cannot belong to a previously found group.

Once I find a top-left corner at `(r1, c1)`, I need to find the bottom-right corner `(r2, c2)`. Because the group is guaranteed to be rectangular:
- I can extend downward along column `c1` while I see `1`s to find `r2`.
- I can extend rightward along row `r1` while I see `1`s to find `c2`.

Then I mark the entire rectangle as visited (by setting to `0`) so I don't reprocess it, and record `[r1, c1, r2, c2]`.

This feels like an O(m·n) solution with O(1) extra space if I modify the input in place.

## Refining the problem, round 2 thoughts

Edge cases to consider:
- Matrix with no farmland at all → return empty list.
- Single cell farmland → group is `[r, c, r, c]`.
- Large solid rectangle → should be detected as one group.
- Multiple separate rectangles scattered around.

Alternative: BFS/DFS from each unvisited `1` to find all connected cells, then compute min/max row and col. This works but is overkill since we know the shape is rectangular and groups don't touch. The direct expansion method is simpler and faster.

Complexity:
- Time: O(m·n). Each cell is visited at most twice — once in the main scan, and once when we zero out its rectangle.
- Space: O(1) extra (excluding output), since we modify `land` in place to mark visited cells.

## Attempted solution(s)

```python
class Solution:
    def findFarmland(self, land: List[List[int]]) -> List[List[int]]:
        if not land or not land[0]:
            return []
        
        m, n = len(land), len(land[0])
        result = []
        
        for i in range(m):
            for j in range(n):
                if land[i][j] == 1:
                    # (i, j) is the top-left corner of a new rectangular group
                    r2 = i
                    while r2 + 1 < m and land[r2 + 1][j] == 1:
                        r2 += 1
                    
                    c2 = j
                    while c2 + 1 < n and land[i][c2 + 1] == 1:
                        c2 += 1
                    
                    # Mark the entire rectangle as visited
                    for r in range(i, r2 + 1):
                        for c in range(j, c2 + 1):
                            land[r][c] = 0
                    
                    result.append([i, j, r2, c2])
        
        return result
```

- **Approach:** Scan the matrix in row-major order. The first unvisited `1` encountered is guaranteed to be the top-left corner of a rectangular farmland group. Extend down the current column to find the bottom row (`r2`), then extend right across the current row to find the rightmost column (`c2`). Zero out the entire rectangle to mark it visited, then record `[r1, c1, r2, c2]`.
- **Time Complexity:** O(m · n) — each cell is processed a constant number of times.
- **Space Complexity:** O(1) extra space (modifying the input matrix in place), plus O(k) for the output list where k is the number of farmland groups.
- **Key Insight:** Because groups are rectangular and non-adjacent, we never need a full flood-fill/BFS; a simple downward and rightward expansion from each newly discovered top-left corner suffices.