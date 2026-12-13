# [Problem 1844: Replace All Digits with Characters](https://leetcode.com/problems/replace-all-digits-with-characters/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem gives us a string where even indices hold lowercase letters and odd indices hold digits. For every odd index `i`, I need to replace the digit at `s[i]` with `shift(s[i-1], s[i])`. The `shift` operation simply means: take the character at the previous even index and move forward in the alphabet by the digit's value. For example, `shift('a', 1)` becomes `'b'`.

Since Python strings are immutable, I'll convert the string to a list of characters, modify the odd indices in place, then join back into a string. I can iterate over odd indices using `range(1, len(s), 2)`. For each odd index `i`, the previous character is at `i-1`, and the digit is `s[i]`. I convert the digit character to an integer with `int()`, then compute the new character using `chr(ord(prev_char) + shift_amount)`.

The problem guarantees the result never exceeds `'z'`, so I don't need to worry about wrapping around the alphabet.

## Refining the problem, round 2 thoughts

Edge cases to consider:
- String of length 1: there are no odd indices, so the loop simply doesn't execute and we return the original string.
- Single digit shift of 0: `chr(ord(c) + 0)` correctly returns `c` itself.

Alternative approach: I could build a new string by iterating through pairs `(letter, digit)` and appending both the letter and the shifted character. This avoids list mutation but is essentially the same complexity.

Time complexity: O(n) where n is the length of the string, since we visit each odd index once and do O(1) work per index.
Space complexity: O(n) for the list conversion (or the new string we build).

## Attempted solution(s)

```python
class Solution:
    def replaceDigits(self, s: str) -> str:
        # Convert to list because strings are immutable in Python
        chars = list(s)
        
        # Iterate over all odd indices: 1, 3, 5, ...
        for i in range(1, len(s), 2):
            prev_char = chars[i - 1]          # character at the previous even index
            shift_amount = int(chars[i])       # digit at current odd index
            # shift(c, x) = the x-th character after c
            chars[i] = chr(ord(prev_char) + shift_amount)
        
        return ''.join(chars)
```

- **Approach:** Convert the string to a mutable list, iterate over odd indices with a step of 2, replace each digit using `chr(ord(previous_char) + int(digit))`, then join the list back into a string.
- **Time Complexity:** O(n), where n is the length of `s`. We process each odd index exactly once.
- **Space Complexity:** O(n) for the list of characters.
- **Key detail:** The problem guarantees `shift(s[i-1], s[i]) <= 'z'`, so no modulo/wrap-around logic is needed. `ord()` and `chr()` handle the character-to-integer and integer-to-character conversions directly.