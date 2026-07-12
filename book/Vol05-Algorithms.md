# 📘 Volume 5 — Algorithms

> Sorting complexities, searching, and graph algorithms are exam staples. Every algorithm here needs: what it does, its complexity, and a dry-run you can reproduce on paper.

## Table of Contents
1. [What is an Algorithm?](#1-what-is-an-algorithm)
2. [Complexity Analysis](#2-complexity-analysis)
3. [Searching](#3-searching)
4. [Sorting](#4-sorting)
5. [Recursion & Divide and Conquer](#5-recursion--divide-and-conquer)
6. [Greedy Algorithms](#6-greedy-algorithms)
7. [Dynamic Programming](#7-dynamic-programming)
8. [Backtracking](#8-backtracking)
9. [Two Pointer & Sliding Window](#9-two-pointer--sliding-window)
10. [Graph Traversal (BFS/DFS)](#10-graph-traversal-bfsdfs)
11. [Topological Sort](#11-topological-sort)
12. [Shortest Path (Dijkstra, Bellman-Ford, Floyd-Warshall)](#12-shortest-path)
13. [Minimum Spanning Tree (Kruskal, Prim)](#13-minimum-spanning-tree)
14. [String Algorithms (KMP, Rabin-Karp)](#14-string-algorithms)
15. [Algorithm Complexity Summary](#15-algorithm-complexity-summary)
16. [Chapter Question Bank](#-chapter-question-bank)
17. [Cheat Sheet](#-cheat-sheet)
18. [Revision Notes](#-revision-notes)

---

## 1. What is an Algorithm?

An **algorithm** is a finite, well-defined, step-by-step procedure to solve a problem.

**Characteristics (memory trick "FIDEO"):** **F**initeness, **I**nput (0+), **D**efiniteness (unambiguous), **E**ffectiveness (basic feasible steps), **O**utput (1+).

**Ways to express:** natural language, **pseudocode**, **flowchart**, actual code.

**Design paradigms:** Brute force, Divide & Conquer, Greedy, Dynamic Programming, Backtracking, Branch & Bound.

---

## 2. Complexity Analysis

- **Time complexity** — how runtime grows with input size n.
- **Space complexity** — how memory grows with n.

**Notations:** Big-O (worst/upper), Big-Ω (best/lower), Big-Θ (tight).

**How to compute:** count dominant operations; drop constants and lower-order terms.
- Single loop → O(n). Nested loops → O(n²). Halving each step → O(log n). Recurrence → Master Theorem.

**Master Theorem** for `T(n) = aT(n/b) + O(n^d)`:
```
if d > log_b(a)   → O(n^d)
if d = log_b(a)   → O(n^d log n)
if d < log_b(a)   → O(n^(log_b a))
```
Example: Merge sort `T(n)=2T(n/2)+O(n)` → a=2,b=2,d=1, d=log₂2=1 → **O(n log n)**.

---

## 3. Searching

### Linear Search — O(n)
Check each element sequentially. Works on **unsorted** data.
```c
for (i=0;i<n;i++) if (a[i]==key) return i;
return -1;
```

### Binary Search — O(log n)
Requires a **sorted** array. Repeatedly halve the search space.
```c
int lo=0, hi=n-1;
while (lo<=hi){
    int mid=lo+(hi-lo)/2;          // avoids overflow
    if (a[mid]==key) return mid;
    else if (a[mid]<key) lo=mid+1;
    else hi=mid-1;
}
return -1;
```
**Dry run** (find 7 in `1 3 5 7 9`): mid=5→7>5→right; mid=7→found.
- Variants: `lower_bound`, `upper_bound`, binary search on answer.

| | Linear | Binary |
|-|--------|--------|
| Data | Any | **Sorted** |
| Time | O(n) | O(log n) |

---

## 4. Sorting

### Comparison sorts

**Bubble Sort — O(n²)** (stable): repeatedly swap adjacent out-of-order pairs; largest "bubbles" up.
```c
for(i=0;i<n-1;i++)
  for(j=0;j<n-1-i;j++)
    if(a[j]>a[j+1]) swap(a[j],a[j+1]);
```

**Selection Sort — O(n²)** (unstable): pick the minimum, place at front.

**Insertion Sort — O(n²)** (stable): build sorted portion, insert each element in place. **Best O(n)** for nearly-sorted; great for small arrays.

**Merge Sort — O(n log n)** (stable, divide & conquer): split in half, sort each, merge. Needs **O(n) extra space**. Stable, guaranteed O(n log n).
```
[38 27 43 3] → [38 27][43 3] → merge sorted halves → [3 27 38 43]
```

**Quick Sort — O(n log n) avg, O(n²) worst** (unstable, divide & conquer): pick a **pivot**, partition (smaller left, larger right), recurse. In-place; fastest in practice. Worst case when pivot is always min/max (sorted input with bad pivot).

**Heap Sort — O(n log n)** (unstable): build a max-heap, repeatedly extract max. In-place, no extra space.

### Non-comparison sorts (linear)
- **Counting Sort — O(n+k):** count occurrences (integers in a known range k).
- **Radix Sort — O(d·(n+k)):** sort digit by digit.
- **Bucket Sort — O(n) avg:** distribute into buckets, sort each.

### The must-memorize sorting table
| Sort | Best | Average | Worst | Space | Stable |
|------|------|---------|-------|-------|:------:|
| Bubble | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Selection | O(n²) | O(n²) | O(n²) | O(1) | ❌ |
| Insertion | O(n) | O(n²) | O(n²) | O(1) | ✅ |
| Merge | O(n log n) | O(n log n) | O(n log n) | O(n) | ✅ |
| Quick | O(n log n) | O(n log n) | **O(n²)** | O(log n) | ❌ |
| Heap | O(n log n) | O(n log n) | O(n log n) | O(1) | ❌ |
| Counting | O(n+k) | O(n+k) | O(n+k) | O(k) | ✅ |
| Radix | O(nk) | O(nk) | O(nk) | O(n+k) | ✅ |

> **Exam gold:** Quick sort worst case = **O(n²)**; Merge/Heap always O(n log n). Merge is **stable**, Quick is **not**. Lower bound for comparison-based sorting = **O(n log n)**.

---

## 5. Recursion & Divide and Conquer

**Divide & Conquer:** (1) **Divide** into subproblems, (2) **Conquer** (solve recursively), (3) **Combine** results.
**Examples:** Merge sort, Quick sort, Binary search, Karatsuba multiplication, Strassen's matrix multiplication, closest pair of points, Tower of Hanoi (2ⁿ−1 moves).

---

## 6. Greedy Algorithms

Make the **locally optimal** choice at each step, hoping for a global optimum. Works only when the problem has **greedy-choice property** + **optimal substructure**.

**Classic greedy problems:**
- **Activity/Interval selection** (pick earliest finishing).
- **Fractional Knapsack** (by value/weight ratio) — greedy works; **0/1 knapsack needs DP**.
- **Huffman coding** (compression).
- **Dijkstra**, **Prim**, **Kruskal** (MST).
- **Coin change** (greedy works only for canonical coin systems).

> **Exam trap:** Fractional knapsack → greedy; 0/1 knapsack → DP. Greedy does **not** always give the optimal solution.

---

## 7. Dynamic Programming

Solve by breaking into **overlapping subproblems** with **optimal substructure**, storing results to avoid recomputation.

**Two styles:**
- **Memoization** (top-down): recursion + cache.
- **Tabulation** (bottom-up): fill a table iteratively.

**Classic DP problems (know these cold):**
| Problem | Complexity |
|---------|-----------|
| Fibonacci | O(n) |
| 0/1 Knapsack | O(nW) |
| Longest Common Subsequence (LCS) | O(mn) |
| Longest Increasing Subsequence (LIS) | O(n log n) |
| Edit Distance | O(mn) |
| Coin Change (min coins / ways) | O(nA) |
| Matrix Chain Multiplication | O(n³) |
| Subset Sum / Partition | O(nS) |
| Rod Cutting | O(n²) |

**Fibonacci DP example:**
```c
dp[0]=0; dp[1]=1;
for(i=2;i<=n;i++) dp[i]=dp[i-1]+dp[i-2];
```
> **DP vs Divide & Conquer:** D&C subproblems are **independent**; DP subproblems **overlap** (so we cache). **DP vs Greedy:** DP explores all choices (optimal); greedy commits immediately (may be suboptimal).

---

## 8. Backtracking

Build a solution incrementally; **abandon (backtrack)** a partial solution as soon as it can't lead to a valid full solution. A refined brute force (DFS on a state space tree).

**Classic problems:** N-Queens, Sudoku solver, maze/rat-in-a-maze, subset/permutation generation, graph coloring, Hamiltonian path, word search.

**Branch & Bound** — backtracking + bounding function to prune (used for optimization: TSP, 0/1 knapsack).

---

## 9. Two Pointer & Sliding Window

**Two pointer:** use two indices moving through a (often sorted) array — pair-sum, remove duplicates, reverse, merge, container-with-most-water. Reduces O(n²) → O(n).

**Sliding window:** maintain a moving sub-range for subarray/substring problems — max sum subarray of size k, longest substring without repeats, min window substring. Also O(n).

---

## 10. Graph Traversal (BFS/DFS)

**BFS** (queue) — explores level by level; O(V+E). Gives **shortest path in unweighted graphs**, finds connected components, bipartite check.

**DFS** (stack/recursion) — goes deep first; O(V+E). Cycle detection, topological sort, connected components, path finding, strongly connected components (Tarjan/Kosaraju).

```
DFS: visit node → recurse on unvisited neighbors
BFS: enqueue start → dequeue, enqueue unvisited neighbors
```

---

## 11. Topological Sort

A linear ordering of a **DAG** where for every edge u→v, u comes before v. Only exists if the graph is **acyclic**.
- **Kahn's algorithm** (BFS with in-degree) or **DFS-based** (reverse finish order). O(V+E).
- **Uses:** task scheduling, build systems (Makefile), course prerequisites, dependency resolution.

---

## 12. Shortest Path

| Algorithm | Handles | Complexity | Idea |
|-----------|---------|-----------|------|
| **BFS** | Unweighted | O(V+E) | Level order |
| **Dijkstra** | **Non-negative** weights | O((V+E) log V) with heap | Greedy, pick nearest |
| **Bellman-Ford** | **Negative** weights, detects negative cycles | O(VE) | Relax all edges V−1 times |
| **Floyd-Warshall** | All-pairs shortest paths | O(V³) | DP over intermediate vertices |

> **Exam key:** Dijkstra **fails with negative weights** — use **Bellman-Ford**. Floyd-Warshall gives **all-pairs** shortest paths. Dijkstra is **greedy**; Bellman-Ford & Floyd-Warshall are **DP**.

**Dijkstra idea:** maintain distance array; repeatedly pick the unvisited vertex with the smallest distance (via min-heap/priority queue), relax its edges.

---

## 13. Minimum Spanning Tree

A **spanning tree** connects all vertices with **V−1 edges, no cycle**. The **MST** has minimum total edge weight. Both are **greedy**.

| Algorithm | Approach | Complexity | Best for |
|-----------|----------|-----------|----------|
| **Kruskal** | Sort edges, add smallest that doesn't form a cycle (uses **Union-Find**) | O(E log E) | Sparse graphs |
| **Prim** | Grow the tree from a start vertex, add cheapest edge (uses **priority queue**) | O((V+E) log V) | Dense graphs |

> **Exam:** Kruskal uses **Union-Find** for cycle detection; Prim uses a **priority queue**. Both give the same MST weight.

---

## 14. String Algorithms

### Pattern matching
- **Naive:** O(nm) — slide pattern over text.
- **KMP (Knuth-Morris-Pratt):** O(n+m) — precomputes a **prefix/failure (LPS) array** to skip re-checks; no backtracking in the text.
- **Rabin-Karp:** O(n+m) average — uses a **rolling hash** to compare substrings; good for multiple pattern search.
- **Z-algorithm, Boyer-Moore** (fast in practice).

**Other string tools:** Trie (prefix), Suffix array / Suffix tree, Aho-Corasick (multi-pattern).

> **KMP vs Rabin-Karp:** KMP is worst-case O(n+m) using the LPS array; Rabin-Karp uses hashing (fast on average, but hash collisions can degrade it).

---

## 15. Algorithm Complexity Summary

| Algorithm | Time | Notes |
|-----------|------|-------|
| Linear search | O(n) | Any data |
| Binary search | O(log n) | Sorted |
| Bubble/Selection/Insertion | O(n²) | Simple |
| Merge/Heap sort | O(n log n) | Guaranteed |
| Quick sort | O(n log n) avg, O(n²) worst | Fast in practice |
| Counting/Radix | O(n+k)/O(nk) | Non-comparison |
| BFS/DFS | O(V+E) | Traversal |
| Dijkstra | O((V+E) log V) | No negatives |
| Bellman-Ford | O(VE) | Negatives OK |
| Floyd-Warshall | O(V³) | All pairs |
| Kruskal | O(E log E) | Union-Find |
| Prim | O((V+E) log V) | Priority queue |
| KMP / Rabin-Karp | O(n+m) | Pattern match |
| 0/1 Knapsack | O(nW) | DP |
| LCS | O(mn) | DP |

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions

**1.** Binary search requires the data to be:
A) Unsorted B) Sorted C) Hashed D) Linked
**Ans: B.**

**2.** Time complexity of binary search:
A) O(n) B) O(log n) C) O(n log n) D) O(1)
**Ans: B.**

**3.** Worst case of quick sort:
A) O(n log n) B) O(n) C) O(n²) D) O(log n)
**Ans: C.**

**4.** Which sort is always O(n log n)?
A) Bubble B) Quick C) Merge D) Insertion
**Ans: C.**

**5.** Which sort is stable?
A) Quick B) Heap C) Selection D) Merge
**Ans: D.**

