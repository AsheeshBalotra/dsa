# DSA Checklist: Cache and Design Problems (SDE 2)

"Design a data structure" problems: you write a class, and every operation has a target complexity (usually O(1)). The skill is choosing **two structures that point at each other**, then keeping them in sync. LRU Cache is the one you must know cold; the others test the same skill with a different policy.

Same rules as the other checklists: **core** = widely asked and teaches something no other core problem teaches. Popular problems that repeat a core idea are under [Extras](#extras).

**List tags:** `B` = Blind 75, `G` = Grind 75, `N` = NeetCode 150, `T` = LeetCode Top Interview 150. No tag = not in those lists.
**Difficulty:** E / M / H. **Premium** problems need LeetCode Premium. I could not confirm a free LintCode copy, so a free alternative is given next to them.

**Progress:** 0 of 4 core solved. Already solved elsewhere: 380 (vector + index map, the same two-structures idea).

**Order:** this is separate from the Order block in `Array-Strings/Checklist_String_Array.md`. Start 146 only after 206 and 21 in [Checklist_Other_Topics.md](Checklist_Other_Topics.md) (pointer rewiring). 981 needs binary search (34).
```
146 → 1797 → 981 → 460
```

---

## Eviction policies (reference)

| Policy | Evicts | Structure | get / put |
|--------|--------|-----------|-----------|
| LRU | least recently used | hash map key → node, doubly linked list (front = most recent) | O(1) |
| LFU | lowest use count, ties by least recent | key → (value, freq), freq → list of keys, `minFreq` | O(1) |
| FIFO | oldest inserted | queue + map; `get` does not reorder | O(1) |
| MRU | most recently used | LRU, evict from the front (rare) | O(1) |
| TTL | expired entries | key → expiry time; check on access (lazy), or min-heap of expiry (eager) | O(1) lazy, O(log n) eager |

---

## Core

- [ ] 146. LRU Cache (M) [G N T]: hash map key → node, doubly linked list ordered by use. `get` and `put` both move the node to the front; eviction removes the tail. Dummy head and tail, so no null checks. Write the list by hand first. Then the C++ shortcut: `std::list` + `unordered_map<int, list<pair<int,int>>::iterator>`, and `splice` to the front (O(1), iterators stay valid).
- [ ] 1797. Design Authentication Manager (M): TTL. Map token → expiry time. A token that expires at `t` is already gone at `t`. `renew` only if still alive. Decide lazy vs eager expiry and say why.
- [ ] 981. Time Based Key-Value Store (M) [G N]: map key → vector of (timestamp, value). Timestamps arrive increasing, so each vector is already sorted. `get` is a binary search for the last timestamp <= t. Compare on the timestamp only: a plain `pair` compare also looks at the value and can skip the match.
- [ ] 460. LFU Cache (H): key → (value, freq), freq → list of keys (recent first), and a `minFreq`. On access, move the key from `list[f]` to `list[f+1]`; if `list[f]` is now empty and `f == minFreq`, `minFreq++`. On insert at capacity, evict the oldest key of `list[minFreq]`, then `minFreq = 1`. Each frequency bucket is a small LRU, so do 146 first.

---

## Extras

Do these after the core, in random order. Each repeats a core idea (named).

- [ ] 895. Maximum Frequency Stack (H): freq → stack, the bucket idea of 460 without eviction. A warm-up if 460 feels too big.
- [ ] 432. All O(1) Data Structure (H): doubly linked list of count buckets, each with a set of keys. `inc` / `dec` move a key to the neighbouring bucket. 460's frequency lists with harder pointer work.
- [ ] 1146. Snapshot Array (M): 981 with the array index as the key; store only the changes per index, binary search by snapshot id.
- [ ] 706. Design HashMap (E): array of buckets with chaining. Shows what `unordered_map` does underneath. 705 Design HashSet is the same idea.
- [ ] 622. Design Circular Queue (M): ring buffer, `(i + 1) % k`. Keep a size counter to tell empty from full. The fixed-size buffer behind FIFO caches.
- [ ] 933. Number of Recent Calls (E): queue, pop calls older than 3000 ms. The free version of 362, and the time-window version of 1797.
- [ ] 362. Design Hit Counter (M), premium: hits in the last 300 seconds. 933 with a follow-up: 300 buckets indexed by `t % 300` instead of a queue, so memory stays fixed when hits are heavy.
- [ ] 359. Logger Rate Limiter (E), premium: map message → last printed time, allow if `t - last >= 10`. Follow-up: the map never shrinks, so how do you drop old entries (the TTL idea of 1797)?

---

## Design-problem routine

Before coding:
1. Write the API and the target complexity of each operation.
2. Draw the two structures and what points to what (the map holds nodes, and the node holds its key so eviction can erase from the map).
3. State the invariants: map size == list size <= capacity.

Bugs to check for in 146 and 460:
- `put` on an existing key must update the value **and** move it to the front.
- Check whether the key exists **before** evicting, or you evict for nothing.
- On eviction, erase from the map as well as the list.
- Capacity 1, and `get` on a missing key.

---

## Follow-ups asked after LRU

- **Why a doubly linked list?** Removing a node from the middle in O(1) needs its `prev`. A vector shifts O(n). The map stores the node, otherwise finding it is O(n).
- **Thread safety:** `get` also changes the order, so reads need the lock too. Start with one `std::mutex`. For less contention, shard by key hash (one lock per shard), but then each shard is LRU on its own, not global LRU.
- **TTL:** keep the expiry in each node. Check it on `get` (lazy), and purge from the tail or with a min-heap of expiry times (eager).
- **Capacity in bytes, not entries:** keep `used += size(value)` and evict in a loop until it fits.
- **Generic version:** `template <class K, class V> class LRUCache`, as asked in C++ machine-coding rounds.
- **Write policies, one line each:** write-through (write to cache and store together), write-back (write to cache, flush on eviction), cache-aside (the caller checks the cache, then falls back to the store).
