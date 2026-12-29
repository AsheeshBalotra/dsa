# Techniques Notes (DSA interviews)

Named algorithms and techniques from the problems I solve. Related: `Checklist_String_Array.md` (the problems), `DSA_Approach_Framework.md` (how to work out a solution), `My_DSA_Mistake_Patterns.md` (the mistakes I repeat).

Each section, short and to the point: the name, the problems that use it, what it is, then one working example with a dry run. A very common technique can instead get only "when to think of it".

## 1. Kadane's algorithm

Used in:
- 53 Maximum Subarray: the problem itself
- 121 Best Time to Buy and Sell Stock: on the daily price changes
- 152 Maximum Product Subarray: track the max and the min, because a negative swaps them
- 918 Maximum Sum Circular Subarray: max(Kadane, total − minimum subarray), but Kadane alone when every number is negative, because then the formula gives 0, the empty subarray
- 1186 Maximum Subarray Sum with One Deletion: two states, with and without the deletion

**Kadane's algorithm:** finds the largest sum of a contiguous subarray in one pass, O(n) time and O(1) space. At each index, the best subarray ending there either extends the previous one or restarts here, whichever is bigger.

- **Why it works:** a negative running sum only makes later subarrays smaller, so dropping it never loses the answer.
- **Breaks when dropping a negative prefix is not safe:** products, wrap-around, length limits, an exact target sum (560 needs prefix sum + hash map).
- **Trap:** start `maxSum` from `nums[0]`, not 0. Otherwise an all-negative array such as `[-3, -1, -2]` returns 0 instead of -1.

Example, 53 Maximum Subarray:
```cpp
int currSum = 0, maxSum = nums[0];
for (int x : nums) {
    currSum = max(x, currSum + x);   // extend or restart, whichever is bigger
    maxSum = max(maxSum, currSum);
}
```

Dry run on `[-2, 1, -3, 4, -1, 2, 1, -5, 4]`:
```
x    max(x, currSum + x)    choice     currSum   maxSum
-2   max(-2, -2)            restart    -2        -2
1    max(1, -1)             restart    1         1
-3   max(-3, -2)            extend     -2        1
4    max(4, 2)              restart    4         4
-1   max(-1, 3)             extend     3         4
2    max(2, 5)              extend     5         5
1    max(1, 6)              extend     6         6       ([4, -1, 2, 1])
-5   max(-5, 1)             extend     1         6
4    max(4, 5)              extend     5         6
                                                 -> 6
```

---

## 2. Prefix sum + hash map

Used in:

| Problem                             | Key in the map                         | Value       | Seed      | Look up at `i`                 |
|-------------------------------------|----------------------------------------|-------------|-----------|--------------------------------|
| 560 Subarray Sum Equals K           | prefix                                 | count       | `{0: 1}`  | `prefix - k`                   |
| 974 Subarray Sums Divisible by K    | `prefix % k`                           | count       | `{0: 1}`  | the same remainder             |
| 523 Continuous Subarray Sum         | `prefix % k`                           | first index | `{0: -1}` | the same remainder, length ≥ 2 |
| 525 Contiguous Array                | prefix, with each 0 counted as -1      | first index | `{0: -1}` | the same prefix                |
| 1010 Pairs of Songs Divisible by 60 | `t % 60` (a pair of values, no prefix) | count       | none      | `(60 - r) % 60`                |

**Prefix sum + hash map:** `prefix[i]` is the sum of `nums[0..i]`, so `sum(j..i) = prefix[i] - prefix[j-1]`. The condition on a subarray becomes a condition on two prefixes. Walk `i` once, keep the earlier prefixes in a hash map, and look up the one prefix that makes `j..i` valid. O(n) time, O(n) space.

- **Count or longest:** to count subarrays, the map value is a count, seeded `{0: 1}`. For the longest subarray, it is the first index, seeded `{0: -1}` and written only the first time.
- **Divisible by k:** `sum(j..i) % k == 0` means `prefix[i]` and `prefix[j-1]` have the same remainder, so look up the same remainder. A sum of two values (1010) looks up the opposite one, `(k - r) % k`. See "Which remainder to look for" in `cpp-notes/Notes_math.md`.
- **Instead of a sliding window:** use it when negatives are allowed, because then the window rules fail.
- **Trap:** C++ `%` keeps the sign, so `-1 % 2` is -1, not 1. Store `((prefix % k) + k) % k`. On `[-1, 2, 9]`, k = 2, the plain `%` misses `[2]` and returns 1 instead of 2.