**6.** Lower bound for comparison-based sorting:
A) O(n) B) O(log n) C) O(n log n) D) O(n²)
**Ans: C.**

**7.** Merge sort uses which paradigm?
A) Greedy B) Divide & Conquer C) DP D) Backtracking
**Ans: B.**

**8.** Best case of insertion sort:
A) O(n²) B) O(n log n) C) O(n) D) O(1)
**Ans: C.**

**9.** Which is a non-comparison sort?
A) Merge B) Quick C) Counting D) Heap
**Ans: C.**

**10.** Space complexity of merge sort:
A) O(1) B) O(n) C) O(log n) D) O(n²)
**Ans: B.**

**11.** Dijkstra fails with:
A) Positive weights B) Negative weights C) Zero weights D) Cycles
**Ans: B.**

**12.** Which detects negative cycles?
A) Dijkstra B) Bellman-Ford C) BFS D) Prim
**Ans: B.**

**13.** All-pairs shortest path:
A) Dijkstra B) Bellman-Ford C) Floyd-Warshall D) BFS
**Ans: C.**

**14.** Floyd-Warshall complexity:
A) O(V²) B) O(V³) C) O(VE) D) O(V log V)
**Ans: B.**

**15.** Kruskal uses which DS?
A) Stack B) Union-Find C) Queue D) Heap only
**Ans: B.**

