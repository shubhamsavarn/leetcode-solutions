# [Problem 2256: Minimum Average Difference](https://leetcode.com/problems/minimum-average-difference/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks for the index where the absolute difference between the average of the left part (first `i+1` elements) and the average of the right part (last `n-i-1` elements) is minimized. Both averages use integer division (floor), and the average of zero elements is defined as `0`.

A naive approach would recompute sums for every index, leading to O(n²) time, which is too slow for n up to 10⁵. Instead, we can precompute the total sum of the array, then iterate once while maintaining a running prefix sum. For each index `i`:

- Left sum = prefix sum up to `i`
- Left count = `i + 1`
- Right sum = total sum - left sum
- Right count = `n - i - 1`

If right count is `0`, the right average is `0`; otherwise it's `right_sum // right_count`. The left average is `left_sum // left_count`. We compute the absolute difference and keep track of the minimum, preferring the smallest index on ties.

## Refining the problem, round 2 thoughts

- **Edge case `n = 1`**: index `0` has left count `1`, right count `0`, so right average is `0`. The answer is trivially `0`.
- **Tie-breaking**: Since we iterate from `0` to `n-1`, we only update the best index when we find a *strictly* smaller difference. This automatically preserves the smallest index among ties.
- **Integer division**: All numbers are nonnegative, so Python's `//` operator correctly implements floor division.
- **Complexity**: One pass to compute total sum, one pass to evaluate each index → O(n) time. Only a few variables are needed → O(1) extra space.

## Attempted solution(s)

```python
from typing import List

class Solution:
    def minimumAverageDifference(self, nums: List[int]) -> int:
        n = len(nums)
        total = sum(nums)
        
        prefix_sum = 0
        min_diff = float('inf')
        ans = 0
        
        for i in range(n):
            prefix_sum += nums[i]
            left_count = i + 1
            right_count = n - i - 1
            
            left_avg = prefix_sum // left_count
            
            if right_count == 0:
                right_avg = 0
            else:
                right_sum = total - prefix_sum
                right_avg = right_sum // right_count
            
            diff = abs(left_avg - right_avg)
            
            if diff < min_diff:
                min_diff = diff
                ans = i
        
        return ans
```

- **Approach**: Compute total sum once, then iterate through the array while maintaining a running prefix sum. For each index, derive left and right averages using integer division, compute their absolute difference, and track the index with the minimum difference.
- **Time Complexity**: O(n) — one pass to compute the total sum and one pass to evaluate all indices.
- **Space Complexity**: O(1) — only a few integer variables are used regardless of input size.
- **Implementation Details**: 
  - When `right_count == 0` (last element), the right average is defined as `0`.
  - We update the answer only on a strictly smaller difference, ensuring the smallest index is returned in case of ties.