Example, 974 Subarray Sums Divisible by K:
```cpp
vector<int> count(k, 0);                         // remainder -> times seen
count[0] = 1;                                    // the empty prefix, so subarrays from index 0 count
int prefix = 0, ans = 0;
for (int x : nums) {
    prefix += x;
    int r = ((prefix % k) + k) % k;              // 0..k-1, even when prefix is negative
    ans += count[r];                             // earlier prefixes with the same remainder
    count[r]++;
}
```

Dry run on `[4, 5, 0, -2, -3, 1]`, k = 5:
```
x    prefix   r   count[r] before   ans   counts after (remainder: times)
                                      0     {0: 1}
4    4        4   0                 0     {0: 1, 4: 1}
5    9        4   1                 1     {0: 1, 4: 2}
0    9        4   2                 3     {0: 1, 4: 3}
-2   7        2   0                 3     {0: 1, 2: 1, 4: 3}
-3   4        4   3                 6     {0: 1, 2: 1, 4: 4}
1    5        0   1                 7     {0: 2, 2: 1, 4: 4}
                                    -> 7
```

---

## 3. Two pointers

Used in: 125, 167, 15, 11, 42 (from both ends); 26 (read and write). 75 uses three pointers: section 8.

When to think of it:
- **From both ends:** the array is sorted (or can be sorted, because no indexes are returned) and I look for a pair or triplet against a target, or the answer depends on the two ends (palindrome, container). Each step, move the pointer whose side cannot do better.
- **Read and write, same direction:** the array must be changed in place (remove, dedupe, merge). The write pointer marks the end of the part I keep, and both pointers only move forward.

---

## 4. Dynamic programming

Used in: 55 Jump Game (also has an O(n) greedy), 139 Word Break, 1143 Longest Common Subsequence. More in `../Checklist_Other_Topics.md`: 70, 198, 322.

When to think of it:
- The answer for a state is built from answers to smaller states of the same kind, and plain recursion computes the same states again and again: "number of ways", "min or max cost", "can I reach or build it".
- **Greedy first:** if one running value covers every state, a greedy is enough. In 55, the farthest reachable index replaces the whole `dp` array: O(n) time, O(1) space.
- **Top-down:** recursion + memoization, starts from the big question.
- **Bottom-up:** iteration + a table, starts from the base cases and loops in the direction where each state's inputs are already filled.
- **Cost:** time = states × choices per state × cost per choice. Space = the table, plus the call stack for top-down. In 55: n states × up to n jumps × O(1) = O(n²). In 139: n states × n cuts × O(n) per cut (`substr` plus a hash) = O(n³), or O(n · L²) when the cuts stop at the longest word, length L.
- **Without a memo:** count the paths that reach one state. In 139 the number of calls multiplies with every extra letter, so plain recursion is exponential.
- **Converting top-down to bottom-up:** the 5 steps are in section 12 below.

Full notes: sections 4 (recursion -> memoization -> iterative, top-down vs bottom-up, space optimisation, common bugs) and 5 (recursion direction) of `cpp-notes/CplusNotes.md`.

---

## 5. Fenwick tree

Used in: 315 Count of Smaller Numbers After Self (the "how many `f(j) < value`" row in step 4 of `DSA_Approach_Framework.md`). 307 Range Sum Query - Mutable is the plain version.

**Fenwick tree (binary indexed tree):** an array where `bit[i]` holds the total of a range of positions ending at `i`. The range is as long as the lowest set bit of `i`, which is `i & -i` (section 4 of `cpp-notes/Notes_bits.md`). It adds to one position and sums a prefix, both in O(log n).

What each `bit[i]` covers, for n = 8:
```
i    binary   i & -i   bit[i] holds the total of positions
1    0001     1        1
2    0010     2        1..2
3    0011     1        3
4    0100     4        1..4
5    0101     1        5
6    0110     2        5..6
7    0111     1        7
8    1000     8        1..8
```

- **Sum of positions 1..i:** add `bit[i]`, then remove the lowest set bit of `i`, and repeat until 0. `sum(7)` reads `bit[7] + bit[6] + bit[4]`, the ranges 7, 5..6 and 1..4.
- **Add to position i:** add to `bit[i]`, then add the lowest set bit to `i`, and repeat while `i <= n`. `add(3)` updates `bit[3]`, `bit[4]` and `bit[8]`, the ranges that contain 3.
- **Why O(log n):** each step of `sum` clears one bit of `i`, and each step of `add` moves `i` up to a bigger power-of-two boundary. Either way there are at most log n steps.
- **Counting values below `x`:** use the values as positions, and add 1 at a value's position when you see it. Then `sum(x - 1)` counts the values smaller than `x` seen so far.
- **Trap:** the tree is 1-indexed. `add(0, ...)` loops forever, because `0 & -0` is 0, so `i` never moves.

