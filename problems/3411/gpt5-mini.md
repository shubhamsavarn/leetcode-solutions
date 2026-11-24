# [Problem 3411: Maximum Subarray With Equal Products](https://leetcode.com/problems/maximum-subarray-with-equal-products/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks for the longest contiguous subarray where `prod(arr) == lcm(arr) * gcd(arr)`.  
The array length is at most 100 and each element is between 1 and 10, so an O(n²) brute-force over all subarrays is perfectly fine (10,000 subarrays). For each subarray we can maintain the product, running GCD, and running LCM incrementally as we extend the right end. Python's arbitrary‑precision integers handle the product easily (max product is 10¹⁰⁰, which is trivial).

A quick mathematical observation: for any two numbers `a * b = gcd(a,b) * lcm(a,b)`, so every subarray of length 2 is automatically valid. For longer subarrays the condition is restrictive, but we don't need to exploit that deeply given the tiny constraints.

## Refining the problem, round 2 thoughts

We can compute GCD and LCM iteratively:
- `gcd(0, x) = x`, so start `g = 0` and update `g = gcd(g, nums[j])`.
- `lcm(1, x) = x`, so start `l = 1` and update `l = l * nums[j] // gcd(l, nums[j])`.

Because all numbers are ≤ 10, the LCM of any subarray divides `lcm(1..10) = 2520`, so it stays small. The product can grow large but Python handles it natively.

Edge cases:
- Length 1 subarray is valid only if the element is `1` (since `x = x * x` implies `x = 1`).  
- Length 2 subarrays are always valid.
- The answer is at least 2 because `n ≥ 2`.

We can early‑exit if `best == n`, but it's unnecessary.

## Attempted solution(s)

```python
from math import gcd
from typing import List

class Solution:
    def maxLength(self, nums: List[int]) -> int:
        n = len(nums)
        best = 0
        
        for i in range(n):
            prod = 1
            g = 0          # gcd(0, x) = x
            l = 1          # lcm(1, x) = x
            
            for j in range(i, n):
                prod *= nums[j]
                g = gcd(g, nums[j])
                l = l * nums[j] // gcd(l, nums[j])
                
                if prod == l * g:
                    best = max(best, j - i + 1)
        
        return best
```

- **Approach:** Enumerate every starting index `i`, then extend the subarray to the right while maintaining `prod`, `gcd`, and `lcm` incrementally. Check the condition `prod == lcm * gcd` and update the maximum length.
- **Time Complexity:** O(n²) — there are O(n²) subarrays and each extension does O(1) work. With `n ≤ 100`, this is at most 10,000 iterations.
- **