# [Problem 2262: Total Appeal of A String](https://leetcode.com/problems/total-appeal-of-a-string/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The brute force is obvious: enumerate every substring (O(n²) of them), compute the number of distinct characters in each, and sum. With n up to 10⁵ that's far too slow.

The appeal of a string is just the count of distinct characters. By linearity of summation, the total appeal equals the sum over all characters of "how many substrings contain this character at least once." For one fixed character, that's total substrings minus substrings that avoid it entirely. Substrings avoiding a character live entirely in the gaps between its occurrences, which is easy to compute. That gives an O(n · 26) solution, which is acceptable.

But there's an even cleaner O(n) dynamic programming view. Let `dp[i]` be the sum of appeals of all substrings **ending at index i**. When we extend substrings ending at `i-1` to include `s[i]`, most appeals stay the same, except substrings where `s[i]` is a *new* distinct character gain +1. `s[i]` is new in substring `s[j..i]` exactly when `s[i]` did not appear in `s[j..i-1]`, i.e. when `j > last[s[i]]`. There are `i - last[s[i]]` such starting positions `j`. So `dp[i] = dp[i-1] + (i - last[s[i]])`, and the answer is the sum of all `dp[i]`.

## Refining the problem, round 2 thoughts

**Why the DP works:** For each substring, its appeal equals the number of positions in it that are the *last occurrence* of their character within that substring. By iterating `i` as the right endpoint and counting substrings ending at `i` where `s[i]` is the last occurrence of `s[i]`, we count each distinct character of each substring exactly once.

**Edge cases:**
- All same character, e.g. `"aaa"`: every substring has appeal 1, answer is n(n+1)/2.
- All distinct, e.g. `"abcd"`: every substring of length L has appeal L.
- Single character: answer is 1.

**Complexity:** Time O(n), Space O(1) (a fixed 26-element array for last occurrences). Python's arbitrary-precision ints handle the result easily (max around ~1.3 × 10¹¹ for n = 10⁵).

## Attempted solution(s)

```python
class Solution:
    def totalAppeal(self, s: str) -> int:
        # last[c] stores the most recent index where character c appeared (-1 if never)
        last = [-1] * 26
        
        dp = 0   # sum of appeals of all substrings ending at the previous index
        total = 0
        
        for i, ch in enumerate(s):
            idx = ord(ch) - ord('a')
            
            # s[i] is a "new" distinct character in substrings s[j..i]
            # for j in (last[idx], i], i.e. i - last[idx] substrings.
            dp += i - last[idx]
            
            total += dp
            last[idx] = i
        
        return total
```

- **Approach:** One-pass DP. `dp` accumulates the appeal sum of substrings ending at the current position; `total` accumulates over all positions.
- **Time Complexity:** O(n), where n = len(s).
- **Space Complexity:** O(1) — only a fixed-size array of 26 integers.
- **Key insight:** `dp[i] = dp[i-1] + (i - last[s[i]])`, because extending previous substrings preserves their appeal, and exactly `i - last[s[i]]` substrings ending at `i` see `s[i]` as a brand-new distinct character.