**16.** Prim uses which DS?
A) Union-Find B) Priority queue C) Stack D) Trie
**Ans: B.**

**17.** An MST of a graph with V vertices has:
A) V edges B) V−1 edges C) V+1 edges D) 2V edges
**Ans: B.**

**18.** BFS finds shortest path in:
A) Weighted graphs B) Unweighted graphs C) DAGs only D) Trees only
**Ans: B.**

**19.** Topological sort applies to:
A) Any graph B) Undirected graphs C) DAGs D) Cyclic graphs
**Ans: C.**

**20.** 0/1 Knapsack is solved by:
A) Greedy B) DP C) Backtracking only D) BFS
**Ans: B.**

**21.** Fractional knapsack is solved by:
A) DP B) Greedy C) Backtracking D) D&C
**Ans: B.**

**22.** DP subproblems are:
A) Independent B) Overlapping C) Random D) Sorted
**Ans: B.**

**23.** Which stores results to avoid recomputation?
A) Greedy B) Memoization C) Backtracking D) Brute force
**Ans: B.**

**24.** LCS complexity for strings of length m and n:
A) O(m+n) B) O(mn) C) O(n²) D) O(2ⁿ)
**Ans: B.**

**25.** N-Queens is solved by:
A) Greedy B) DP C) Backtracking D) BFS
**Ans: C.**