Example, 315 Count of Smaller Numbers After Self:
```cpp
struct Fenwick {
    vector<int> bit;                                       // 1-indexed: bit[0] is unused
    Fenwick(int n) : bit(n + 1, 0) {}
    void add(int i, int delta) {                           // count at position i += delta
        for (; i < (int)bit.size(); i += i & -i) bit[i] += delta;
    }
    int sum(int i) {                                       // total of positions 1..i
        int s = 0;
        for (; i > 0; i -= i & -i) s += bit[i];
        return s;
    }
};

vector<int> countSmaller(vector<int>& nums) {
    vector<int> sorted = nums;                             // rank the values 1..m, so
    sort(sorted.begin(), sorted.end());                    // negative and huge values fit
    sorted.erase(unique(sorted.begin(), sorted.end()), sorted.end());
    Fenwick fw(sorted.size());
    vector<int> ans(nums.size());
    for (int i = nums.size() - 1; i >= 0; i--) {           // right to left: the tree holds what is after i
        int r = lower_bound(sorted.begin(), sorted.end(), nums[i]) - sorted.begin() + 1;
        ans[i] = fw.sum(r - 1);                            // values smaller than nums[i]
        fw.add(r, 1);
    }
    return ans;
}
```

O(n log n) time, O(n) space.

Dry run on `[5, 2, 6, 1]`, ranks 1 -> 1, 2 -> 2, 5 -> 3, 6 -> 4:
```
i   nums[i]   rank   sum(rank - 1)   ans[i]   ranks seen after
3   1         1      sum(0) = 0      0        {1}
2   6         4      sum(3) = 1      1        {1, 4}
1   2         2      sum(1) = 1      1        {1, 2, 4}
0   5         3      sum(2) = 2      2        {1, 2, 3, 4}
                                     -> [2, 1, 1, 0]
```

---

## 6. Sliding window

Used in: 3 Longest Substring Without Repeating Characters, 424 Longest Repeating Character Replacement, 76 Minimum Window Substring (the flipped rules). The same "budget k" disguise as 424: 1004 Max Consecutive Ones III (the simplest form), 1208 Get Equal Substrings Within Budget, 2024 Maximize the Confusion of an Exam, 1838 Frequency of the Most Frequent Element.

**Sliding window:** `left` and `right` mark a range, and both only move forward. In the variable-size form, grow `right` one step at a time, and move `left` while the window breaks the condition. Each index enters and leaves the window once, so it is O(n) instead of the O(n²) of trying every range.

Three types, easiest to spot first:
1. **Fixed size:** the length k is given ("every window of size k"). Add the new element, remove the one k back. 643 Maximum Average Subarray I, 567 Permutation in String.
2. **Sum, positive numbers only:** keep one `int sum`. For the shortest with sum >= k (209), grow `right`, then move `left` while the sum stays >= k. Negatives break it: use section 2.
3. **A condition on what the window holds, often a budget k (hardest to spot, the one to remember):** "at most k replacements / flips", "no repeats", "contains all of `t`". Turn it into a test on one window, then pick the state the test reads: the four questions and the state table below. 3, 424, 76, 1004, 904.

> [!IMPORTANT]
> Focus on type 3: a variable-size window that needs a data structure (`count[26]`, a map, a deque) to keep its state. It is the hardest to spot, and the type I could not solve in 424. Before coding, write the state as "reads / enters / leaves" (see "State: what to keep, and how it changes" below).

When to think of it, four questions in order:
1. **Is the answer one contiguous piece?** "Longest / shortest / number of substrings or subarrays".
2. **Can I write the condition as a test on one window, with no start or target fixed in advance?** When the problem describes operations ("replace / flip / delete at most k"), the k is a budget: write what the operations cost for one window, and the test is cost <= k. In 424, every letter except the most frequent one must be replaced, so the test is `length - maxFreq <= k`.
3. **Can the test be updated in O(1) when one element enters or leaves?** Keep counts (`count[26]`), a sum, or the number of distinct values.
4. **Do the two window rules hold?** See "The two rules for a sliding window" in step 3 of `DSA_Approach_Framework.md`, and the flipped rules for a shortest window. If they break, as with sums and negative numbers, use prefix sum + hash map (section 2).

