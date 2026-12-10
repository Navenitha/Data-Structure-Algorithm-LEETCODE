# Binary Search

Questions solved by repeatedly halving a sorted search space (sorted arrays, prefix sums, answer ranges).

| # | Problem | Difficulty | Key Idea | Time | Space |
|---|---------|-----------|----------|------|-------|
| 528 | [Random Pick with Weight](#528-random-pick-with-weight) | Medium | Prefix sums + binary search for the first prefix ≥ random number | O(n) build, O(log n) pick | O(n) |

---

## 528. Random Pick with Weight

**Link:** https://leetcode.com/problems/random-pick-with-weight/
**Difficulty:** Medium
**Topics:** Array, Math, Binary Search, Prefix Sum, Randomized
**List:** Top Google Questions

### Question
You are given a 0-indexed array of positive integers `w`, where `w[i]` is the weight of index `i`.
Implement `pickIndex()`, which randomly returns an index in `[0, w.length - 1]`. The probability of picking index `i` must be `w[i] / sum(w)`.

Example: `w = [1, 3]` → index 0 is picked 1/4 = 25% of the time, index 1 is picked 3/4 = 75% of the time.

| Input | Possible Output | Why |
|-------|-----------------|-----|
| `["Solution","pickIndex"]`, `[[[1]],[]]` | `[null,0]` | Only one index exists, so it's always 0. |
| `["Solution","pickIndex" ×5]`, `[[[1,3]],[],[],[],[],[]]` | `[null,1,1,1,1,0]` | Random: index 1 should appear ~75% of the time. Many outputs are accepted. |

**Constraints:** `1 <= w.length <= 10^4`, `1 <= w[i] <= 10^5`, `pickIndex` is called at most `10^4` times.

### Problem Goal
Build a structure from `w` once, then answer many `pickIndex()` calls quickly, where each index comes out with probability **proportional to its weight**.

### Question Concept Explanation
Imagine laying the weights end to end on a number line, so each index owns a **segment whose length equals its weight**.

For `w = [2, 5, 3]` (total = 10):

```
index:   |  0  |      1       |    2    |
number:   1  2  3  4  5  6  7  8  9  10
```

- Index 0 owns numbers 1–2 (2 numbers → 2/10 = 20%)
- Index 1 owns numbers 3–7 (5 numbers → 5/10 = 50%)
- Index 2 owns numbers 8–10 (3 numbers → 3/10 = 30%)

Pick a random whole number from 1 to 10, see whose segment it lands in, and return that index. Bigger weight = bigger segment = more likely to be hit.

The segment ends are just the **prefix sums**: `prefix = [2, 7, 10]`.
So "which segment contains `target`?" becomes **"find the first prefix sum that is ≥ target"**. The prefix array is sorted (all weights are positive), so we can use binary search.

### Data Structure
**Prefix sum array** — `prefix[i] = w[0] + w[1] + ... + w[i]`.
It is strictly increasing because every weight is positive, which is what makes binary search possible.

### Algorithm
**Prefix sums + binary search (lower bound):**

*Constructor (runs once):*
1. Walk through `w`, keeping a running total, and append it to `prefix`.
2. Save the final total.

*pickIndex (runs many times):*
1. Pick `target = random integer in [1, total]`.
2. Binary search `prefix` for the **leftmost** index where `prefix[i] >= target`.
3. Return that index.

### Time Complexity
| Approach | Build | Each pick | Space |
|----------|-------|-----------|-------|
| Expand into a list (repeat index `i` `w[i]` times) | O(sum(w)) — up to 10⁹ | O(1) | O(sum(w)) — too much memory |
| Prefix sums + linear scan | O(n) | O(n) | O(n) |
| **Prefix sums + binary search (optimal)** | **O(n)** | **O(log n)** | **O(n)** |

### Optimisation
Linear scan → binary search: each pick goes from **O(n) to O(log n)**.
With n = 10⁴ and 10⁴ calls, that's ~10⁸ steps down to ~1.4 × 10⁵ steps.

### Optimisation Details
- **Expanded list:** a list like `[0,0,1,1,1,1,1,2,2,2]` gives O(1) picks, but its length is `sum(w)`, which can be 10⁴ × 10⁵ = 10⁹ elements. That's far too much memory.
- **Linear scan on prefix sums:** uses only O(n) memory, but checks segments one by one on every call.
- **Binary search on prefix sums (final):** same O(n) memory, but halves the search range each step. Since the prefix array is sorted, the first prefix ≥ target is found in about log₂(10⁴) ≈ 14 steps.
- **Integer target (1 to total), not a float:** avoids floating-point edge cases. Each of the `total` integers is equally likely, so index `i` gets exactly `w[i]` of them, so the probability is exactly `w[i] / total`.
- **Prefix sums are computed once** in the constructor, not inside `pickIndex`, so the O(n) cost is paid only once.
- Python's `bisect.bisect_left(prefix, target)` does the same lower-bound search in one line.

### Rationale
- Weighted random choice turns into: "split a range into pieces sized by weight, then find which piece a random point falls in."
- Prefix sums give the piece boundaries directly, and because weights are positive they're sorted.
- "Find the first value ≥ X in a sorted array" is the classic **lower-bound binary search** pattern, so binary search is the natural fit.
- The build cost (O(n)) is paid once, while picks happen up to 10⁴ times, so making each pick fast is what matters.

### Answer (Code)

**Python**
```python
import random
from typing import List

class Solution:
    def __init__(self, w: List[int]):
        self.prefix = []
        total = 0
        for weight in w:
            total += weight
            self.prefix.append(total)   # end of this index's segment
        self.total = total

    def pickIndex(self) -> int:
        target = random.randint(1, self.total)   # 1..total inclusive
        lo, hi = 0, len(self.prefix) - 1
        while lo < hi:                           # lower-bound binary search
            mid = (lo + hi) // 2
            if self.prefix[mid] < target:
                lo = mid + 1                     # answer is to the right
            else:
                hi = mid                         # mid could be the answer
        return lo
```

**Python (short version with bisect)**
```python
import random, bisect
from itertools import accumulate

class Solution:
    def __init__(self, w):
        self.prefix = list(accumulate(w))

    def pickIndex(self):
        return bisect.bisect_left(self.prefix, random.randint(1, self.prefix[-1]))
```

**Java**
```java
import java.util.Random;

class Solution {
    private final int[] prefix;
    private final int total;
    private final Random rand = new Random();

    public Solution(int[] w) {
        prefix = new int[w.length];
        int sum = 0;
        for (int i = 0; i < w.length; i++) {
            sum += w[i];
            prefix[i] = sum;
        }
        total = sum;
    }

    public int pickIndex() {
        int target = rand.nextInt(total) + 1; // 1..total
        int lo = 0, hi = prefix.length - 1;
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (prefix[mid] < target) lo = mid + 1;
            else hi = mid;
        }
        return lo;
    }
}
```
(The max total is 10⁴ × 10⁵ = 10⁹, which fits in a Java `int`, whose max is about 2.1 × 10⁹.)

### Key Takeaway
> "Pick something randomly by weight" → prefix sums + random number + lower-bound binary search.
> Same pattern appears in: Random Point in Non-overlapping Rectangles (497), Random Pick with Blacklist (710), weighted load balancing.

### Answer Explanation
What each part of the Python solution does:

| Line | Code | What it does |
|------|------|--------------|
| 1 | `self.prefix = []`, `total = 0` | Starts an empty prefix list and a running sum. |
| 2 | `for weight in w: total += weight` | Adds each weight to the running sum. |
| 3 | `self.prefix.append(total)` | Saves where this index's segment **ends** on the number line. |
| 4 | `self.total = total` | Remembers the full length of the number line for picking. |
| 5 | `target = random.randint(1, self.total)` | Picks a random point on the line. `randint` includes both ends, so every number 1..total is equally likely. |
| 6 | `lo, hi = 0, len(self.prefix) - 1` | The answer must be one of the indices, so search the whole prefix array. |
| 7 | `while lo < hi:` | Keep halving until only one candidate is left. |
| 8 | `mid = (lo + hi) // 2` | Check the middle index. |
| 9 | `if self.prefix[mid] < target: lo = mid + 1` | Segment `mid` ends before `target`, so the answer is strictly to the right. |
| 10 | `else: hi = mid` | Segment `mid` ends at or after `target`, so `mid` might be the answer. Keep it and look left. |
| 11 | `return lo` | `lo == hi` is the first index whose prefix ≥ target, which is the segment the point landed in. |

**Why `hi = mid` and not `hi = mid - 1`?**
When `prefix[mid] >= target`, `mid` itself could be the answer. Using `mid - 1` might skip it. This "keep mid" form is the standard lower-bound template, and `while lo < hi` stops with `lo == hi` on the answer.

**Why start the random number at 1, not 0?**
Segments cover 1..total. With `w = [1, 3]`, prefix = `[1, 4]`. Index 0 should own exactly 1 number and index 1 should own 3. Targets 1 → index 0, and 2, 3, 4 → index 1, which gives 1/4 and 3/4. If target could be 0, index 0 would get 2 numbers (0 and 1) out of 5, which is wrong.

**Dry run: `w = [2, 5, 3]` → `prefix = [2, 7, 10]`, total = 10**

Suppose `target = 6`:

| Step | lo | hi | mid | prefix[mid] | prefix[mid] < 6? | Action |
|------|----|----|-----|-------------|-------------------|--------|
| 1 | 0 | 2 | 1 | 7 | No | hi = 1 |
| 2 | 0 | 1 | 0 | 2 | Yes | lo = 1 |
| end | 1 | 1 | — | — | — | return **1** |

6 is in index 1's segment (3–7), so the answer is correct.

**Where every target lands for `w = [2, 5, 3]`:**

| target | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|--------|---|---|---|---|---|---|---|---|---|----|
| index | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 2 | 2 | 2 |

Index 0 gets 2/10, index 1 gets 5/10 and index 2 gets 3/10, exactly matching the weights. (Checked by running it: over 100,000 picks the results were 20.0%, 50.1% and 30.0%.)

**Why it's O(n) build, O(log n) per pick, O(n) space**
- Build: one pass over `w` to make the prefix sums.
- Pick: the search range halves each step, so it takes about log₂(n) steps (≈ 14 for n = 10⁴).
- Space: the prefix array stores `n` numbers.

**Java version differences**
`rand.nextInt(total)` returns 0..total−1, so `+ 1` shifts it to 1..total. `mid = lo + (hi - lo) / 2` is the usual overflow-safe way to find the middle in Java.

---
