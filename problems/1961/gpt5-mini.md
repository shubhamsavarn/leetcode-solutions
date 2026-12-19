# [Problem 1961: Check If String Is a Prefix of Array](https://leetcode.com/problems/check-if-string-is-a-prefix-of-array/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks whether string `s` can be formed by concatenating the first `k` strings from `words` for some positive `k`. This means we must take words in order, starting from index 0, and build up a concatenated string. At any point, if the built string exactly equals `s`, we return `true`. If the built string ever becomes longer than `s` or stops matching `s` as a prefix, we can stop early and return `false`.

A straightforward way is to keep appending words to a running string and compare it to `s` after each append. However, repeatedly concatenating strings can be inefficient in Python because strings are immutable. A better approach is to use an index pointer into `s` and verify each word matches the corresponding substring of `s` without building intermediate strings.

## Refining the problem, round 2 thoughts

Key observations:
1. We must use words **in order** from the beginning of `words`.
2. We need an **exact** match of `s` after consuming some positive number of words—not just that `s` is a prefix of the concatenation.
3. As soon as the concatenated length exceeds `len(s)`, it can never equal `s` later because we only add more characters.
4. If a word doesn't match the corresponding slice of `s`, we can immediately return `false`.

Edge cases to consider:
- `s` is matched exactly by the first word.
- `s` is matched exactly by all words.
- The concatenation of all words is shorter than `s` → return `false`.
- A word in the middle causes the concatenation to overshoot `len(s)` → return `false`.

Time complexity: We touch each character of `s` at most once, and we stop as soon as we fail or succeed. So it's effectively `O(len(s) + total characters compared)`, bounded by `O(len(s))` in practice because we stop once `i` reaches or exceeds `len(s)`. Space complexity: `O(1)` extra space using the pointer approach.

## Attempted solution(s)

```python
class Solution:
    def isPrefixString(self, s: str, words: List[str]) -> bool:
        i = 0  # current index in s
        
        for word in words:
            n = len(word)
            # If the word would overshoot s, or doesn't match the slice of s, fail fast
            if i + n > len(s) or s[i:i + n] != word:
                return False
            
            i += n
            
            # Exact match found after consuming some positive number of words
            if i == len(s):
                return True
        
        # Ran out of words without fully matching s
        return False
```

- **Approach:** Use a pointer `i` into `s`. Iterate through `words` in order. For each word, verify it matches `s[i:i+len(word)]`. Advance `i` by the word's length. If `i` ever equals `len(s)`, we've successfully built `s` from a prefix of `words`, so return `True`. If a word mismatches or would push `i` beyond `len(s)`, return `False` immediately. If the loop ends without `i == len(s)`, return `False`.
- **Time Complexity:** `O(len(s))` effectively, since each character of `s` is compared at most once and we stop early on mismatch or completion.
- **Space Complexity:** `O(1)` extra space (only integer pointers are used).
- **Implementation detail:** The check `i + n > len(s)` prevents slicing beyond the string and handles the case where a word is longer than the remaining portion of `s`. Python slicing is safe, but this explicit check makes the intent clear and avoids unnecessary work.