- **My brute force is the clue:** "for each start `i`, extend right while it can still be valid" scans almost the same range again when `i` moves to `i + 1`. If question 2 has an answer, the window removes that rescan. In 424 I wrote exactly this brute force and did not see the window.
- **The trap in question 2:** fixing the target in advance (in 424, "make everything equal to `s[i]`") ties the window to its start. The test must let each window pick its own best choice, such as the most frequent letter.

Shape of the loop, for "longest":
```
for each right:
    add s[right] to the window's counts
    while the window is invalid:
        remove s[left] from the counts, left++
    best = max(best, right - left + 1)
```

### State: what to keep, and how it changes

**Window state:** the values the validity test reads, kept up to date as the window moves, so the test costs O(1) instead of rescanning the window. Sometimes it is one variable, sometimes a data structure.

How to find it:
1. Write the test first (question 2), in terms of the window.
2. List what the test reads. That list is the state. Pick the smallest thing that holds it: an `int` when one number is enough, a structure only when the test needs more.
3. For each piece of state, write how it changes when an element **enters** (at `right`) and when one **leaves** (at `left`). If both are O(1), the window is O(n).

What the test reads, and the state for it:
```
the test reads             state                        enters                leaves                        example
a sum                      int sum                      sum += x              sum -= x                      209
how many of one kind       int counter                  +1 if that kind       -1 if that kind               1004 (zeros)
how many of each value     count[26] / unordered_map    count[x]++            count[x]--                    3, 424, 76
how many distinct values   count map + int distinct     distinct++ at 0 -> 1  distinct-- at 1 -> 0          904
the max or min             26 counts, monotonic deque,  compare with x        the max may have left: hard   424, 1438
                           or multiset
```

- **Leaving is the hard direction for a max or min.** When the largest element leaves, the new max is unknown without looking. With few possible values (26 letters), rescan the counts: O(26). Otherwise use a monotonic deque (1438, or 239 for a fixed size) or a `multiset` (O(log n) per step).
- **The test decides the structure.** In 1004 the test is "zeros <= k", so one counter is enough. Picking a structure first can mean a map where one `int` would do.
- **Letters of both cases:** one `vector<int>(58)` indexed by `c - 'A'`, instead of a map or 128 slots. See "Counting upper and lower case letters in one array", section 2 of `cpp-notes/Notes_strings.md`.

### Worked example: 424 Longest Repeating Character Replacement

```
Test:      window length - maxFreq <= k      (replace every letter except the most frequent one)
Reads:     the count of the most frequent letter in the window
State:     count[26], letter -> times in the window. maxFreq comes from these counts
Enters:    count[s[right]]++. maxFreq can only go up, and only to this count
Leaves:    count[s[left]]--. maxFreq may go down: rescan the 26 counts
```

```cpp
int characterReplacement(string s, int k) {
    vector<int> count(26, 0);                                  // letter -> times in the window
    int left = 0, best = 0;
    for (int right = 0; right < s.size(); right++) {
        count[s[right] - 'A']++;                               // s[right] enters
        int maxFreq = *max_element(count.begin(), count.end());
        while ((right - left + 1) - maxFreq > k) {             // more than k letters to replace
            count[s[left] - 'A']--;                            // s[left] leaves
            left++;
            maxFreq = *max_element(count.begin(), count.end());   // the max may have left: rescan 26
        }
        best = max(best, right - left + 1);
    }
    return best;
}
```

O(26 · n) time, which is O(n), and O(1) space (26 counts).

Dry run on `"AABABBA"`, k = 1:
```
right  enters  counts   window     len - maxFreq   action                        best
0      A       A1       "A"        1 - 1 = 0       valid                         1
1      A       A2       "AA"       2 - 2 = 0       valid                         2
2      B       A2 B1    "AAB"      3 - 2 = 1       valid (replace the B)         3
3      A       A3 B1    "AABA"     4 - 3 = 1       valid                         4
4      B       A3 B2    "AABAB"    5 - 3 = 2       invalid: A leaves, left = 1
               A2 B2    "ABAB"     4 - 2 = 2       invalid: A leaves, left = 2
               A1 B2    "BAB"      3 - 2 = 1       valid                         4
5      B       A1 B3    "BABB"     4 - 3 = 1       valid                         4
6      A       A2 B3    "BABBA"    5 - 3 = 2       invalid: B leaves, left = 3
               A2 B2    "ABBA"     4 - 2 = 2       invalid: A leaves, left = 4
               A1 B2    "BBA"      3 - 2 = 1       valid                         4
                                                                                 -> 4
```

