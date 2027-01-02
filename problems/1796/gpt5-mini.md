# [Problem 1796: Second Largest Digit in a String](https://leetcode.com/problems/second-largest-digit-in-a-string/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks for the second largest digit in an alphanumeric string. First, I need to identify which characters are digits (0-9). Then I need to find the unique digits present, because duplicates shouldn't matter—we only care about distinct values. Once I have the set of unique digits, if there are fewer than 2, I return -1. Otherwise, I need the second largest.

Since digits are only 0-9 (a tiny, fixed range), I don't need a full sort. I can track the largest and second largest in a single pass. This avoids storing extra data and keeps everything O(1) space.

## Refining the problem, round 2 thoughts

Key observations:
- Only digits matter; letters are ignored.
- We need distinct digits, so if the same digit appears multiple times, it counts once.
- If there are 0 or 1 unique digits, answer is -1.
- The digit domain is tiny (10 possible values), so tracking two variables is sufficient and optimal.

Algorithm:
1. Initialize `largest = -1` and `second_largest = -1`.
2. Iterate through each character in `s`.
3. If the character is a digit, convert to int `d`.
4. Update trackers:
   - If `d > largest`: shift `largest` down to `second_largest`, then set `largest = d`.
   - Else if `d != largest` and `d > second_largest`: set `second_largest = d`.
5. Return `second_largest`.

Complexity: O(n) time where n is string length, O(1) space.

## Attempted solution(s)

```python
class Solution:
    def secondHighest(self, s: str) -> int:
        largest = -1
        second_largest = -1
        
        for char in s:
            if char.isdigit():
                digit = int(char)
                if digit > largest:
                    second_largest = largest
                    largest = digit
                elif digit != largest and digit > second_largest:
                    second_largest = digit
        
        return second_largest
```

- **Approach:** Single-pass scan tracking the top two distinct digits seen so far.
- **Time Complexity:** O(n), where n is the length of the string. We visit each character once.
- **Space Complexity:** O(1), using only two integer variables regardless of input size.
- **Implementation Details:** Using `char.isdigit()` cleanly filters out letters. The condition `digit != largest` ensures we don't count duplicates of the current maximum as the second largest. Initializing both trackers to -1 naturally handles the "not found" case.