# [Problem 3884: First Matching Character From Both Ends](https://leetcode.com/problems/first-matching-character-from-both-ends/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem is asking for the smallest index `i` where the character at position `i` matches the character at the mirrored position from the end, `n - i - 1`. 

This is straightforward: iterate `i` from `0` to `n-1`, compare `s[i]` with `s[n-i-1]`, and return the first `i` where they are equal. If we finish the loop without finding a match, return `-1`.

Key observations:
- We check pairs moving inward: `(0, n-1)`, `(1, n-2)`, `(2, n-3)`, etc.
- For odd-length strings, the middle index compares against itself, so it always matches (guaranteeing at least one answer for odd `n`).
- For even-length strings, there is no self-matching center, but matches can still occur.
- Since `n ≤ 100`, even an O(n²) approach would be fine, but O(n) is trivial here.

## Refining the problem, round 2 thoughts

Edge cases to verify:
- `n = 1`: `i = 0`, `n - i - 1 = 0`, so `s[0] == s[0]` → return `0`.
- Example 2 (`"abc"`): `i=0` compares `'a'` vs `'c'` (no), `i=1` compares `'b'` vs `'b'` (yes) → return `1`.
- Example 3 (`"abcdab"`): no mirrored positions match → return `-1`.

Alternative approaches:
- We could precompute reversed string and compare, but that's unnecessary overhead.
- Two-pointer from outside in would find *a* match but not necessarily the *smallest index* unless we carefully track it; simple forward iteration is cleaner.

Complexity:
- Time: O(n) — single pass through the string.
- Space: O(1) — only a few integer variables.

## Attempted solution(s)

```python
class Solution:
    def firstMatchingCharacter(self, s: str) -> int:
        n = len(s)
        for i in range(n):
            if s[i] == s[n - i - 1]:
                return i
        return -1
```

- **Approach:** Iterate `i` from `0` to `n-1` and check the mirror condition `s[i] == s[n - i - 1]`. Return the first index that satisfies it.
- **Time Complexity:** O(n), where n is the length of the string. We perform at most n character comparisons.
- **Space Complexity:** O(1), using only constant extra space.
- **Implementation Note:** The loop naturally handles both even and odd length strings. For odd-length strings, the center index always matches itself, guaranteeing a result no later than `n // 2`.