# [Problem 1352: Product of the Last K Numbers](https://leetcode.com/problems/product-of-the-last-k-numbers/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks for a data structure that supports appending numbers and querying the product of the last `k` numbers.

The naive approach is straightforward: store every number in a list, and for `getProduct(k)` iterate over the last `k` elements and multiply them. That gives `O(1)` for `add` but `O(k)` for `getProduct`. With up to `4 * 10^4` calls and `k` up to `4 * 10^4`, the naive approach could be too slow in the worst case.

The follow-up explicitly asks for `O(1)` time for both operations. This screams "prefix products." If we maintain a prefix product array `pref` where `pref[i]` is the product of the first `i` numbers, then the product of the last `k` numbers is `pref[n] / pref[n-k]`. That's `O(1)` query time.

However, there's a major complication: **zeros**. If any number in the stream is `0`, division breaks down (division by zero), and more importantly, any window containing a zero has product `0`. We need a way to handle zeros without ruining the prefix product structure.

Key observation: once a `0` is added, every product window that includes that `0` is `0`. After a zero, all previous prefix products become irrelevant for future queries because any window extending back to or before the zero is zero. So we can simply **reset** the prefix product array whenever we see a zero.

## Refining the problem, round 2 thoughts

**Data structure:** Keep a list `prefix` initialized with `[1]`. `prefix[i]` will represent the product of the last `i` numbers added since the most recent zero (or since the beginning if no zero has occurred).

**`add(num)`:**
- If `num == 0`: reset `prefix = [1]`. Any future `getProduct(k)` that reaches back to or before this zero should return `0`.
- Else: append `prefix[-1] * num`.

**`getProduct(k)`:**
- If `k >= len(prefix)`, it means the requested window extends back to or before the most recent zero, so the product is `0`.
- Otherwise, the product of the last `k` numbers is `prefix[-1] / prefix[-k-1]`.

**Index check:** Suppose `prefix = [1, a, a*b, a*b*c]` (length 4, meaning 3 numbers added since last zero).  
- `getProduct(1)` → `prefix[-1] / prefix[-2]` = `(a*b*c) / (a*b)` = `c`. Correct.
- `getProduct(3)` → `prefix[-1] / prefix[-4]` = `(a*b*c) / 1` = `a*b*c`. Correct.
- `getProduct(4)` → `k = 4 >= len(prefix) = 4` → return `0`. Correct, because the zero is within the last 4 numbers.

**Complexity:**
- `add`: `O(1)` amortized (appending to a list, or resetting to `[1]` on zero).
- `getProduct`: `O(1)`.
- Space: `O(n)` in the worst case (no zeros), but bounded by the number of elements since the last zero.

**Constraints note:** The problem guarantees all contiguous products fit in a 32-bit integer, so we don't need to worry about overflow in Python (and even in languages with fixed-size ints, the prefix values are guaranteed safe).

## Attempted solution(s)

```python
class ProductOfNumbers:

    def __init__(self):
        # prefix[i] = product of the last i numbers since the most recent zero.
        # Initialize with 1 so that prefix[-1] / prefix[-1] works for k=1.
        self.prefix = [1]

    def add(self, num: int) -> None:
        if num == 0:
            # Any product window reaching this zero becomes 0.
            # Reset so future queries know a zero exists in the recent history.
            self.prefix = [1]
        else:
            self.prefix.append(self.prefix[-1] * num)

    def getProduct(self, k: int) -> int:
        # If k reaches back to or before the last zero, product is 0.
        if k >= len(self.prefix):
            return 0
        # Product of last k = (product of all since last zero) / (product of those before the window)
        return self.prefix[-1] // self.prefix[-k - 1]
```

- **Approach:** Prefix products with reset-on-zero. This avoids division-by-zero and correctly returns `0` whenever the query window includes a zero.
- **Time Complexity:** `O(1)` for both `add` and `getProduct`.
- **Space Complexity:** `O(n)` where `n` is the number of elements added since the last zero (worst case `O(total adds)` if no zeros appear).
- **Key Implementation Detail:** `prefix` always starts with `[1]`. When `num == 0`, we reset to `[1]`, which effectively marks that a zero exists in the stream; any `getProduct(k)` with `k >= len(prefix)` must include that zero and returns `0`. Integer division `//` is safe because all prefix products are exact and guaranteed to fit in 32 bits.