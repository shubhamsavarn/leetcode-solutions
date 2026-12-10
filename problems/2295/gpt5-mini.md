# [Problem 2295: Replace Elements in an Array](https://leetcode.com/problems/replace-elements-in-an-array/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

The problem asks us to apply a sequence of replacement operations to an array of distinct integers. Each operation says: replace value `old` with value `new`. We are guaranteed that `old` currently exists in the array and `new` does not.

The straightforward approach is: for each operation, scan the array to find `old`, then replace it with `new`. That's O(n) per operation, giving O(n·m) overall. With n and m up to 10⁵, that's 10¹⁰ operations—way too slow.

We need O(1) lookup to find where a value currently lives in the array. Since all values are distinct, a hash map from `value → index` is perfect. We build it once in O(n), then for each operation we look up the index of `old`, update `nums[index] = new`, and fix the map so `new` points to that same index while `old` is removed.

One thing to watch: values can be swapped around in chains (e.g., 1→3, then 3→2). As long as we keep the map in sync after every single operation, later lookups will still find the correct current index.

## Refining the problem, round 2 thoughts

- **Constraints:** n, m ≤ 10⁵, values up to 10⁶. O(n + m) time and O(n) space is easily acceptable.
- **Guarantees:** `operations[i][0]` exists in `nums` at the time of the operation; `operations[i][1]` does not. This means we never have to handle collisions where `new` is already present in the map.
- **Edge cases:** 
  - Single element array.
  - Long chains of replacements (e.g., 1→2, 2→3, 3→4...).
  - A value that was replaced can later be reintroduced as a `new` value (Example 2 shows this: 1 is replaced by 3, then 2 is replaced by 1).
- **Implementation detail:** We must update both the array and the dictionary atomically per operation. After `nums[idx] = new`, we do `del val_to_idx[old]` and `val_to_idx[new] = idx`.

## Attempted solution(s)

```python
from typing import List

class Solution:
    def arrayChange(self, nums: List[int], operations: List[List[int]]) -> List[int]:
        # Map each value to its current index in nums
        val_to_idx = {val: i for i, val in enumerate(nums)}
        
        for old_val, new_val in operations:
            idx = val_to_idx[old_val]      # O(1) lookup
            nums[idx] = new_val             # Update the array
            
            # Keep the map consistent: old value leaves, new value arrives at idx
            del val_to_idx[old_val]
            val_to_idx[new_val] = idx
        
        return nums
```

- **Approach:** Build a hash map `value → index` once. For each operation `[old, new]`, fetch the index of `old` in O(1), overwrite `nums[index]` with `new`, and update the map so `new` points to that index while `old` is removed.
- **Time Complexity:** O(n + m) — O(n) to build the map, O(1) per operation for m operations.
- **Space Complexity:** O(n) — the hash map stores at most n entries.
- **Key detail:** Because all values are distinct and `new` is guaranteed not to exist in `nums` at the time of each operation, there are no key collisions when inserting `new` into the map. Chains of replacements are handled correctly since the map always reflects the current position of every value present in the array.