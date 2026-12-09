# DSA

My data structures and algorithms practice for SDE 2 interviews. All code is in C++. The goal is to learn every pattern and build the logic, not to solve many problems.

## Where to start

| If you want to...                                                  | Go to                                                                     |
|--------------------------------------------------------------------|---------------------------------------------------------------------------|
| Pick the next array or string problem                              | [Checklist_String_Array.md](Array-Strings/Checklist_String_Array.md)      |
| Work out a solution step by step                                   | [DSA_Approach_Framework.md](Array-Strings/DSA_Approach_Framework.md)      |
| See every mistake I logged, by problem (raw data)                  | [My_DSA_Mistake_Bank.md](Array-Strings/My_DSA_Mistake_Bank.md)            |
| Revise the patterns behind my mistakes before an interview         | [My_DSA_Mistake_Patterns.md](Array-Strings/My_DSA_Mistake_Patterns.md)    |
| Look up a named technique, such as Kadane's algorithm              | [DSA_Techniques.md](Array-Strings/DSA_Techniques.md)                      |
| Pick the next linked list, tree, backtracking, DP or graph problem | [Checklist_Other_Topics.md](Checklist_Other_Topics.md)                    |
| Understand how graph algorithms work                               | [graph-notes.txt](Graphs/graph-notes.txt)                                 |
| Find a graph template or problem type fast                         | [graphs-dsa-reference.md](Graphs/graphs-dsa-reference.md)                 |
| Pick the next graph problem                                        | [graph-todo.txt](Graphs/graph-todo.txt)                                   |
| Refresh C++ and the STL                                            | [cpp-notes](https://github.com/AsheeshBalotra/cpp-notes), a separate repo |

## How I practise

The three files in `Array-Strings/` work as one loop:
1. **The checklist picks the problem.** One core problem per idea, tagged with the lists it appears in (Blind 75, Grind 75, NeetCode 150, LeetCode Top Interview 150). The order takes at most two problems in a row from one section: the first builds the concept, the second tests it. Popular problems that repeat a core idea are kept as Extras.
2. **The approach notes are how I work it out:** constraints, brute force, the waste, the state, a dry run, and then "can it be better?".
3. **The mistake bank records what went wrong.** `My_DSA_Mistake_Bank.md` collects every logic and implementation mistake as raw data, tagged with the pattern behind each. Every 10 problems, `My_DSA_Mistake_Patterns.md` turns the bank into what I learn from it: the patterns ranked by how often they happen, how to think instead, and the short checklist I take into an interview.

## Repo structure

```
dsa/
├── CLAUDE.md                       rules for Claude Code sessions in this repo
├── Checklist_Other_Topics.md       linked lists, trees, backtracking, DP, graphs
├── Array-Strings/
│   ├── Checklist_String_Array.md   core array and string problems by pattern, the order, Extras
│   ├── DSA_Approach_Framework.md   the steps to work out a solution from scratch
│   ├── My_DSA_Mistake_Bank.md      the mistake bank: every mistake by problem, as raw data
│   ├── My_DSA_Mistake_Patterns.md  what the bank teaches: ranked patterns, how to think instead, the checklist
│   └── DSA_Techniques.md           named algorithms and techniques, such as Kadane's
└── Graphs/
    ├── graph-notes.txt             graph concepts and the reasoning behind them
    ├── graphs-dsa-reference.md     quick lookup: problem types, templates, Union-Find
    └── graph-todo.txt              practice checklist, grouped by priority
```

## C++ notes

The C++ and STL notes are in their own repo, [cpp-notes](https://github.com/AsheeshBalotra/cpp-notes). Its longer notes, [`CplusNotes.md`](https://github.com/AsheeshBalotra/cpp-notes/blob/main/CplusNotes.md), by topic:

| Topic                    | Sections                                                                                          |
|--------------------------|---------------------------------------------------------------------------------------------------|
| Searching and sorting    | 1 binary search, 2 `lower_bound` and `upper_bound`, 3 sort comparators                            |
| Recursion and DP         | 4 dynamic programming, 5 recursion direction                                                      |
| Trees                    | 6 ancestors and LCA, 7 tree recursion framework, 8 leaf vs null, 9 inorder and BST validation     |
| Pointer and loop tricks  | 10 slow and fast pointers, 11 loop off-by-one, 12 majority element                                |
| Graphs                   | 13 BFS: mark visited at push time, 14 adjacency list vs matrix                                    |

The C++ and STL facts that used to be in the same file (iterators, pointers, bits, strings, heaps) are now in the `Notes_*.md` files of that repo.

## Graph notes

[`graph-notes.txt`](Graphs/graph-notes.txt) explains the concepts:
- Graph and tree definitions, edge and vertex formulas
- Space complexity of adjacency lists and matrices, and avoiding TLE
- BFS vs DFS, and when to use which
- DFS path signatures (Number of Distinct Islands)
- Cycle detection in undirected and directed graphs

[`graphs-dsa-reference.md`](Graphs/graphs-dsa-reference.md) is for quick lookup:
- How to spot the problem type, and what each technique costs
- Graph problem categories and a practice list ordered by difficulty
- Adjacency list vs matrix, and why the list takes O(V + E) space
- Templates for BFS, DFS and multi-source BFS, with the common traps
- Union-Find implementation, and when to use it instead of DFS or BFS
- Notes from the problems I solved

[`graph-todo.txt`](Graphs/graph-todo.txt) tracks practice: what's done, the remaining topics in three priority tiers, and a suggested order.