**26.** KMP complexity:
A) O(nm) B) O(n+m) C) O(n²) D) O(log n)
**Ans: B.**

**27.** Rabin-Karp uses:
A) Failure array B) Rolling hash C) Union-Find D) Heap
**Ans: B.**

**28.** KMP precomputes the:
A) Hash B) LPS/failure array C) Suffix tree D) Adjacency list
**Ans: B.**

**29.** Which uses a queue?
A) DFS B) BFS C) Quick sort D) Backtracking
**Ans: B.**

**30.** Which uses a stack/recursion?
A) BFS B) DFS C) Dijkstra D) Prim
**Ans: B.**

**31.** Master theorem solves:
A) Loops B) Recurrences C) Graphs D) Hashing
**Ans: B.**

**32.** Merge sort recurrence T(n)=2T(n/2)+O(n) gives:
A) O(n) B) O(n²) C) O(n log n) D) O(log n)
**Ans: C.**

**33.** Counting sort works best when:
A) Range k is large B) Range k is small C) Data is float D) n is huge
**Ans: B.**

**34.** Which greedy problem gives optimal MST?
A) Knapsack B) Kruskal/Prim C) LCS D) Edit distance
**Ans: B.**

**35.** Sliding window reduces complexity from:
A) O(n) to O(1) B) O(n²) to O(n) C) O(log n) to O(1) D) none
**Ans: B.**