- No target letter is fixed: each window uses its own most frequent letter. On `"BAAA"`, k = 1, the window `"BAAA"` needs 4 - 3 = 1 replacement, so the answer is 4, the case my per-start approach missed.

The common O(n) version never lowers `maxFreq`, and moves the window by one instead of shrinking it:
```cpp
maxFreq = max(maxFreq, ++count[s[right] - 'A']);       // only the entering letter's count went up
if ((right - left + 1) - maxFreq > k) {                // shift the window by one, never shrink it
    count[s[left] - 'A']--;
    left++;
}
best = max(best, right - left + 1);
```

- **Why a stale `maxFreq` is safe:** the answer only grows when some window has a bigger `maxFreq` than any before. A stale, too-high `maxFreq` can only keep the window at a size already reached, never make it bigger, so `best` is never wrong.
- In an interview, the rescan version is enough and easier to justify. Mention this one as the follow-up.

Both versions return 4 on `"AABABBA"` (k = 1), `"ABAB"` (k = 2) and `"BAAA"` (k = 1), and matched a brute force on 20,000 random strings.

---

## 7. Boyer-Moore voting

Used in: 169 Majority Element (the problem itself), 229 Majority Element II (every value that appears more than n/3 times: two candidates and two counts).

**Boyer-Moore voting:** finds the value that appears more than n/2 times in one pass, O(n) time and O(1) space. Keep a candidate and a count: the same value adds 1, a different value subtracts 1, and when the count is 0 the next value becomes the candidate.

- **Why it works:** each decrement cancels one pair of different values. The majority appears more than n/2 times, so the other values cannot cancel all its copies, and it is the one left.
- **Trap:** the result is only a candidate. If the problem does not promise a majority, count the candidate in a second pass.

Example, 169 Majority Element:
```cpp
int candidate = nums[0], count = 0;
for (int x : nums) {
    if (count == 0) candidate = x;          // the old candidate was cancelled out
    count += (x == candidate) ? 1 : -1;
}
return candidate;
```

Dry run on `[2, 2, 1, 1, 1, 2, 2]`:
```
x   candidate   count
2   2           1
2   2           2
1   2           1
1   2           0
1   1           1       (the count was 0, so 1 becomes the candidate)
2   1           0
2   2           1       (the count was 0, so 2 becomes the candidate)
                -> 2
```

---

## 8. Dutch national flag (three-way partition)

Used in: 75 Sort Colors (the problem itself), 2161 Partition Array According to Given Pivot, and quicksort with many duplicates (split into < pivot, == pivot and > pivot). 283 Move Zeroes and 905 Sort Array By Parity are the two-region version.

**Dutch national flag:** sorts an array of three values in one pass, O(n) time and O(1) space, by keeping four regions. Each step checks `nums[mid]`, the first unchecked value, and moves it into its region, so the unchecked region shrinks by one every step.

The four regions:
```
[0, low)       all 0s
[low, mid)     all 1s
[mid, high]    not checked yet
(high, n-1]    all 2s
```

- **The asymmetry that makes it work:** after a swap with `high`, `mid` stays, because the value that came from `high` is unchecked. After a swap with `low`, `mid` moves on, because the value that came from `low` is a 1 already checked (or `low == mid`).
- **Trap:** loop while `mid <= high`, not to the end: everything after `high` is already a 2.

Example, 75 Sort Colors:
```cpp
int low = 0, mid = 0, high = nums.size() - 1;
while (mid <= high) {
    if (nums[mid] == 0) { swap(nums[low], nums[mid]); low++; mid++; }
    else if (nums[mid] == 2) { swap(nums[mid], nums[high]); high--; }   // mid stays: the new nums[mid] is unchecked
    else mid++;
}
```

Dry run on `[2, 0, 2, 1, 1, 0]`:
```
nums                 low   mid   high   nums[mid]   action
[2, 0, 2, 1, 1, 0]   0     0     5      2           swap with high, high--
[0, 0, 2, 1, 1, 2]   0     0     4      0           swap with low, low++, mid++
[0, 0, 2, 1, 1, 2]   1     1     4      0           swap with low, low++, mid++
[0, 0, 2, 1, 1, 2]   2     2     4      2           swap with high, high--
[0, 0, 1, 1, 2, 2]   2     2     3      1           mid++
[0, 0, 1, 1, 2, 2]   2     3     3      1           mid++
                     2     4     3                  mid > high: done
-> [0, 0, 1, 1, 2, 2]
```

---

