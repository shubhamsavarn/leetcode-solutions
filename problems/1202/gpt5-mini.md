# [Problem 1202: Smallest String With Swaps](https://leetcode.com/problems/swaps-in-string/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem lets us swap characters at given index pairs any number of times. If index `a` can swap with `b`, and `b` can swap with `c`, then characters at `a`, `b`, and `c` can effectively be rearranged among themselves in any order. This immediately suggests connected components in an undirected graph where indices are nodes and pairs are edges.

Within each connected component, we can freely permute the characters. To get the lexicographically smallest string, we should put the smallest available character at the smallest index in that component, the next smallest at the next smallest index, and so on.

So the plan is:
1. Build the graph / union-find structure from the pairs.
2. Identify all connected components.
3. For each component, gather its indices and the characters sitting at those indices.
4. Sort both the indices and the characters, then assign sorted characters to sorted indices.
5. Reconstruct the string.

Constraints go up to `10^5`, so we need near-linear time. Union-Find with path compression and union by rank is ideal.

## Refining the problem, round 2 thoughts

**Edge cases:**
- `pairs` is empty: every index is its own component, so the string stays the same.
- All indices connected through transitive pairs: we just sort the whole string.
- Single character string: trivially returned as-is.

**Why sort indices too?**
Suppose a component has indices `{3, 0}` with characters `{'b', 'a'}`. If we only sort characters and place them in arbitrary index order, we might put `'a'` at index `3` and `'b'` at index `0`, giving `"b...a"`. But putting `'a'` at index `0` and `'b'` at index `3` gives `"a...b"`, which is lexicographically smaller. So we must sort indices ascending and match them with sorted characters ascending.

**Complexity:**
- Union-Find operations: nearly O((n + p) α(n)).
- Grouping by root: O(n α(n)).
- Sorting characters within components: total O(n log n) in the worst case (one giant component).
- Overall: O(n log n + p α(n)) time, O(n) space.

## Attempted solution(s)

```python
from collections import defaultdict
from typing import List

class Solution:
    def smallestStringWithSwaps(self, s: str, pairs: List[List[int]]) -> str:
        n = len(s)
        parent = list(range(n))
        rank = [0] * n

        def find(x: int) -> int:
            # Path compression
            if parent[x] != x:
                parent[x] = find(parent[x])
            return parent[x]

        def union(x: int, y: int) -> None:
            rx, ry = find(x), find(y)
            if rx == ry:
                return
            # Union by rank
            if rank[rx] < rank[ry]:
                parent[rx] = ry
            elif rank[rx] > rank[ry]:
                parent[ry] = rx
            else:
                parent[ry] = rx
                rank[rx] += 1

        # Build connected components
        for a, b in pairs:
            union(a, b)

        # Group indices by their root component
        groups = defaultdict(list)
        for i in range(n):
            groups[find(i)].append(i)

        res = list(s)
        for indices in groups.values():
            # Collect characters in this component
            chars = [s[i] for i in indices]
            # Smallest char goes to smallest index, etc.
            indices.sort()
            chars.sort()
            for idx, ch in zip(indices, chars):
                res[idx] = ch

        return ''.join(res)
```

- **Approach:** Use Union-Find to discover connected components of indices. Within each component, characters can be rearranged arbitrarily, so we sort the component's indices and its characters independently, then place the sorted characters back at the sorted indices to minimize the string lexicographically.
- **Time Complexity:** O((n + p) α(n) + n log n), where `n = len(s)` and `p = len(pairs)`. The dominant term is typically the sorting step, O(n log n).
- **Space Complexity:** O(n) for the Union-Find arrays, the grouping dictionary, and the result list.
- **Key implementation detail:** After grouping indices by root, we must sort both the indices and the characters before zipping them together; otherwise we cannot guarantee the lexicographically smallest placement.