**36.** Two pointer technique typically needs:
A) Hashing B) Sorted/structured array C) Recursion D) A heap
**Ans: B.**

**37.** Which is NOT divide & conquer?
A) Merge sort B) Binary search C) Bubble sort D) Quick sort
**Ans: C.**

**38.** Heap sort space complexity:
A) O(n) B) O(1) C) O(log n) D) O(n²)
**Ans: B.**

**39.** Best case bubble sort (optimized):
A) O(n²) B) O(n) C) O(log n) D) O(1)
**Ans: B.**

**40.** Which is greedy?
A) Dijkstra B) Bellman-Ford C) Floyd-Warshall D) LCS
**Ans: A.**

**41.** Dijkstra with a binary heap:
A) O(V²) B) O((V+E) log V) C) O(V³) D) O(VE)
**Ans: B.**

**42.** Bellman-Ford relaxes edges how many times?
A) V B) V−1 C) E D) E−1
**Ans: B.**

**43.** Which finds articulation points/bridges?
A) BFS B) DFS C) Kruskal D) Counting sort
**Ans: B.**

**44.** Edit distance is a ___ problem.
A) Greedy B) DP C) Backtracking D) D&C
**Ans: B.**

**45.** Radix sort is:
A) Comparison-based B) Non-comparison C) Recursive only D) In-place
**Ans: B.**

**46.** Which sort picks the minimum each pass?
A) Bubble B) Selection C) Insertion D) Merge
**Ans: B.**

**47.** Backtracking is essentially:
A) BFS B) Greedy C) DFS with pruning D) DP
**Ans: C.**

**48.** Branch & bound is used for:
A) Sorting B) Optimization with pruning C) Hashing D) Traversal
**Ans: B.**

**49.** Longest Increasing Subsequence optimal complexity:
A) O(n²) only B) O(n log n) C) O(n) D) O(2ⁿ)
**Ans: B.**

**50.** Quick sort worst case occurs when the pivot is:
A) Median B) Random C) Always min/max D) Middle
**Ans: C.**

---

## ✍️ 20 Short Questions
1. Define algorithm and its characteristics (FIDEO).
2. Explain Big-O, Big-Ω, Big-Θ.
3. State the Master Theorem with an example.
4. Linear vs binary search.
5. Explain bubble, selection, insertion sort with complexity.
6. Merge sort vs quick sort (stability, complexity, space).
7. Why is quick sort O(n²) in the worst case?
8. Explain counting and radix sort.
9. Divide & conquer vs dynamic programming.
10. DP vs greedy — when does greedy fail?
11. Memoization vs tabulation.
12. Explain the 0/1 vs fractional knapsack.
13. What is backtracking? Give three problems.
14. Two pointer vs sliding window.
15. BFS vs DFS (DS, uses).
16. What is topological sort and where is it used?
17. Dijkstra vs Bellman-Ford vs Floyd-Warshall.
18. Kruskal vs Prim.
19. KMP vs Rabin-Karp.
20. State the sorting complexity table.

## 🧾 10 Long Questions
1. Explain all comparison sorts with dry runs, complexity, stability, and the summary table.
2. Explain merge sort and quick sort in full with recurrences and Master Theorem.
3. Explain dynamic programming with LCS, 0/1 knapsack, and coin change.
4. Explain greedy algorithms with activity selection, Huffman coding, and knapsack distinction.
5. Explain BFS and DFS with pseudocode, complexity, and applications.
6. Explain all shortest-path algorithms with when to use each.
7. Explain MST with Kruskal and Prim, including Union-Find and priority queue.
8. Explain backtracking with N-Queens and Sudoku; contrast with branch & bound.
9. Explain string matching: naive, KMP (LPS array), Rabin-Karp (rolling hash).
10. Give the full algorithm complexity table and justify each.

