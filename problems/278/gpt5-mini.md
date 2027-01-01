# [Problem 278: First Bad Version](https://leetcode.com/problems/first-bad-version/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

We have versions numbered 1 through n, and there's a hidden "first bad version." Once a version is bad, every version after it is also bad. That means the sequence of `isBadVersion` results looks like:

`False, False, ..., False, True, True, ..., True`

There's a single boundary between good and bad. We need to find the first index where the predicate flips to True.

A linear scan from 1 to n would work but could take up to n API calls. Since n can be as large as 2^31 - 1, that's far too slow. The monotonic structure (all Falses then all Trues) screams binary search. We can discard half the search space with each API call, giving us O(log n) calls.

## Refining the problem, round 2 thoughts

Key refinements:

- **Search space:** versions `[1, n]` inclusive.
- **Loop condition:** Use `while left < right` rather than `left <= right`. This avoids an extra check when the range collapses to a single element and prevents infinite loops if we're not careful with updates.
- **Mid calculation:** `mid = left + (right - left) // 2`. In Python integers don't overflow, but this is the safe, language-agnostic pattern.
- **Update rules:**
  - If `isBadVersion(mid)` is True, the first bad version is at `mid` or earlier, so set `right = mid`.
  - If False, the first bad version is strictly after `mid`, so set `left = mid + 1`.
- **Termination:** When `left == right`, we've narrowed it down to exactly one version, which must be the first bad one.
- **Edge cases:** `n = 1` returns 1 immediately; `bad = 1` means all versions are bad and the search converges to 1; `bad = n` means only the last version is bad and the search converges to n.

Time complexity: O(log n) API calls. Space complexity: O(1).

## Attempted solution(s)

```python
# The isBadVersion API is already defined for you.
# def isBadVersion(version: int) -> bool:

class Solution:
    def firstBadVersion(self, n: int) -> int:
        left, right = 1, n
        
        while left < right:
            mid = left + (right - left) // 2
            if isBadVersion(mid):
                # mid is bad, so the first bad version is mid or earlier
                right = mid
            else:
                # mid is good, so the first bad version is after mid
                left = mid + 1
        
        # left == right, pointing to the first bad version
        return left
```

- **Approach:** Binary search on a monotonic predicate. We maintain an invariant that the first bad version lies within `[left, right]`. Each call to `isBadVersion` halves the search space.
- **Complexity:** Time O(log n), Space O(1). The number of API calls is logarithmic, which satisfies the requirement to minimize them.
- **Implementation detail:** `left + (right - left) // 2` avoids potential overflow in languages with fixed-width integers and is a best practice even in Python.