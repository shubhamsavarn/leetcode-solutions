# [Problem 1791: Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem describes a star graph: one center node connected to every other node, with exactly `n - 1` edges total. We're given the edge list and need to find the center.

My first instinct is: the center node appears in *every* edge, while every leaf node appears in exactly one edge. So I could count the frequency of each node across all edges and return the one with the highest count (which would be `n - 1`). That's straightforward: build a hash map/dictionary of degrees, iterate through all edges, and find the node with degree equal to `len(edges)`. That's O(n) time and O(n) space.

But wait—do we really need to look at all edges? Since the center is in every single edge, if I look at just the first two edges, the center must be the node they have in common. Edge 0 has two candidates; edge 1 has two candidates. The intersection of those two pairs is exactly one node (guaranteed by the problem being a valid star graph). That would be O(1) time and O(1) space, which is clearly better.

## Refining the problem, round 2 thoughts

Constraints say `n >= 3`, so `edges.length == n - 1 >= 2`. We always have at least two edges to inspect, so indexing `edges[0]` and `edges[1]` is safe.

The input is guaranteed to be a valid star graph, so we don't need to validate anything or handle malformed input. We also don't need to know `n` explicitly.

Comparing the first two edges:
- `edges[0] = [a, b]`
- `edges[1] = [c, d]`
- The center is either `a` or `b`, and also either `c` or `d`.
- So if `a` equals `c` or `d`, return `a`; otherwise return `b`.

This avoids any extra data structures entirely.

## Attempted solution(s)

```python
from typing import List

class Solution:
    def findCenter(self, edges: List[List[int]]) -> int:
        # In a star graph, the center node is present in every edge.
        # Therefore, the center must be the common node between the first two edges.
        u, v = edges[0]
        if u == edges[1][0] or u == edges[1][1]:
            return u
        return v
```

- **Approach:** Inspect only the first two edges. Since the center of a star graph appears in every edge, it must be the shared node between `edges[0]` and `edges[1]`. We check whether the first node of `edges[0]` appears in `edges[1]`; if so, it's the center, otherwise the second node of `edges[0]` is the center.
- **Time Complexity:** O(1) — we perform a constant number of comparisons regardless of input size.
- **Space Complexity:** O(1) — no additional data structures are used.
- **Key insight:** The problem guarantees a valid star graph with at least 2 edges, so we never need to count degrees or build an adjacency list.