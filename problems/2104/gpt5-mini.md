# [Problem 2104: Sum of Subarray Ranges](https://leetcode.com/problems/sum-of-subarray-ranges/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks for the sum of `(max - min)` over every contiguous non-empty subarray.

A brute-force approach is straightforward: enumerate all `O(n²)` subarrays, and for each one compute its max and min. If we extend subarrays incrementally, we can track running max/min in `O(1)` per extension, giving `O(n²)` total time. With `n ≤ 1000`, that's about 10⁶ operations—easily fast enough for the standard constraints.

However, the follow-up asks for `O(n)`. The key algebraic insight is:

```
sum of ranges = sum of (max - min) = (sum of all subarray maximums) - (sum of all subarray minimums)
```

So the problem decomposes into two independent classic problems:
1. For each element, count how many subarrays have it as the **maximum**.
2. For each element, count how many subarrays have it as the **minimum**.

If `nums[i]` is the maximum of `c` subarrays, it contributes `nums[i] * c` to the sum of maximums. The challenge is computing `c` efficiently, especially with duplicate values (we must avoid double-counting).

## Refining the problem, round 2 thoughts

**Monotonic stack approach:**  
For each index `i`, we can find:
- `left`: distance to the previous element that breaks the "max" condition
- `right`: distance to the next element that breaks the "max" condition

Then the number of subarrays where `nums[i]` is the maximum is `left * right`.

**Tie-breaking with duplicates:**  
If we use strict inequalities on both sides, equal elements would either be missed or double-counted. The standard fix is to use strict inequality on one side and non-strict on the other:
- **Maximums:** previous element **strictly greater**, next element **greater-or-equal**.
- **Minimums:** previous element **strictly smaller**, next element **smaller-or-equal**.

This guarantees every subarray's maximum (and minimum) is attributed to exactly one index.

**Implementation:**  
A single monotonic stack pass computes both boundaries at once. When we pop an index `idx` because `nums[i]` violates the stack's order:
- `right = i - idx`
- `left = idx - (stack[-1] if stack else -1)`
- contribution = `nums[idx] * left * right`

We run this twice: once with a decreasing stack for maximums, once with an increasing stack for minimums. A sentinel at `i == n` flushes the stack at the end.

**Complexity:** `O(n)` time, `O(n)` space. Each index is pushed and popped at most once per stack.

## Attempted solution(s)

```python
from typing import List

class Solution:
    def subArrayRanges(self, nums: List[int]) -> int:
        n = len(nums)
        
        def sum_of_maximums() -> int:
            """Sum of max over all subarrays using a strictly decreasing stack."""
            total = 0
            stack = []  # stores indices, values strictly decreasing
            for i in range(n + 1):
                # Pop while current element breaks the decreasing order.
                # Use <= so equal elements are attributed to the rightmost index.
                while stack and (i == n or nums[stack[-1]] <= nums[i]):
                    idx = stack.pop()
                    right = i - idx
                    left = idx - (stack[-1] if stack else -1)
                    total += nums[idx] * left * right
                stack.append(i)
            return total
        
        def sum_of_minimums() -> int:
            """Sum of min over all subarrays using a strictly increasing stack."""
            total = 0
            stack = []  # stores indices, values strictly increasing
            for i in range(n + 1):
                # Pop while current element breaks the increasing order.
                # Use >= so equal elements are attributed to the rightmost index.
                while stack and (i == n or nums[stack[-1]] >= nums[i]):
                    idx = stack.pop()
                    right = i - idx
                    left = idx - (stack[-1] if stack else -1)
                    total += nums[idx] * left * right
                stack.append(i)
            return total
        
        return sum_of_maximums() - sum_of_minimums()
```

- **Approach:** Decompose into sum of subarray maximums minus sum of subarray minimums. Each part is solved in one pass with a monotonic stack.
- **Time Complexity:** `O(n)` — each index is pushed and popped at most once in each of the two stack passes.
- **Space Complexity:** `O(n)` — the stack can hold up to `n` indices.
- **Key detail:** The sentinel `i == n` forces the stack to empty at the end, so remaining elements get their `right` boundary as `n - idx`. The mixed strict/non-strict comparisons (`<=` for maxs, `>=` for mins) correctly handle duplicates without double-counting.