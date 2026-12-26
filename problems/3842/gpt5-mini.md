# [Problem 3842: Toggle Light Bulbs](https://leetcode.com/problems/toggle-light-bulbs/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

This is a straightforward simulation problem. We have 100 bulbs, all starting off. For each value in the input array, we toggle that bulb's state. At the end, we need to report which bulbs are on, sorted ascending.

Given the tiny constraints (`bulbs.length <= 100`, values between 1 and 100), any reasonable approach will work. The key observation is that toggling a bulb twice returns it to its original state, so a bulb ends up **on** if and only if it appears an **odd number of times** in `bulbs`.

I can either:
1. Simulate with a boolean array / set, flipping state on each encounter.
2. Count frequencies (or XOR parity) and collect bulbs with odd counts.

Since the output must be sorted and the domain is only 1..100, iterating from 1 to 100 in order gives sorted output for free.

## Refining the problem, round 2 thoughts

**Edge cases:**
- All bulbs toggled an even number of times → return empty list.
- Single element → return that element.
- Duplicates that cancel out (e.g., `[100, 100]`) → empty list.

**Complexity:**
- Time: O(n + 100) where n = len(bulbs). Since 100 is a small constant, this is effectively O(n).
- Space: O(100) for the state array, i.e., O(1).

**Implementation choice:**
I'll use a frequency/parity array of size 101 (index 0 unused). For each bulb `b`, I'll do `parity[b] ^= 1`. Then I scan indices 1 through 100 and collect those where `parity[i] == 1`. This avoids an explicit sort and is clean and efficient.

## Attempted solution(s)

```python
from typing import List

class Solution:
    def toggleLightBulbs(self, bulbs: List[int]) -> List[int]:
        # parity[i] == 1 means bulb i is currently on
        parity = [0] * 101  # indices 1 to 100
        
        for b in bulbs:
            parity[b] ^= 1  # toggle: 0 -> 1, 1 -> 0
        
        # Collect bulbs that are on; scanning 1..100 yields ascending order
        return [i for i in range(1, 101) if parity[i] == 1]
```

- **Approach:** Use a parity array where `parity[i]` tracks whether bulb `i` has been toggled an odd number of times. XOR with 1 flips the state on each encounter. Finally, iterate from 1 to 100 and collect bulbs with `parity[i] == 1`, which naturally produces a sorted result.
- **Time Complexity:** O(n + 100) = O(n), where n is the length of `bulbs`. We make one pass over the input and one pass over the fixed 100 bulbs.
- **Space Complexity:** O(100) = O(1) for the parity array.
- **Key detail:** Because we check bulbs in increasing order from 1 to 100, the output list is already sorted in ascending order without calling `sort()`.