# [Problem 1201: Ugly Number III](https://leetcode.com/problems/ugly-number-iii/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

We need to find the `n`-th positive integer that is divisible by `a`, `b`, or `c`.  
`n` can be as large as `10^9`, so we cannot generate ugly numbers one by one.  

The key observation is that the count of ugly numbers up to some value `x` is monotonic in `x`.  
If we can compute `count(x)` = how many numbers ≤ `x` are divisible by `a`, `b`, or `c`, we can binary search for the smallest `x` such that `count(x) >= n`.

To compute `count(x)` we use inclusion–exclusion:

```
count(x) = x//a + x//b + x//c
         - x//lcm(a,b) - x//lcm(a,c) - x//lcm(b,c)
         + x//lcm(a,b,c)
```

The problem guarantees the answer lies in `[1, 2 * 10^9]`, so our binary search range is tiny (only about 31 iterations).

## Refining the problem, round 2 thoughts

- **LCM computation**: `lcm(x, y) = x * y // gcd(x, y)`. Since `a * b * c <= 10^18`, intermediate LCMs can be large, but Python handles big integers natively. We could cap LCMs at `2 * 10^9 + 1` to avoid unnecessarily huge values, but it is not required.
- **Binary search bounds**: `lo = 1`, `hi = 2 * 10^9`. While `lo < hi`, check `mid`. If `count(mid) >= n`, the answer is `mid` or smaller, so `hi = mid`; otherwise `lo = mid + 1`.
- **Edge cases**: If any of `a, b, c` is `1`, every positive integer is ugly, and the answer is simply `n`. The binary search naturally handles this.
- **Complexity**: Each `count` call is `O(1)` (a few gcd/divisions). Binary search takes `O(log(2 * 10^9)) ≈ 31` steps. Overall time `O(log MAX)`, space `O(1)`.

## Attempted solution(s)

```python
import math

class Solution:
    def nthUglyNumber(self, n: int, a: int, b: int, c: int) -> int:
        """
        Returns the n-th positive integer divisible by a, b, or c.
        """
        def lcm(x: int, y: int) -> int:
            return x // math.gcd(x, y) * y

        # Precompute pairwise and triple LCMs for inclusion-exclusion.
        ab = lcm(a, b)
        ac = lcm(a, c)
        bc = lcm(b, c)
        abc = lcm(ab, c)  # same as lcm(a, bc)

        def count_ugly(x: int) -> int:
            """How many numbers in [1, x] are divisible by a, b, or c."""
            return (x // a + x // b + x // c
                    - x // ab - x // ac - x // bc
                    + x // abc)

        # The answer is guaranteed to be within [1, 2 * 10^9].
        lo, hi = 1, 2 * 10**9
        while lo < hi:
            mid = (lo + hi) // 2
            if count_ugly(mid) >= n:
                hi = mid
            else:
                lo = mid + 1
        return lo
```

- **Approach**: Binary search on the answer combined with the inclusion–exclusion principle to count ugly numbers up to a given value.
- **Time Complexity**: `O(log(2 * 10^9))` ≈ 31 iterations; each iteration does a constant number of arithmetic operations, so effectively `O(1)` per check.
- **Space Complexity**: `O(1)` — only a few integer variables are stored.
- **Implementation Details**:  
  - `math.gcd` is used to compute LCMs safely.  
  - The upper bound `2 * 10^9` comes directly from the problem constraints.  
  - The loop finds the *smallest* `x` with `count(x) >= n`, which is exactly the `n`-th ugly number.