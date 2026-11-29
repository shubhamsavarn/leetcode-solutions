# [Problem 2076: Process Restricted Friend Requests](https://leetcode.com/problems/process-restricted-friend-requests/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

We have a dynamic graph where friendships are added over time. Each request asks whether we can add an edge between two nodes without violating any restriction. A restriction says two people can never be in the same connected component (directly or indirectly). So we need to maintain connected components as we process requests in order.

The natural data structure is Union-Find (Disjoint Set Union). For each request `(u, v)`:
- If `u` and `v` are already in the same component, the request is trivially successful.
- Otherwise, we would merge their components. We must check every restriction `(x, y)`: if `x` is in `u`'s component and `y` is in `v`'s component (or vice versa), merging would put `x` and `y` together, violating the restriction. If any such restriction exists, the request fails; otherwise we union and succeed.

Constraints are small (`n`, `restrictions`, `requests` all ≤ 1000), so an O(requests × restrictions) check per request is perfectly fine.

## Refining the problem, round 2 thoughts

Edge cases:
- A request between already-friends should return `true` (handled by same-root check).
- Restrictions are symmetric; we must check both orientations.
- We only union when a request succeeds, so restricted pairs will never end up in the same component (unless they started together, which they don't).

Complexity:
- Time: O((R + Q) · α(n)) where R = number of restrictions, Q = number of requests. Essentially O(Q·R) because α(n) is nearly constant.
- Space: O(n) for DSU plus O(R) to store restrictions.

Alternative: We could precompute adjacency of restrictions, but iterating all restrictions per request is simple and fast enough.

## Attempted solution(s)

```python
from typing import List

class Solution:
    def processRestrictedFriendRequests(
        self, n: int, restrictions: List[List[int]], requests: List[List[int]]
    ) -> List[bool]:
        # Disjoint Set Union with path compression and union by rank
        parent = list(range(n))
        rank = [0] * n

        def find(x: int) -> int:
            # Path compression
            while parent[x] != x:
                parent[x] = parent[parent[x]]
                x = parent[x]
            return x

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

        result: List[bool] = []

        for u, v in requests:
            ru, rv = find(u), find(v)

            # Already in the same component -> request is successful
            if ru == rv:
                result.append(True)
                continue

            # Check if merging ru and rv would violate any restriction
            blocked = False
            for x, y in restrictions:
                rx, ry = find(x), find(y)
                if (rx == ru and ry == rv) or (rx == rv and ry == ru):
                    blocked = True
                    break

            if blocked:
                result.append(False)
            else:
                union(u, v)
                result.append(True)

        return result
```

- **Approach:** Use Union-Find to maintain connected components of friendships. For each request, if the two people are already connected, approve it. Otherwise, test every restriction to see if merging the two components would place a restricted pair together; if so, reject, else union and approve.
- **Complexity:** Time O(Q · R · α(n)) ≈ O(Q·R) with Q requests and R restrictions; Space O(n + R).
- **Details:** Path compression and union by rank keep DSU operations nearly constant. Restrictions are checked in both directions because the graph is undirected.