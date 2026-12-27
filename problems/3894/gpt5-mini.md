# [Problem 3894: Traffic Signal Color](https://leetcode.com/problems/traffic-signal-color/description/?envType=daily-question)

## Initial thoughts (stream-of-consciousness)

This is a straightforward conditional mapping problem. We are given an integer `timer` and need to return a specific string based on its value:

- `timer == 0` → `"Green"`
- `timer == 30` → `"Orange"`
- `30 < timer <= 90` → `"Red"`
- everything else → `"Invalid"`

The constraints are tiny (`0 <= timer <= 1000`), so there are no performance concerns. The main thing to watch out for is the ordering of checks: `timer == 30` must be checked before the range `30 < timer <= 90`, otherwise `30` would incorrectly be classified as `"Red"`.

## Refining the problem, round 2 thoughts

Edge cases to verify:
- `timer = 0` → `"Green"`
- `timer = 30` → `"Orange"` (not `"Red"`)
- `timer = 31` through `90` → `"Red"`
- `timer = 91` → `"Invalid"`
- `timer = 1` through `29` → `"Invalid"`
- `timer = 1000` → `"Invalid"`

An `if-elif-else` chain is the clearest and most direct approach. A dictionary could handle the exact matches (`0` and `30`), but we'd still need a separate range check for `30 < timer <= 90`, so the simple chain is cleaner.

Time complexity: **O(1)** — just a few integer comparisons.  
Space complexity: **O(1)** — no extra data structures.

## Attempted solution(s)

```python
class Solution:
    def trafficSignalColor(self, timer: int) -> str:
        if timer == 0:
            return "Green"
        elif timer == 30:
            return "Orange"
        elif 30 < timer <= 90:
            return "Red"
        else:
            return "Invalid"
```

- **Approach:** Direct conditional checks in the required priority order. Exact matches (`0`, `30`) are checked first, followed by the inclusive range `(30, 90]`, with everything else falling through to `"Invalid"`.
- **Complexity:** O(1) time and O(1) space.
- **Key detail:** Checking `timer == 30` before the range `30 < timer <= 90` ensures `30` returns `"Orange"` rather than `"Red"`.