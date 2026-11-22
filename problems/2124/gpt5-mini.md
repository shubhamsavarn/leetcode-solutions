# [Problem 2124: Check if All A's Appears Before All B's](https://leetcode.com/problems/check-if-all-as-appears-before-all-bs/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks whether every `'a'` appears before every `'b'` in a string made only of `'a'` and `'b'`.  
That means the string must look like zero or more `'a'`s followed by zero or more `'b'`s — i.e., the pattern `a*b*`.  

If we ever see a `'b'` and then later see an `'a'`, the condition is violated.  
So a single left-to-right scan is enough: remember if we've seen a `'b'`; if we later encounter an `'a'` after that, return `False`.  
Equivalently, the forbidden substring is `"ba"` — if `"ba"` appears anywhere, the answer is `False`.

Constraints are tiny (length ≤ 100), so O(n) time and O(1) space is more than sufficient.

## Refining the problem, round 2 thoughts

Edge cases to consider:
- All `'a'`s (e.g., `"aaa"`) → `True` (no `'b'` to violate the rule).
- All `'b'`s (e.g., `"bbb"`) → `True` (no `'a'` at all, vacuously true).
- Mixed but correctly ordered (e.g., `"aaabbb"`) → `True`.
- Mixed with a `'b'` before an `'a'` (e.g., `"abab"`, `"ba"`) → `False`.

Complexity:
- Time: O(n) where n = len(s) — one pass through the string.
- Space: O(1) — only a boolean flag.

An even more concise implementation in Python is `return 'ba' not in s`, which internally does the same scan.

## Attempted solution(s)

```python
class Solution:
    def checkString(self, s: str) -> bool:
        """
        Return True if every 'a' appears before every 'b' in s.
        Equivalent to: the string must match the pattern a*b*,
        i.e., no 'b' may appear before a later 'a'.
        """
        seen_b = False
        for ch in s:
            if ch == 'b':
                seen_b = True
            elif seen_b:  # ch == 'a' and we already saw a 'b' earlier
                return False
        return True
```

- **Approach:** Scan the string once. Keep a flag `seen_b` that becomes `True` the first time we encounter a `'b'`. If we later see an `'a'` while `seen_b` is `True`, a `'b'` appeared before this `'a'`, so we return `False`. If the loop finishes without that happening, return `True`.
- **Complexity:** O(n) time, O(1) extra space.
- **Alternative one-liner:** `return 'ba' not in s` — works because `"ba"` is exactly the forbidden pattern.