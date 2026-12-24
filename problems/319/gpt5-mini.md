# [Problem 319: Bulb Switcher](https://leetcode.com/problems/bulb-switcher/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem describes a process where we have `n` bulbs initially off. In round `i`, we toggle every `i`-th bulb (i.e., bulbs at positions `i, 2i, 3i, ...`). After `n` rounds, we need to count how many bulbs are on.

A naive simulation would take O(n²) time (or O(n log n) if we only toggle multiples), which is impossible for `n` up to 1e9. So we need a mathematical pattern.

Key observation: Bulb `k` is toggled once for every divisor of `k`. Because in round `d`, we toggle bulb `k` if and only if `d` divides `k`. Initially off, so bulb `k` ends up on iff it is toggled an odd number of times, i.e., iff `k` has an odd number of divisors.

From number theory, a positive integer has an odd number of divisors exactly when it is a perfect square (divisors come in pairs `d` and `k/d`, except when `d = k/d`).

Therefore, the answer is simply the number of perfect squares ≤ `n`, which is `⌊√n⌋`.

## Refining the problem, round 2 thoughts

Edge cases:
- `n = 0`: no bulbs, answer 0.
- `n = 1`: one bulb, toggled once in round 1, ends on, answer 1.
- Large `n` up to 1e9: we must avoid floating-point inaccuracies. Python's `math.isqrt` gives the exact integer square root.

Complexity:
- Time: O(1) — just one integer square root computation.
- Space: O(1).

## Attempted solution(s)
```python
import math

class Solution:
    def bulbSwitch(self, n: int) -> int:
        """
        Returns the number of bulbs that are on after n rounds.
        
        Insight: Bulb i is toggled once for each divisor of i.
        It ends up on iff it has an odd number of divisors,
        which happens exactly when i is a perfect square.
        So the answer is the count of perfect squares <= n,
        which is floor(sqrt(n)).
        """
        return math.isqrt(n)
```

- **Approach:** Use the mathematical insight that only bulbs at perfect-square positions remain on. The number of perfect squares ≤ `n` is `⌊√n⌋`.
- **Complexity:** Time O(1), Space O(1).
- **Implementation details:** `math.isqrt(n)` computes the integer square root exactly and safely for large `n` (up to 1e9 and beyond), avoiding floating-point precision issues.