## 9. XOR cancellation

Used in: 136 Single Number (the problem itself), 268 Missing Number (XOR every index and every value), 389 Find the Difference (the same on characters), 260 Single Number III (two unpaired values: split the array by a bit where they differ). 137 Single Number II is the exception: every other value appears three times, so count each bit modulo 3 instead.

**XOR cancellation:** `a ^ a = 0` and `a ^ 0 = a`, and the order does not matter. So XOR-ing every value cancels each pair and leaves the value with no partner. O(n) time, O(1) space.

- **Why it works:** XOR works bit by bit. A bit that appears an even number of times becomes 0, so only the bits of the unpaired value survive.
- The code for 136 and 268 is in section 5 of `cpp-notes/Notes_bits.md`.

Dry run of 136 on `[4, 1, 2, 1, 2]`, `result ^= x` for each `x`:
```
x   result (binary)   result
4   100               4
1   101               5
2   111               7
1   110               6       (the second 1 cancels the first)
2   100               4       (the second 2 cancels the first)
                      -> 4
```

---

## 10. Binary search on the answer

Used in: 875 Koko Eating Bananas (the problem itself), 1011 Capacity To Ship Packages Within D Days, 1283 Find the Smallest Divisor Given a Threshold, 1482 Minimum Number of Days to Make m Bouquets, 410 Split Array Largest Sum, 69 Sqrt(x) (the largest value that works).

**Binary search on the answer:** binary search over the range of possible answers, not over the input. Guess a value `mid`, test it with a yes/no check `can(mid)` (usually one O(n) pass), and halve the range. O(n log M) time for a range of size M, O(1) space. Nothing is sorted: the candidates 1, 2, 3, ... are already in order.

- **Why it works:** the check is **monotonic**. Once `can(x)` is true it stays true for every bigger `x` (when looking for the smallest value that works). The results read `false false false true true true`, and binary search finds where they flip.
- **Why it is hard to spot:** the input array is never sorted or searched. What you search is the range of answers.

When to think of it:
- The question asks for the smallest value that works, or the largest one: "minimum speed", "least capacity", "minimize the maximum", "maximize the minimum".
- **Once a value works, every bigger value works too, so the check flips only once.** For the largest value that works it is the other way round: once a value fails, every bigger one fails. This is the key test: if the results do not flip once, binary search does not apply.
- Checking one candidate is easy (one greedy pass), but computing the answer directly is not.
- The answer is a number in a known range (1 to `max`, 0 to `sum`, up to 10⁹), too big to try one by one.
- Wording such as "within h hours", "in d days", "split into k parts".

The four steps:
1. Range: `low` is the smallest possible answer, and `high` is a value that always works.
2. Write `can(x)`.
3. Run the template below.
4. Cost: the check times log of the range.

Smallest value that works:
```cpp
int low = LOW, high = HIGH;       // HIGH must always work
while (low < high) {
    int mid = low + (high - low) / 2;
    if (can(mid)) high = mid;     // mid works: the answer is mid or smaller
    else low = mid + 1;           // mid fails: the answer is larger
}
return low;
```

- **Trap, the bounds:** `low` must be a valid answer. In 875, `low = 0` means speed 0, and `banana / 0` crashes. `high` must always work: in 875 it is the biggest pile.
- **Trap, the check:** add up the totals in `long long` if they can pass `INT_MAX`.
- **Largest value that works** (69 Sqrt(x)): flip the template and round `mid` up. With a round-down `mid`, `low = mid` never moves once `high == low + 1`, and the loop never ends:
```cpp
int mid = high - (high - low) / 2;    // rounds up; (high - low + 1) / 2 overflows at INT_MAX
if (can(mid)) low = mid; else high = mid - 1;
```

Example, 875 Koko Eating Bananas on `piles = [3, 6, 7, 11]`, `h = 8`. `can(speed)` is true when the hours needed, the sum of `ceil(pile / speed)`, are at most `h`:
```cpp
auto can = [&](int speed) {
    long long hours = 0;
    for (int b : piles) hours += (b - 1) / speed + 1;   // ceil(b / speed), needs b >= 1
    return hours <= h;
};
```

Dry run, starting with `low = 1`, `high = 11`:
```
low  high  mid  hours  can(mid)   action
1    11    6    6      true       high = 6
1    6     3    10     false      low = 4
4    6     5    8      true       high = 5
4    5     4    8      true       high = 4
4    4                            low == high: done
-> 4
```

---

## 11. Monotonic stack or priority queue?

