# [Problem 2053: Kth Distinct String in an Array](https://leetcode.com/problems/kth-distinct-string-in-an-array/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)
The problem asks for the `k`-th string that appears exactly once in the array, considering the order of appearance. If there aren't enough such strings, return `""`.

A straightforward approach comes to mind:
1. Count how many times each string appears.
2. Scan the array from left to right, keeping track of how many distinct (frequency == 1) strings we've seen.
3. When we reach the `k`-th one, return it immediately.
4. If the scan finishes without finding `k` distinct strings, return `""`.

Because the array length is at most 1000, an O(n) solution with a hash map is more than efficient enough.

## Refining the problem, round 2 thoughts
- **Edge cases**: `k` might be larger than the total number of distinct strings; we must return `""`. All strings could be distinct, or none could be distinct.
- **Order matters**: We cannot just sort distinct strings; we must preserve original order, so a second pass over `arr` is required after counting frequencies.
- **Complexity**: One pass to count (`O(n)`), one pass to find the answer (`O(n)`), and a hash map of size up to `n` (`O(n)` space). This is optimal for this problem.

## Attempted solution(s)
```python
from collections import Counter
from typing import List

class Solution:
    def kthDistinct(self, arr: List[str], k: int) -> str:
        """
        Returns the k-th distinct string (appears exactly once) in arr,
        preserving the order of appearance. If fewer than k distinct
        strings exist, returns an empty string.
        """
        freq = Counter(arr)
        
        distinct_seen = 0
        for s in arr:
            if freq[s] == 1:
                distinct_seen += 1
                if distinct_seen == k:
                    return s
        
        return ""
```

- **Approach**: Use `Counter` to tally frequencies in one pass. Then iterate through `arr` again; every time we encounter a string with frequency 1, we increment a counter. When that counter equals `k`, we return the current string. If the loop ends, return `""`.
- **Time Complexity**: O(n), where n is `len(arr)` — two linear passes.
- **Space Complexity**: O(n) for the frequency map.
- **Implementation details**: `Counter` from `collections` simplifies counting; no extra imports are strictly necessary but it makes the code clean and readable.