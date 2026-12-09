# Arrays & Hashing

Questions solved with arrays plus a hash map / hash set for fast lookups.

| # | Problem | Difficulty | Key Idea | Time | Space |
|---|---------|-----------|----------|------|-------|
| 1 | [Two Sum](#1-two-sum) | Easy | Hash map of value → index, look up the complement | O(n) | O(n) |

---

## 1. Two Sum

**Link:** https://leetcode.com/problems/two-sum/
**Difficulty:** Easy
**Topics:** Array, Hash Table

### Question
Given an array of integers `nums` and an integer `target`, return the indices of the two numbers that add up to `target`.
Each input has exactly one solution, and you may not use the same element twice. The answer can be returned in any order.

| Input | Output | Why |
|-------|--------|-----|
| `nums = [2,7,11,15], target = 9` | `[0,1]` | 2 + 7 = 9 |
| `nums = [3,2,4], target = 6` | `[1,2]` | 2 + 4 = 6 |
| `nums = [3,3], target = 6` | `[0,1]` | 3 + 3 = 6 |

**Constraints:** `2 <= nums.length <= 10^4`, `-10^9 <= nums[i], target <= 10^9`, exactly one valid answer.
**Follow-up:** Can you do better than O(n²)?

### Problem Goal
Find **two different positions** `i` and `j` such that `nums[i] + nums[j] == target`, and return the positions (indices), not the values.

### Question Concept Explanation
For every number `x`, the partner we need is fixed: `target - x` (called the **complement**).
So the question becomes: *"Have I already seen the complement of the current number?"*
If we can answer that in O(1), we only need one pass through the array.

Example walk-through with `nums = [2,7,11,15], target = 9`:

| i | num | complement (9 - num) | seen before? | seen map after step |
|---|-----|----------------------|--------------|---------------------|
| 0 | 2 | 7 | No | {2: 0} |
| 1 | 7 | 2 | **Yes → index 0** | return `[0, 1]` |

### Data Structure
**Hash map (dictionary)** — key = number's value, value = its index.
Gives average O(1) insert and lookup.

### Algorithm
**One-pass hash map (complement lookup):**
1. Create an empty map `seen`.
2. Loop through `nums` with index `i`:
   - `complement = target - nums[i]`
   - If `complement` is in `seen`, return `[seen[complement], i]`.
   - Otherwise store `seen[nums[i]] = i`.
3. (Never reached, since a solution is guaranteed.)

### Time Complexity
| Approach | Time | Space |
|----------|------|-------|
| Brute force (check every pair) | O(n²) | O(1) |
| Sort + two pointers (keep original indices) | O(n log n) | O(n) |
| **One-pass hash map (optimal)** | **O(n)** | **O(n)** |

### Optimisation
Brute force → Hash map: from **O(n²) to O(n)** time, by trading O(n) extra memory.

### Optimisation Details
- **Brute force:** two nested loops test every pair `(i, j)` — about n²/2 checks (≈ 50 million for n = 10⁴).
- **Two-pass hash map:** first pass stores every value → index, second pass looks up each complement. O(n) but goes through the array twice and needs a check `seen[complement] != i`.
- **One-pass hash map (final):** check for the complement **before** inserting the current number. This:
  - finishes as soon as the pair is found,
  - automatically prevents using the same element twice (the current element isn't in the map yet),
  - handles duplicates like `[3,3]` correctly — the first 3 is stored, the second 3 finds it.
- Sorting + two pointers is not better here because sorting loses the original indices and costs O(n log n).

### Rationale
- We must return **indices**, so we need a structure that remembers where each value was — a hash map does that directly.
- Every element's partner is known in advance (`target - x`), so the problem is really a **lookup** problem, and hash maps are the standard tool for fast lookup.
- Trading O(n) space for O(n) time is the right trade-off at n = 10⁴; brute force would be far slower.

### Answer (Code)

**Python**
```python
from typing import List

class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
        seen = {}                      # value -> index
        for i, num in enumerate(nums):
            complement = target - num
            if complement in seen:     # partner already seen
                return [seen[complement], i]
            seen[num] = i              # store after checking (no reuse of same element)
        return []
```

**Java**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        Map<Integer, Integer> seen = new HashMap<>(); // value -> index
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (seen.containsKey(complement)) {
                return new int[] { seen.get(complement), i };
            }
            seen.put(nums[i], i);
        }
        return new int[0];
    }
}
```

**Brute force (for comparison)**
```python
class Solution:
    def twoSum(self, nums, target):
        n = len(nums)
        for i in range(n):
            for j in range(i + 1, n):
                if nums[i] + nums[j] == target:
                    return [i, j]
```

### Key Takeaway
> "Find a pair that sums to X" → store what you've seen in a hash map and look up `X - current`.
> Same pattern appears in: 4Sum II, Subarray Sum Equals K, Two Sum IV (BST), Pairs with given difference.

### Answer Explanation
What each line of the Python solution does:

| Line | Code | What it does |
|------|------|--------------|
| 1 | `seen = {}` | Creates an empty dictionary that remembers each number we've passed (key) and where it was (value = index). |
| 2 | `for i, num in enumerate(nums):` | Goes through the array once. `enumerate` gives both the index `i` and the value `num`. |
| 3 | `complement = target - num` | Works out the exact number that would pair with `num` to make `target`. |
| 4 | `if complement in seen:` | Checks in O(1) whether that partner appeared earlier in the array. |
| 5 | `return [seen[complement], i]` | Found it: return the partner's stored index and the current index. The partner came first, so its index is smaller. |
| 6 | `seen[num] = i` | No partner yet, so save the current number so a **later** number can pair with it. |
| 7 | `return []` | Safety return. Never reached, because the problem guarantees one answer. |

**Why check first, then store?**
If we stored `num` before checking, a number could pair with **itself**. For example, with `nums = [3, 2, 4], target = 6`, the 3 would find its own 3 and wrongly return `[0, 0]`. Checking first means the map only holds numbers from earlier positions, so `i` and `seen[complement]` are always different indices.

**Dry run: `nums = [3, 2, 4], target = 6`**

| i | num | complement | `complement in seen`? | Action | `seen` after |
|---|-----|-----------|-----------------------|--------|--------------|
| 0 | 3 | 3 | No (map empty) | store 3 → 0 | {3: 0} |
| 1 | 2 | 4 | No | store 2 → 1 | {3: 0, 2: 1} |
| 2 | 4 | 2 | **Yes, at index 1** | return `[1, 2]` | — |

**Dry run: `nums = [3, 3], target = 6` (duplicates)**

| i | num | complement | `complement in seen`? | Action | `seen` after |
|---|-----|-----------|-----------------------|--------|--------------|
| 0 | 3 | 3 | No (map empty) | store 3 → 0 | {3: 0} |
| 1 | 3 | 3 | **Yes, at index 0** | return `[0, 1]` | — |

The duplicate is handled correctly because the first 3 is already stored when the second 3 looks for its partner.

**Why it's O(n) time and O(n) space**
- Time: the loop runs at most `n` times, and each dictionary lookup and insert takes O(1) on average.
- Space: in the worst case (the pair is at the very end) the dictionary stores up to `n − 1` numbers.

**Java version differences**
The logic is the same. `HashMap.containsKey()` does the lookup, `get()` reads the index, `put()` stores it, and the answer is returned as `new int[] {a, b}`.

---
