# [Problem 3545: Minimum Deletions for At Most K Distinct Characters](https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks for the minimum deletions so that the resulting string has at most `k` distinct characters. Since we can only delete characters (not change or add them), the only way to reduce the number of distinct characters is to completely remove all occurrences of some characters. Partially deleting a character doesn't help because it still counts as distinct.

So the strategy is clear:
1. Count how many distinct characters we currently have.
2. If it's already ≤ k, answer is 0.
3. Otherwise, we must eliminate exactly `distinct - k` characters entirely.
4. To minimize deletions, we should eliminate the characters with the smallest frequencies first.

This is a classic greedy approach: sort frequencies ascending and sum the smallest ones until we've removed enough distinct characters.

## Refining the problem, round 2 thoughts

Edge cases to verify:
- `k` is greater than or equal to the number of distinct characters → 0 deletions.
- `k = 1` → keep only the most frequent character, delete everything else.
- All characters are the same → distinct count is 1, so if k ≥ 1, answer is 0.

Constraints are tiny (`s.length ≤ 16`, alphabet size 26), so even exponential solutions would pass, but the greedy O(n + d log d) approach is optimal and trivial to implement.

Alternative: Since alphabet is only 26 lowercase letters, we could use an array of size 26 instead of a hash map, but `Counter` is cleaner and just as efficient.

## Attempted solution(s)

```python
from collections import Counter

class Solution:
    def minDeletions(self, s: str, k: int) -> int:
        # Count frequency of each character
        freq = Counter(s)
        distinct = len(freq)
        
        # Already satisfies the condition
        if distinct <= k:
            return 0
        
        # Sort frequencies ascending so we can remove the rarest characters first
        frequencies = sorted(freq.values())
        
        # Number of distinct characters we must eliminate entirely
        to_remove = distinct - k
        
        # Sum the frequencies of the characters we delete completely
        return sum(frequencies[:to_remove])
```

- **Approach:** Greedy. Count character frequencies, then if there are more than `k` distinct characters, remove all occurrences of the `distinct - k` least frequent characters.
- **Time Complexity:** O(n + d log d), where `n = len(s)` and `d` is the number of distinct characters (at most 26). Effectively O(n) given the constraints.
- **Space Complexity:** O(d) for the frequency map, at most O(26) = O(1).
- **Key Insight:** To reduce the distinct count, a character must be removed entirely; partial removal doesn't help. Therefore, always drop the characters with the smallest counts first to minimize total deletions.