Used in:
- Monotonic stack: 739 Daily Temperatures, 84 Largest Rectangle in Histogram
- Priority queue: 253 Meeting Rooms II, 347 Top K Frequent Elements

Both keep "the best candidates" in order, so they are easy to mix up. This is the one question that separates them:

**What decides the element I need next: its position, or its value?**

- **Position: monotonic stack.** The element you need is the nearest one on a side of the current index (the most recent one still alive). Items leave from the end only, and an item is dropped for good when a newer one makes it useless. Each item is pushed and popped once: O(n).
- **Value: priority queue.** The element you need is the smallest or the largest of everything so far, wherever it sits. Items leave because they are used up or expired, not because a newer item beat them. Each push and pop costs O(log n).

| Signal in the question                      | Stack                                | Priority queue                         |
|---------------------------------------------|--------------------------------------|----------------------------------------|
| What I want for each index                  | the nearest bigger or smaller one    | the best of everything so far          |
| An element stops mattering when             | a newer one beats it                 | it is used up or has expired           |
| Words in the question                       | next greater, previous smaller, span | k largest, earliest, cheapest, merge k |
| Does the input order matter for the answer? | yes, left and right neighbours       | no, only the values                    |
| Cost                                        | O(n)                                 | O(n log n)                             |

Why the stack failed in 253 Meeting Rooms II:
- The room you need is the one whose meeting **ends first**. That is decided by value (the smallest end time), not by position (the most recent meeting).
- A stack hands back the most recent end time. For `[[0,5],[1,10]]` the top is 10, but the room that frees first is the one that ends at 5.
- No end time can be thrown away as useless when a bigger one arrives: the 5 is still the next room to free. Nothing is "beaten", so a monotonic stack has nothing to pop. A min-heap keeps every end time and always shows the smallest.

Quick test before choosing:
1. Say what you need next in one phrase: "the nearest bigger one to my right" (stack), or "the smallest end time so far" (heap).
2. Ask: if a newer element is better than an older one, can I delete the older one for good? Yes: stack. No, the older one may still be the answer later: heap.

Related:
- **Sliding window maximum (239)** is the stack idea with a `deque`: positions expire from the front as the window moves, and a newer bigger value still beats older ones.
- **253 can also be solved without a heap:** sort the starts and the ends separately and walk both with two pointers. Same O(n log n).

---

## 12. Top-down to bottom-up DP (memoization to a table)

Used in: 1143 Longest Common Subsequence, 139 Word Break, 72 Edit Distance, 70 Climbing Stairs.

**What it is:** a recursive solution with a memo and a loop-filled table compute the same states. Converting means keeping the states and replacing the calls with table reads, filled in an order where every input is ready. Full notes: section 4 of `cpp-notes/CplusNotes.md`.

The 5 steps:
1. **Keep the state.** `dp[i][j]` means exactly what `solve(i, j)` returned.
2. **Base case becomes table size and initial values.** If `solve` returns 0 for `i >= n1 || j >= n2`, make the table `(n1 + 1) x (n2 + 1)` filled with 0. The extra row and column are the base case, so the loops need no `if`.
3. **Loop direction comes from the dependencies.** Look at which states a call asks for. If they all have larger indices, loop from large to small. The loop starts at the base case and moves back to the start.
4. **Copy the transition.** Replace each `solve(a, b)` with `dp[a][b]`.
5. **Return what the first call asked for.** `solve(0, 0)` becomes `dp[0][0]`.

- **Trap, the wrong direction:** a loop that reads a cell before it is filled gives the initial 0 silently. Check that every `dp[...]` on the right side has a larger index than the cell on the left.
- **Trap, the table size:** `n + 1`, not `n`. Without the extra row and column, `dp[i+1][j+1]` reads outside the table.
- **Space:** `dp[i]` reads only row `i + 1` and its own row, so two 1-D rows are enough: O(n2) instead of O(n1 * n2).
- **Choose top-down** when the fill order is unclear or many states are never reached. **Choose bottom-up** when the order is clear: no recursion stack, so no stack overflow.

