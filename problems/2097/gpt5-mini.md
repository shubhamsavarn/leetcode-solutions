# [Problem 2097: Valid Arrangement of Pairs](https://leetcode.com/problems/valid-arrangement-of-pairs/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

We are given pairs `[start_i, end_i]` and need to order them so that the end of one pair equals the start of the next. This is exactly the definition of a trail in a directed graph where each pair is a directed edge from `start_i` to `end_i`. We need to use every edge exactly once, forming an Eulerian trail (either a circuit or a path). The problem guarantees a valid arrangement exists, so we don't need to check feasibility—just construct one.

A classic algorithm for finding an Eulerian trail in linear time is Hierholzer's algorithm. We can model the graph with adjacency lists, compute in-degrees and out-degrees, find the correct starting vertex (the one with `out_deg - in_deg == 1`, or any vertex with outgoing edges if all are balanced), and then traverse edges greedily, backtracking when stuck. The resulting vertex sequence, when reversed, gives the Eulerian trail. Since there are no duplicate edges, consecutive vertices in the trail uniquely identify the original pairs.

## Refining the problem, round 2 thoughts

Key observations:
- Node values can be up to `1e9`, so we must use hash maps (`defaultdict`) rather than arrays indexed by node value.
- Number of pairs up to `1e5`, so an O(E) algorithm is required.
- Recursion depth could be large (up to 1e5), so an iterative version of Hierholzer using an explicit stack is safer.
- Because there are no duplicate pairs, at most one edge exists between any ordered pair `(u, v)`. Thus a sequence of vertices is enough to reconstruct the edges; we don't need to store edge identifiers.
- Start node selection: if some node has `out_degree - in_degree == 1`, it must be the start. Otherwise all nodes are balanced (Eulerian circuit), and we can start at any node with outgoing edges (e.g., `pairs[0][0]`).

Algorithm steps:
1. Build adjacency list `adj[u] -> list of v`. Track `out_deg` and `in_deg`.
2. Pick start node.
3. Iterative Hierholzer:
   - Use a stack, initially `[start]`.
   - While stack not empty:
     - Let `u = stack[-1]`.
     - If `adj[u]` still has edges, pop one `v` and push `v` onto stack.
     - Otherwise, pop `u` from stack and append to `circuit`.
   - `circuit` will contain vertices in reverse order of the Eulerian trail.
4. Reverse `circuit` to get the correct order.
5. Output edges as `[circuit[i], circuit[i+1]]` for each consecutive pair.

Complexity: O(E) time, O(V + E) space.

## Attempted solution(s)

```python
from collections import defaultdict
from typing import List

class Solution:
    def validArrangement(self, pairs: List[List[int]]) -> List[List[int]]:
        # Build adjacency list and degree counts
        adj = defaultdict(list)
        out_deg = defaultdict(int)
        in_deg = defaultdict(int)
        
        for u, v in pairs:
            adj[u].append(v)
            out_deg[u] += 1
            in_deg[v] += 1
        
        # Find the starting node for the Eulerian trail
        start = pairs[0][0]
        for node in out_deg:
            if out_deg[node] - in_deg[node] == 1:
                start = node
                break
        
        # Iterative Hierholzer's algorithm
        stack = [start]
        circuit = []  # will store vertices in reverse order
        
        while stack:
            u = stack[-1]
            if adj[u]:
                # Take an unused outgoing edge
                v = adj[u].pop()
                stack.append(v)
            else:
                # No more edges from u, backtrack
                circuit.append(stack.pop())
        
        # Reverse to get the correct order of vertices
        circuit.reverse()
        
        # Convert vertex sequence to list of pairs (edges)
        result = []
        for i in range(len(circuit) - 1):
            result.append([circuit[i], circuit[i + 1]])
        
        return result
```

- **Approach:** Model pairs as directed edges and find an Eulerian trail using Hierholzer's algorithm.
- **Time Complexity:** O(E) where E = `len(pairs)`. Each edge is pushed and popped from the adjacency list exactly once.
- **Space Complexity:** O(V + E) for the adjacency list, degree maps, and stack/circuit.
- **Implementation notes:** 
  - `defaultdict(list)` handles large node values (up to 1e9) efficiently.
  - Iterative stack avoids recursion depth issues.
  - Since no duplicate pairs exist, the reversed vertex circuit directly yields the required edge sequence.
  - The problem guarantees a valid arrangement, so we don't need to validate degree conditions or connectivity.