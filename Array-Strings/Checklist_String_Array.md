# DSA Checklist: Strings and Arrays/Vectors (SDE 2)

One problem per idea. A problem is **core** if it is widely asked (in two or more of the big curated interview lists, or the best one for learning its pattern) and it teaches something no other core problem teaches. Problems that are not core but teach something new are under [Extras](#extras), optional.

**List tags:** `B` = Blind 75, `G` = Grind 75, `N` = NeetCode 150, `T` = LeetCode Top Interview 150. No tag = classic pattern problem that is not in those lists.
**★** = in a "top 25 interview questions" list. Its other 13 are in [Checklist_Other_Topics.md](../Checklist_Other_Topics.md).
**Difficulty:** E / M / H. **Premium** problems have a free copy on LintCode (number given).

**Progress:** 41 of 41 core solved. Also solved: 8 extras, 3 warm-ups.

**Order:** at most two problems in a row from one section, solved ones skipped. The first builds the concept, the second tests it. Before coding, say which pattern it is and why.
```
Round 1:  121, 3 → 20, 155 → 34, 33 → 56, 435 → 53, 55 → 54, 73 → 8 → 136 → 169 → 5, 139 → 75
Round 2:  424, 76 → 739, 84 → 875 → 253 → 1143
Round 3:  70, 198 → 91, 322 → 416, 62 → 72, 300 → 152
```
Round 3 is dynamic programming: the DP group at the end of Extras, in learning order, so the two-in-a-row rule does not apply to it. 70, 198 and 322 are in [Checklist_Other_Topics.md](../Checklist_Other_Topics.md) section 4: tick them there.

---

## Concepts revised

- [x] char arithmetic, ASCII values, `c - 'a'`, `c - '0'` (Notes_strings.md)
- [x] `stoi`, `to_string`, overflow and range (Notes_strings.md)
- [x] `substr`, `find` / `rfind`, `erase`, `reverse` (Notes_strings.md)
- [x] `tolower` / `toupper`, `isupper` / `islower` (Notes_strings.md)
- [x] Number bases: base 2, 7, 16, 64 (Notes_strings.md, Notes_bits.md)
- [x] Bit operators, precedence, two's complement (Notes_bits.md)
- [x] `vector` basics: `push_back`, `resize`, 2D vectors, `sort` with custom comparator
- [x] `unordered_map` / `unordered_set` / `map` basics
- [x] `stack`, `queue`, `deque`, `priority_queue` basics

---

## 1. Hashing and frequency
Use when: "have I seen this before?", grouping, counting in O(1).

- [x] 1. Two Sum (E) [B G N T] ★: map value to index
- [x] 242. Valid Anagram (E) [B G N T]: `freq[26]`
- [x] 49. Group Anagrams (M) [B N T]: sorted string or count as the key. [Couldn't solve]
- [x] 347. Top K Frequent Elements (M) [B N]: count, then heap or bucket sort [Couldn't solve]
- [x] 128. Longest Consecutive Sequence (M) [B N T] ★: set, start only at sequence starts, loop over the set not `nums` [Couldn't solve]
- [x] 380. Insert Delete GetRandom O(1) (M) [T]: vector + index map, swap with last

## 2. Prefix sum
Use when: range sums, products of "everything except me", "subarray sum equals k".

- [x] 238. Product of Array Except Self (M) [B G N T] ★: prefix and suffix products
- [x] 560. Subarray Sum Equals K (M): prefix sum + count map (very frequently asked)
- [x] 523. Continuous Subarray Sum (M): same remainder, store the first index, length >= 2

## 3. Two pointers
Use when: sorted array, pairs or triplets, comparing from both ends, or rewriting an array in place.

- [x] 26. Remove Duplicates from Sorted Array (E) [T]: read and write pointers, keep `nums[i]` only when it differs from the last kept value [Needs revision]
- [x] 75. Sort Colors (M) [G]: three pointers in one pass, 0s swapped to the front and 2s to the back (Dutch national flag)
- [x] 15. 3Sum (M) [B G N T] ★: sort, fix one, two pointers, skip duplicates
- [x] 11. Container With Most Water (M) [B G N T] ★: move the shorter side
- [x] 42. Trapping Rain Water (H) [G N T] ★: water = min(maxL, maxR) - h[i], only the smaller max matters: two pointers, settle the smaller side

## 4. Sliding window
Use when: "longest / shortest / count of subarray or substring with a condition".
Fixed size: add the new element, remove the old one. Variable size: grow right, shrink left while invalid.

- [x] 121. Best Time to Buy and Sell Stock (E) [B G N T]: track the minimum so far
- [x] 3. Longest Substring Without Repeating Characters (M) [B G N T] ★: last-seen index
- [x] 424. Longest Repeating Character Replacement (M) [B N] ★: window size - max freq <= k [Needs revision]
- [x] 76. Minimum Window Substring (H) [B G N T] ★: need and have counts

## 5. Stack and monotonic stack
Use when: matching brackets, evaluating expressions, "next greater / smaller element".

- [x] 20. Valid Parentheses (E) [B G N T]: stack of open brackets
- [x] 155. Min Stack (M) [G N T]: store the minimum with each value
- [x] 739. Daily Temperatures (M) [N]: stack of indexes, monotonic decreasing [Needs revision]
- [x] 84. Largest Rectangle in Histogram (H) [G N]: previous and next smaller

## 6. Binary search
Two kinds. Use the first on sorted data, and the second when the answer is a number you can test ("find the minimum value that works").

Binary search on the input (a sorted array):
- [x] 34. Find First and Last Position of Element in Sorted Array (M) [T]: lower and upper bound, `mid = lo + (hi - lo) / 2`
- [x] 33. Search in Rotated Sorted Array (M) [B G N T] ★: find the sorted half [Needs revision]

Binary search on the answer (the range of possible answers, nothing to sort; see section 10 of `DSA_Techniques.md`):
- [x] 875. Koko Eating Bananas (M) [N] ★: smallest speed that works, check one speed in O(n) [Needs revision]

## 7. Merge intervals
Use when: ranges, overlaps, meetings, scheduling. Usually sort by start first.

- [x] 56. Merge Intervals (M) [B G N T]: sort, extend or start new
- [x] 435. Non-overlapping Intervals (M) [B N]: sort by end, greedy
- [x] 253. Meeting Rooms II (M) [B N], premium, free as LintCode 919: sort starts and ends, or min-heap [Needs revision]

## 8. Kadane and greedy on arrays
Use when: best sum or reach over a contiguous range, local choice gives the global answer.

- [x] 169. Majority Element (E) [G T]: keep a candidate and a count, +1 for the same value, -1 for a different one, new candidate when the count hits 0
- [x] 53. Maximum Subarray (M) [B G N T]: Kadane, restart when sum < 0
- [x] 55. Jump Game (M) [B N T]: track the farthest reachable index [Needs revision]

## 9. Matrix and in-place arrays
Use when: 2D grids, or O(1) extra space is required.

- [x] 54. Spiral Matrix (M) [B G N T]: four boundaries [Needs revision]
- [x] 73. Set Matrix Zeroes (M) [B N T]: use first row and column as markers [Needs revision]

## 10. String manipulation and conversion
Use when: parsing, digits stored as strings, overflow.

- [x] 7. Reverse Integer (M) [N]: pop digits, check overflow before `* 10`
- [x] 151. Reverse Words in a String (M) [T]: reverse all, then each word
- [x] 8. String to Integer (atoi) (M) [G]: sign, leading zeros, clamp on overflow (the edge-case drill)

## 11. Palindromes and string DP
Use when: best substring or subsequence, or "can this string be built / matched".

- [x] 5. Longest Palindromic Substring (M) [B G N T]: expand around each center
- [x] 139. Word Break (M) [B G N T]: `dp[i]` = can split `s[0..i)` [Needs revision]
- [x] 1143. Longest Common Subsequence (M) [B N]: 2D DP

## 12. Bits (see Notes_bits.md)

- [x] 231. Power of Two (E): `n > 0 && (n & (n - 1)) == 0`
- [x] 136. Single Number (E) [N T]: XOR everything

---

## Extras

Optional, after the core. Only problems that teach something new are kept: a new structure, a new trick or a twist on a core idea (named). Repeats of a core idea are dropped, because solving them again adds nothing.

- [x] 383. Ransom Note (E) [G T]: 242 again, `freq[26]`, decrement and check negative
- [x] 1010. Pairs of Songs With Total Durations Divisible by 60 (M): 1 on remainders, look up `(60 - t % 60) % 60`
- [x] 974. Subarray Sums Divisible by K (M): 560 with the remainder as the key, fix negative `%`
- [x] 125. Valid Palindrome (E) [B G N T]: two ends moving in, `isalnum`, `tolower`
- [x] 167. Two Sum II - Input Array Is Sorted (M) [N T]: the inner loop of 15
- [ ] 239. Sliding Window Maximum (H) [N]: monotonic deque, the window version of 739
- [ ] 153. Find Minimum in Rotated Sorted Array (M) [B N T] ★: 33 with no target: compare mid with right to find the minimum (kept only because it is a ★ question)
- [ ] 4. Median of Two Sorted Arrays (H) [N T]: partition both arrays (hard, rarely worth the time)
- [ ] 48. Rotate Image (M) [B N T]: transpose, then reverse rows (a trick to remember, not a pattern)
- [ ] 287. Find the Duplicate Number (M) [N]: Floyd cycle detection, do it after 141 Linked List Cycle
- [x] 13. Roman to Integer (E) [T]: subtract if smaller than next
- [ ] 338. Counting Bits (E) [B N]: `dp[i] = dp[i >> 1] + (i & 1)`
- [ ] 371. Sum of Two Integers (M) [B N]: XOR for sum, AND + shift for carry
- [ ] 50. Pow(x, n) (M) [N T]: fast power, `long long` for `INT_MIN`
- [x] 3738. Longest Non-Decreasing Subarray After Replacing at Most One Element (M): "at most one change": fix the changed index `i`, `L[i-1] + 1 + R[i+1]` when `nums[i-1] <= nums[i+1]` `[Needs revision]`
- [x] 3872. Longest Arithmetic Sequence After Changing At Most One Element (M): 3738 with a new join: the changed value must continue both runs, so `gap == 2*d` and both run diffs equal `d`; a run of length 1 has no diff `[Needs revision]`

### Dynamic programming on arrays and strings

From the big lists, in learning order (Round 3 above). 70. Climbing Stairs, 198. House Robber and 322. Coin Change come first: they are in [Checklist_Other_Topics.md](../Checklist_Other_Topics.md) section 4, tick them there. From recursion to a table: sections 4 and 12 of `DSA_Techniques.md`.

- [ ] 91. Decode Ways (M) [B N]: `dp[i]` = ways to decode the first `i` characters; add `dp[i-1]` if the digit is not 0, add `dp[i-2]` if the two digits are 10 to 26
- [ ] 416. Partition Equal Subset Sum (M) [G N]: 0/1 knapsack, can some subset add up to `sum / 2`? Loop the sum downward so each number is used once
- [ ] 62. Unique Paths (M) [B G N]: grid, `dp[i][j] = dp[i-1][j] + dp[i][j-1]`, then keep one row
- [ ] 72. Edit Distance (M) [N T]: the 1143 table with three moves (insert, delete, replace); when one string is empty the cost is the other's length
- [ ] 300. Longest Increasing Subsequence (M) [B N T]: `dp[i]` = longest ending at `i`, O(n²); then the O(n log n) tails array with binary search
- [ ] 152. Maximum Product Subarray (M) [B N]: Kadane with two states, the max and the min ending here, because a negative swaps them
- [ ] 213. House Robber II (M) [B N]: 198 on a circle, take the better of "skip the first house" and "skip the last"
- [ ] 377. Combination Sum IV (M) [B]: 322's table with a sum instead of a min. Target as the outer loop and numbers as the inner loop counts ordered sequences (518 Coin Change II, with the coins outer, counts combinations). Trap: states that never reach the target can overflow `int`, so use `unsigned`
- [ ] 309. Best Time to Buy and Sell Stock with Cooldown (M) [N]: a state machine, three states per day (holding, just sold, resting), each from the day before
- [ ] 221. Maximal Square (M) [T]: `dp[i][j] = 1 + min(up, left, up-left)` when the cell is `'1'`

## Also solved (warm-ups, not core)
- [x] 344. Reverse String (E): two pointers swap
- [x] 387. First Unique Character in a String (E): count, then second pass
- [x] 415. Add Strings (E): one loop with `i >= 0 || j >= 0 || carry`

---

## SDE 2 interview tips
- Say the brute force first, then the optimised approach, with time and space for both.
- Mediums are the core of SDE 2 rounds. Aim to finish one in about 20 to 25 minutes.
- Check edge cases out loud: empty input, one element, all same, negatives, overflow (`INT_MIN`, `INT_MAX`).
- For each pattern above, be able to say in one line when to use it.