## 🎤 20 Viva Questions (answers)
1. **Binary search precondition?** Sorted data.
2. **Quick sort worst case?** O(n²) (bad pivot).
3. **Always O(n log n) sort?** Merge / Heap.
4. **Stable sorts?** Bubble, Insertion, Merge, Counting.
5. **Lower bound of comparison sort?** O(n log n).
6. **Dijkstra limitation?** No negative weights.
7. **Negative cycle detector?** Bellman-Ford.
8. **All-pairs shortest path?** Floyd-Warshall O(V³).
9. **Kruskal DS?** Union-Find.
10. **Prim DS?** Priority queue.
11. **MST edges?** V−1.
12. **BFS shortest path when?** Unweighted graphs.
13. **Topological sort needs?** A DAG.
14. **0/1 knapsack method?** DP.
15. **Fractional knapsack method?** Greedy.
16. **DP requires?** Overlapping subproblems + optimal substructure.
17. **Backtracking is?** DFS with pruning.
18. **KMP precomputes?** LPS/failure array.
19. **Rabin-Karp uses?** Rolling hash.
20. **Greedy vs DP?** Greedy commits locally; DP tries all (optimal).

## 💻 Coding Exercises
1. Implement linear and binary search.
2. Implement bubble, selection, insertion sort.
3. Implement merge sort and quick sort.
4. Implement heap sort.
5. Fibonacci with memoization and tabulation.
6. 0/1 knapsack (DP).
7. Longest Common Subsequence (DP).
8. Coin change — minimum coins and number of ways.
9. BFS and DFS on an adjacency list.
10. Dijkstra with a priority queue.
11. Kruskal's MST with Union-Find.
12. N-Queens with backtracking.
13. Two-sum (two pointer on sorted array).
14. Max-sum subarray of size k (sliding window).
15. KMP pattern search.

*(Sample — quick sort partition):*
```c
int partition(int a[], int lo, int hi){
    int pivot=a[hi], i=lo-1;
    for(int j=lo;j<hi;j++) if(a[j]<pivot){ i++; swap(a[i],a[j]); }
    swap(a[i+1],a[hi]); return i+1;
}
```

## 🧩 Interview Questions
- When would you choose merge sort over quick sort in production?
- How does Dijkstra's greedy choice guarantee correctness (and why it breaks with negatives)?
- Explain how you'd recognize a DP problem.
- Convert a naive O(n²) substring search into KMP — what changes?
- Design an algorithm to find the top-k frequent elements.

---

# 📄 Cheat Sheet
```
SEARCH: linear O(n) any | binary O(logn) sorted
SORT:  Bubble/Sel/Ins O(n²) | Merge/Heap O(nlogn) | Quick O(nlogn)avg O(n²)worst
       Stable: Bubble,Insertion,Merge,Counting | Not: Selection,Quick,Heap
       Lower bound comparison sort = O(nlogn)
       Counting O(n+k), Radix O(nk)  (non-comparison)
MASTER: T=aT(n/b)+n^d → compare d vs log_b(a)
D&C: independent subproblems | DP: overlapping (memo/tabulation)
GREEDY: local optimal; fractional knapsack✓ 0/1✗(use DP)
DP:  Fib, 0/1knapsack O(nW), LCS O(mn), LIS O(nlogn), editdist, coinchange
BACKTRACK: DFS+prune (N-Queens, Sudoku); Branch&Bound=optimization
TRAVERSE: BFS(queue,unweighted shortest) DFS(stack,cycle/topo) both O(V+E)
TOPO SORT: DAG only; Kahn(in-degree)/DFS
SHORTEST: BFS(unweighted) Dijkstra(no-neg,greedy) BellmanFord(neg,VE) FloydWarshall(all-pairs,V³)
MST(V-1 edges): Kruskal(UnionFind,sort edges) Prim(priority queue)
STRING: naive O(nm) | KMP O(n+m) LPS array | Rabin-Karp rolling hash
```

# 🔁 Revision Notes
- Memorize the sorting complexity + stability table — heaviest MCQ source.
- Quick worst O(n²); Merge/Heap always O(n log n); comparison lower bound O(n log n).
- Dijkstra: no negatives; Bellman-Ford: negatives + cycle detect; Floyd-Warshall: all pairs O(V³).
- Kruskal→Union-Find, Prim→priority queue; MST has V−1 edges.
- BFS unweighted shortest path (queue); DFS cycle/topo (stack).
- Topological sort needs a DAG.
- Greedy fails on 0/1 knapsack → DP; fractional → greedy.
- DP = overlapping subproblems + optimal substructure; memoization vs tabulation.
- KMP (LPS array) vs Rabin-Karp (rolling hash), both O(n+m).

---
*End of Volume 5. Next: Volume 6 — Database.*
