# [Problem 2301: Match Substring After Replacement](https://leetcode.com/problems/match-substring-after-replacement/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

We are given `s`, `sub`, and a list of allowed replacements `mappings`.  
For each position in `sub` we may either keep the character unchanged or replace it **at most once** with some `new` character if there is a mapping `old -> new` where `old` equals the current character.

So for a fixed window of `s` of length `len(sub)`, we need to check whether every character `sub[j]` can become `s[i+j]` by either:
- being already equal, or
- having an allowed mapping `sub[j] -> s[i+j]`.

If any starting index `i` works, return `true`.

The constraints are small enough (`|s|, |sub| ≤ 5000`) that an `O(|s|·|sub|)` scan is acceptable: at most about 25 million character checks, which easily runs within time limits in Python if we break early on mismatches.

## Refining the problem, round 2 thoughts

**Key observations:**
1. Replacements are independent per position. The phrase "Each character in sub cannot be replaced more than once" means each *position* (occurrence) can be changed at most once, not each distinct character value globally. Example 3 confirms this: both `e`s in `leetd` are replaced with `3`.
2. We never need to chain replacements (e.g., `a → b → c`) because that would require replacing the same position twice.
3. The alphabet is small (digits, uppercase, lowercase = 62 characters), so we can store allowed replacements in a fast lookup table.

**Approach:**
- Build a boolean matrix `allowed[old][new]` from `mappings`.
- For every possible start index `i` in `s` (from `0` to `len(s) - len(sub)`), compare `sub` against `s[i : i + len(sub)]`.
- For each offset `j`, accept if characters match directly or if `allowed[sub[j]][s[i+j]]` is true.
- If a full window matches, return `true`; otherwise continue.
- If no window matches, return `false`.

**Complexity:**
- Time: `O((n - m + 1) * m + |mappings|)` where `n = len(s)`, `m = len(sub)`. Worst case ~25M operations.
- Space: `O(1)` for a fixed 128×128 table (or `O(|mappings|)` if using a hash set).

## Attempted solution(s)

```python
from typing import List

class Solution:
    def matchReplacement(self, s: str, sub: str, mappings: List[List[str]]) -> bool:
        """
        Returns True if sub can be turned into a substring of s by applying
        at most one replacement per character according to mappings.
        """
        # allowed[a][b] is True if character a can be replaced by character b.
        # Using a 128x128 table covers all ASCII letters and digits.
        allowed = [[False] * 128 for _ in range(128)]
        for old, new in mappings:
            allowed[ord(old)][ord(new)] = True

        n, m = len(s), len(sub)

        # Precompute ordinal values to avoid repeated ord() calls inside loops.
        s_ords = [ord(ch) for ch in s]
        sub_ords = [ord(ch) for ch in sub]

        # Slide a window of length m over s.
        for i in range(n - m + 1):
            ok = True
            for j in range(m):
                if sub_ords[j] == s_ords[i + j]:
                    continue                      # no replacement needed
                if allowed[sub_ords[j]][s_ords[i + j]]:
                    continue                      # allowed replacement
                ok = False
                break                             # mismatch, try next window
            if ok:
                return True

        return False
```

- **Approach:** Precompute an `allowed` lookup table for replacements, then slide a window of length `len(sub)` across `s`. For each window, verify every position either matches directly or has an allowed replacement. Early break on the first mismatch keeps the average case fast.
- **Time complexity:** `O((n - m + 1) * m + |mappings|)` — at most ~25 million character checks for the maximum input size.
- **Space complexity:** `O(1)` — the `allowed` table is fixed size (`128 × 128` booleans), independent of input length.
- **Implementation details:** Converting characters to their ASCII integer values once avoids repeated `ord()` calls in the inner loop, which helps Python performance.