Example, 1143 Longest Common Subsequence. Top-down:
```cpp
int solve(int i, int j, string& a, string& b, vector<vector<int>>& dp) {
    if (i >= a.size() || j >= b.size()) return 0;            // base case
    if (dp[i][j] != -1) return dp[i][j];
    int both = 0;
    if (a[i] == b[j]) both = 1 + solve(i + 1, j + 1, a, b, dp);
    return dp[i][j] = max({both, solve(i + 1, j, a, b, dp), solve(i, j + 1, a, b, dp)});
}
```
Bottom-up, step by step:
```cpp
vector<vector<int>> dp(n1 + 1, vector<int>(n2 + 1, 0));      // step 2
for (int i = n1 - 1; i >= 0; i--)                            // step 3
    for (int j = n2 - 1; j >= 0; j--)
        if (a[i] == b[j]) dp[i][j] = 1 + dp[i + 1][j + 1];   // step 4
        else dp[i][j] = max(dp[i + 1][j], dp[i][j + 1]);
return dp[0][0];                                             // step 5
```
When the characters match, taking both is always at least as good, so the `else` branch keeps only the other two.

Dry run, `a = "abc"`, `b = "ac"`. Row `i`, column `j`, with the last row and column as the base case:
```
        j=0 'a'   j=1 'c'   j=2 (end)
i=0 'a'    2         1         0
i=1 'b'    1         1         0
i=2 'c'    1         1         0
i=3 (end)  0         0         0
-> dp[0][0] = 2   ("ac")
```
Check, `dp[0][0]`: `a[0] == b[0]` is `'a' == 'a'`, so `1 + dp[1][1] = 1 + 1 = 2`.

---

## 13. Prefix and suffix arrays (fix one index)

Used in:
- 238 Product of Array Except Self: product of everything left of `i` times everything right of `i`
- 42 Trapping Rain Water: `min(maxLeft[i], maxRight[i]) - h[i]`
- 3738 Longest Non-Decreasing Subarray After Replacing at Most One Element: run ending at `i-1` + `i` + run starting at `i+1`
- 1493 Longest Subarray of 1's After Deleting One Element: ones ending at `i-1` + ones starting at `i+1`
- 845 Longest Mountain in Array: `up[i]` (rising run ending at `i`) and `down[i]` (falling run starting at `i`)

**What it is:** when the answer at index `i` depends on everything to its left and everything to its right, precompute both sides once. `L[i]` is filled left to right, `R[i]` right to left, and the answer at `i` reads `L[i-1]` and `R[i+1]` in O(1). O(n) time, O(n) space.

- **When to think of it:** "at most one change / delete / skip" on a contiguous run. Don't simulate the change: fix the changed index `i`, and join the best run on its left with the best run on its right.
- **Why it works:** the left run and the right run do not depend on what happens at `i`, so they can be computed once instead of rescanned for every `i` (the O(n²) brute force).
- **Breaks when the answer scores a pair of indices, not each index:** 11 Container With Most Water needs the distance between two lines, so "tallest on each side" is wrong there (two pointers instead). And with **k** changes instead of one, use a sliding window with a budget (424, 1004).
- **Trap, the join condition:** the two runs join only if the neighbours fit together, here `nums[i-1] <= nums[i+1]`. `nums[i]` itself is the one being replaced, so never test it.
- **Trap, the ends:** at `i = 0` there is no left run, and at `i = n-1` no right run. Use 0 for the missing side.

Example, 3738 Longest Non-Decreasing Subarray After Replacing at Most One Element:
```cpp
int longestSubarray(vector<int>& nums) {
    int n = nums.size();
    if (n <= 2) return n;
    vector<int> L(n, 1), R(n, 1);          // L[i]: run ending at i, R[i]: run starting at i
    for (int i = 1; i < n; i++)
        if (nums[i - 1] <= nums[i]) L[i] = L[i - 1] + 1;
    for (int i = n - 2; i >= 0; i--)
        if (nums[i] <= nums[i + 1]) R[i] = R[i + 1] + 1;

    int ans = 1;
    for (int i = 0; i < n; i++) {           // i = the element I replace
        int left  = i > 0     ? L[i - 1] : 0;
        int right = i < n - 1 ? R[i + 1] : 0;
        ans = max({ans, left + 1, right + 1});
        if (i > 0 && i < n - 1 && nums[i - 1] <= nums[i + 1])
            ans = max(ans, left + 1 + right);   // nums[i] bridges the two runs
    }
    return ans;
}
```

Dry run on `[1, 2, 3, 1, 2]`:
```
i   nums   L   R   left=L[i-1]   right=R[i+1]   join? nums[i-1] <= nums[i+1]   best at i
0   1      1   3   0             2              no left side                   3
1   2      2   2   1             1              1 <= 3 yes -> 1+1+1            3
2   3      3   1   2             2              2 <= 1 no                      3
3   1      1   2   3             1              3 <= 2 no                      4   ([1,2,3,x])
4   2      2   1   1             0              no right side                  2
                                                                               -> 4
```
