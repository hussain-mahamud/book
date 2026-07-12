# 📘 Volume 4 — Data Structures

> The heart of technical exams and viva. Every complexity value here is a potential MCQ. Learn to **draw** each structure and state its **Big-O** for every operation without thinking.

## Table of Contents
1. [Introduction & Complexity](#1-introduction--complexity)
2. [Array](#2-array)
3. [Linked List](#3-linked-list)
4. [Stack](#4-stack)
5. [Queue](#5-queue)
6. [Deque](#6-deque)
7. [Priority Queue](#7-priority-queue)
8. [Tree & Terminology](#8-tree--terminology)
9. [Binary Tree & Traversals](#9-binary-tree--traversals)
10. [Binary Search Tree (BST)](#10-binary-search-tree-bst)
11. [AVL Tree](#11-avl-tree)
12. [Heap](#12-heap)
13. [Trie](#13-trie)
14. [Hash Table](#14-hash-table)
15. [Graph](#15-graph)
16. [Union-Find (Disjoint Set)](#16-union-find-disjoint-set)
17. [Segment Tree](#17-segment-tree)
18. [Fenwick Tree (BIT)](#18-fenwick-tree-bit)
19. [Complexity Summary Table](#19-complexity-summary-table)
20. [Chapter Question Bank](#-chapter-question-bank)
21. [Cheat Sheet](#-cheat-sheet)
22. [Revision Notes](#-revision-notes)

---

## 1. Introduction & Complexity

A **data structure** is a way to organize and store data for efficient access and modification.

**Classification:**
```
Data Structures
├── Linear (elements in sequence)
│   ├── Array
│   ├── Linked List
│   ├── Stack
│   └── Queue
└── Non-linear (hierarchical/networked)
    ├── Tree
    └── Graph
```
Also: **Static** (fixed size, array) vs **Dynamic** (grows/shrinks, linked list).

**Asymptotic notation:**
| Notation | Meaning | Bound |
|----------|---------|-------|
| **Big-O** | Upper bound | Worst case |
| **Big-Ω (Omega)** | Lower bound | Best case |
| **Big-Θ (Theta)** | Tight bound | Average/exact |

**Growth order (fastest → slowest):**
```
O(1) < O(log n) < O(n) < O(n log n) < O(n²) < O(2ⁿ) < O(n!)
```
- **O(1)** constant, **O(log n)** logarithmic (binary search), **O(n)** linear, **O(n log n)** (merge/heap sort), **O(n²)** (bubble sort), **O(2ⁿ)** exponential.

---

## 2. Array

Contiguous, fixed-size collection of same-type elements, indexed from 0.

```
Index:  0    1    2    3    4
       [10] [20] [30] [40] [50]
```
**Operations & complexity:**
| Operation | Complexity |
|-----------|-----------|
| Access by index | **O(1)** |
| Search (unsorted) | O(n) |
| Search (sorted, binary) | O(log n) |
| Insert/Delete (end) | O(1) |
| Insert/Delete (middle) | **O(n)** (shifting) |

**Pros:** O(1) random access, cache-friendly. **Cons:** fixed size, costly insertion/deletion.
**Address of a[i]** = base + i × size.
**2D array (row-major):** address of `a[i][j]` = base + (i × cols + j) × size.

---

## 3. Linked List

Nodes connected by pointers; **non-contiguous**, **dynamic** size.

```
Singly Linked List:
[data|next] → [data|next] → [data|NULL]
  head                          tail
```
**Types:**
- **Singly** — each node points to next.
- **Doubly** — points to next **and** previous.
- **Circular** — last node points back to head.

**Node (C):**
```c
struct Node { int data; struct Node *next; };
```
**Operations:**
| Operation | Complexity |
|-----------|-----------|
| Insert/delete at head | **O(1)** |
| Insert/delete at tail | O(n) (O(1) with tail ptr) |
| Search | O(n) |
| Access by index | O(n) |

**Array vs Linked List:**
| | Array | Linked List |
|-|-------|-------------|
| Memory | Contiguous | Scattered |
| Size | Fixed | Dynamic |
| Access | O(1) | O(n) |
| Insert/delete (front) | O(n) | O(1) |
| Extra memory | None | Pointer per node |

> **Exam:** Insertion at the beginning of a linked list is **O(1)**; in an array it's **O(n)**.

---

## 4. Stack

**LIFO** (Last In, First Out). Insert/remove only at the **top**.

```
     │   │
     │ 3 │ ← top   push→ add on top
     │ 2 │         pop → remove from top
     │ 1 │
     └───┘
```
**Operations (all O(1)):** `push`, `pop`, `peek/top`, `isEmpty`, `isFull`.

**Implementation:** array or linked list.

**Applications:** function call stack (recursion), expression evaluation, **infix→postfix conversion**, undo/redo, balanced parentheses, backtracking, browser back button, DFS.

**Expression notations:**
- **Infix:** `A + B` (operator between)
- **Prefix (Polish):** `+ A B`
- **Postfix (Reverse Polish):** `A B +` (evaluated with a stack)

> **Exam classic:** "Which DS is used in recursion / function calls?" → **Stack**. "Convert infix to postfix" uses a stack.

---

## 5. Queue

**FIFO** (First In, First Out). Insert at **rear**, remove from **front**.

```
front → [1][2][3][4] ← rear
        (dequeue)  (enqueue)
```
**Operations (O(1)):** `enqueue` (rear), `dequeue` (front), `front`, `rear`, `isEmpty`.

**Types:**
- **Simple queue** — basic FIFO.
- **Circular queue** — rear wraps to front (reuses space; avoids "false full").
- **Priority queue** — served by priority, not arrival.
- **Deque** — insert/delete at both ends.

**Applications:** CPU/disk scheduling, BFS, printer spooling, buffering, message queues.

> **Circular queue** solves the wasted-space problem of a linear array queue where `rear` reaches the end but front slots are free.

---

## 6. Deque

**Double-Ended Queue** — insert and delete at **both** front and rear. O(1) at both ends.

**Variants:** Input-restricted (insert one end only), Output-restricted (delete one end only).
**Uses:** sliding window problems, undo history, palindrome checking. STL: `std::deque`.

---

## 7. Priority Queue

Each element has a **priority**; highest (or lowest) priority is served first, regardless of insertion order.

**Implementation:** usually a **binary heap** (efficient) → insert O(log n), extract-max/min O(log n).
**Applications:** Dijkstra's algorithm, Prim's MST, Huffman coding, task scheduling, load balancing.

---

## 8. Tree & Terminology

A **hierarchical** non-linear structure of nodes with a single **root**; no cycles.

```
            (A)  ← root
           /   \
         (B)   (C)
        /  \      \
      (D)  (E)    (F)  ← leaves
```
**Terminology:**
| Term | Meaning |
|------|---------|
| **Root** | Topmost node (no parent) |
| **Parent/Child** | Direct predecessor/successor |
| **Leaf** | Node with no children |
| **Siblings** | Same parent |
| **Edge** | Link between two nodes |
| **Depth of node** | Distance from root (root depth 0) |
| **Height of node** | Longest path to a leaf |
| **Height of tree** | Height of root |
| **Level** | Depth + 1 |
| **Degree** | Number of children |
| **Subtree** | Tree rooted at a child |

- A tree with **n nodes** has **n−1 edges**.

---

## 9. Binary Tree & Traversals

**Binary tree:** each node has **at most 2 children** (left, right).

**Types:**
- **Full/Strict:** every node has 0 or 2 children.
- **Complete:** all levels filled except possibly the last, filled left→right.
- **Perfect:** all internal nodes have 2 children, all leaves same level. (2^h+1 −1 nodes for height h.)
- **Balanced:** height ≈ O(log n).
- **Skewed:** all nodes on one side (degenerates to a linked list).

**Max nodes at level i** = 2^i; **max nodes in tree of height h** = 2^(h+1) − 1.

**Traversals (DFS-based):**
```
        (1)
       /   \
     (2)   (3)
    /  \
  (4)  (5)

Inorder   (Left, Root, Right):  4 2 5 1 3   → sorted order in a BST
Preorder  (Root, Left, Right):  1 2 4 5 3   → copy/prefix
Postorder (Left, Right, Root):  4 5 2 3 1   → delete/postfix
Level-order (BFS, uses queue):  1 2 3 4 5
```
> **Memory trick:** the position of **Root** names the traversal — Root first = **Pre**, Root middle = **In**, Root last = **Post**.

**Key facts:** Inorder of a **BST gives sorted order**. From (inorder + preorder) or (inorder + postorder) you can reconstruct the tree.

---

## 10. Binary Search Tree (BST)

A binary tree where for each node: **left subtree < node < right subtree**.

```
        (8)
       /   \
     (3)   (10)
    /  \      \
  (1)  (6)   (14)
```
**Operations:**
| Op | Average | Worst (skewed) |
|----|---------|----------------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

**Deletion cases:**
1. Leaf → just remove.
2. One child → replace with child.
3. Two children → replace with **inorder successor** (smallest in right subtree) or **inorder predecessor**.

> **Exam warning:** A BST becomes **O(n)** (skewed) if elements are inserted in sorted order — this motivates **self-balancing** trees (AVL, Red-Black).

---

## 11. AVL Tree

A **self-balancing BST** where for every node, `|height(left) − height(right)| ≤ 1` (the **balance factor**).

- Guarantees **O(log n)** for all operations.
- Rebalanced via **rotations** after insert/delete:
  | Case | Rotation |
  |------|----------|
  | Left-Left (LL) | Single right rotation |
  | Right-Right (RR) | Single left rotation |
  | Left-Right (LR) | Left then right |
  | Right-Left (RL) | Right then left |

**Red-Black Tree** — another self-balancing BST (looser balance, fewer rotations); used in STL `map`/`set`, Linux kernel.

> **AVL vs Red-Black:** AVL is more strictly balanced (faster lookups); Red-Black has faster insert/delete (fewer rotations). STL uses Red-Black.

---

## 12. Heap

A **complete binary tree** satisfying the **heap property**:
- **Max-heap:** parent ≥ children (root = maximum).
- **Min-heap:** parent ≤ children (root = minimum).

**Array representation** (for index i, 0-based):
```
parent(i) = (i-1)/2
left(i)   = 2i + 1
right(i)  = 2i + 2
```
**Operations:**
| Op | Complexity |
|----|-----------|
| Insert (up-heapify) | O(log n) |
| Delete/extract root (down-heapify) | O(log n) |
| Peek (max/min) | O(1) |
| Build heap | O(n) |
| Heap sort | O(n log n) |

**Applications:** priority queue, Heap Sort, Dijkstra, Prim, finding k-largest/smallest.

> **Exam trap:** A heap is a **complete** binary tree but **NOT** a BST — heap only orders parent vs children, not left vs right.

---

## 13. Trie

A **prefix tree** for storing strings; each node represents a character. Enables fast prefix search.

```
      (root)
      /    \
    (c)    (t)
    /        \
  (a)        (o)
   |
  (t)  → "cat"
```
- **Search/Insert/Delete:** O(L) where L = word length (independent of number of words).
- **Uses:** autocomplete, spell-check, dictionary, IP routing (longest prefix match), search engines.

---

## 14. Hash Table

Maps **keys → values** using a **hash function** to compute an index into an array (bucket).

```
key --hash()--> index --> bucket[index] = value
```
**Ideal complexity:** insert/search/delete **O(1)** average; **O(n)** worst (all collisions).

**Collision** = two keys hash to the same index. **Resolution techniques:**
| Method | How |
|--------|-----|
| **Chaining** | Each bucket holds a linked list of entries |
| **Open addressing** | Probe for next free slot |
| — Linear probing | Check next slot (+1) |
| — Quadratic probing | Check +1², +2², ... |
| — Double hashing | Use a second hash function |

**Load factor** α = (entries / buckets). High α → more collisions → rehash (resize & re-insert).

**Good hash function:** uniform distribution, fast, deterministic, minimizes collisions.
**Uses:** dictionaries/maps, database indexing, caching, symbol tables, sets.

> **Exam:** Average-case O(1) is the selling point of hash tables; worst case O(n). STL `unordered_map` uses hashing.

---

## 15. Graph

A set of **vertices (V)** connected by **edges (E)**. `G = (V, E)`.

**Types:** directed/undirected, weighted/unweighted, cyclic/acyclic, connected/disconnected, complete, **DAG** (directed acyclic graph).

**Representations:**
| | Adjacency Matrix | Adjacency List |
|-|------------------|----------------|
| Space | O(V²) | O(V + E) |
| Edge check | O(1) | O(degree) |
| Best for | Dense graphs | **Sparse graphs** |

```
Adjacency List for:  0—1, 0—2, 1—2
0 → 1 → 2
1 → 0 → 2
2 → 0 → 1
```
**Traversals:**
- **BFS** (Breadth-First, uses a **queue**): level by level. O(V+E). Finds shortest path in **unweighted** graphs.
- **DFS** (Depth-First, uses a **stack**/recursion): goes deep first. O(V+E). Used in cycle detection, topological sort, connected components.

**Graph terms:** degree, in/out-degree, path, cycle, spanning tree, connected component, bipartite.

*(Detailed graph algorithms — Dijkstra, Bellman-Ford, Kruskal, Prim, topological sort — are in **Volume 5**.)*

---

## 16. Union-Find (Disjoint Set)

Tracks a partition of elements into disjoint sets; supports two ops:
- **Find(x):** which set does x belong to (returns representative/root)?
- **Union(x, y):** merge the sets containing x and y.

**Optimizations:** **path compression** (flatten during find) + **union by rank/size** → near **O(α(n))** ≈ O(1) amortized (α = inverse Ackermann).

**Uses:** Kruskal's MST, cycle detection in undirected graphs, connected components, network connectivity.

---

## 17. Segment Tree

A binary tree for **range queries** (sum/min/max) and **point/range updates** on an array.
- Build: O(n). Query: **O(log n)**. Update: **O(log n)**.
- Uses ~4n array space. **Lazy propagation** handles efficient range updates.
- **Uses:** range sum/min/max queries, competitive programming.

---

## 18. Fenwick Tree (BIT)

**Binary Indexed Tree** — a compact structure for **prefix sums** with point updates.
- Update: **O(log n)**, Prefix-sum query: **O(log n)**, Space: O(n).
- Simpler & less memory than a segment tree, but less flexible (best for sums/prefix ops).
- Uses the **lowest set bit** trick: `i & (-i)`.

**Segment Tree vs Fenwick Tree:** Segment tree is more general (min/max/range updates); Fenwick is simpler and smaller (sums/prefix).

---

## 19. Complexity Summary Table

| Data Structure | Access | Search | Insert | Delete |
|----------------|:------:|:------:|:------:|:------:|
| Array | O(1) | O(n) | O(n) | O(n) |
| Sorted array (search) | O(1) | O(log n) | O(n) | O(n) |
| Stack / Queue | O(n) | O(n) | O(1) | O(1) |
| Singly Linked List | O(n) | O(n) | O(1)* | O(1)* |
| Hash Table | — | O(1) avg | O(1) avg | O(1) avg |
| BST (avg) | O(log n) | O(log n) | O(log n) | O(log n) |
| BST (worst) | O(n) | O(n) | O(n) | O(n) |
| AVL / Red-Black | O(log n) | O(log n) | O(log n) | O(log n) |
| Heap | — | O(n) | O(log n) | O(log n) |
| Trie | O(L) | O(L) | O(L) | O(L) |

*at known position (e.g., head)

---

# 📝 Chapter Question Bank

## ✅ 50 Multiple Choice Questions

**1.** Which offers O(1) random access?
A) Linked list B) Array C) Stack D) Queue
**Ans: B.**

**2.** Insertion at the head of a linked list is:
A) O(n) B) O(1) C) O(log n) D) O(n²)
**Ans: B.**

**3.** Stack follows:
A) FIFO B) LIFO C) Priority D) Random
**Ans: B.**

**4.** Queue follows:
A) LIFO B) FIFO C) Random D) Priority
**Ans: B.**

**5.** Which DS is used for recursion / function calls?
A) Queue B) Stack C) Heap D) Graph
**Ans: B.**

**6.** BFS uses which DS?
A) Stack B) Queue C) Heap D) Tree
**Ans: B.**

**7.** DFS uses which DS?
A) Queue B) Stack C) Priority queue D) Array
**Ans: B.**

**8.** Inorder traversal of a BST gives:
A) Reverse order B) Sorted order C) Random D) Level order
**Ans: B.**

**9.** A tree with n nodes has how many edges?
A) n B) n−1 C) n+1 D) 2n
**Ans: B.**

**10.** Max nodes at level i (root level 0):
A) 2i B) i² C) 2^i D) i
**Ans: C.**

**11.** In a max-heap, the root is the:
A) Minimum B) Maximum C) Median D) Leaf
**Ans: B.**

**12.** Parent index of node i (0-based array heap):
A) 2i B) (i−1)/2 C) i/2 D) i+1
**Ans: B.**

**13.** Search in a balanced BST is:
A) O(1) B) O(log n) C) O(n) D) O(n²)
**Ans: B.**

**14.** A BST becomes O(n) when it is:
A) Balanced B) Skewed C) Complete D) Perfect
**Ans: B.**

**15.** AVL tree balance factor is at most:
A) 0 B) 1 C) 2 D) 3
**Ans: B.**

**16.** Hash table average search time:
A) O(n) B) O(log n) C) O(1) D) O(n²)
**Ans: C.**

**17.** Collision resolution by linked lists in buckets is:
A) Open addressing B) Chaining C) Probing D) Rehashing
**Ans: B.**

**18.** Which is a complete binary tree but not a BST?
A) AVL B) Heap C) Trie D) BST
**Ans: B.**

**19.** Adjacency matrix space complexity:
A) O(V+E) B) O(V²) C) O(E) D) O(V)
**Ans: B.**

**20.** Adjacency list is best for:
A) Dense graphs B) Sparse graphs C) Trees D) Heaps
**Ans: B.**

**21.** Postfix of `A + B` is:
A) `+AB` B) `AB+` C) `A+B` D) `BA+`
**Ans: B.**

**22.** Prefix of `A + B` is:
A) `AB+` B) `+AB` C) `A+B` D) `B+A`
**Ans: B.**

**23.** Which uses FIFO and wraps around?
A) Stack B) Circular queue C) Deque D) Heap
**Ans: B.**

**24.** A deque allows insertion/deletion at:
A) Front only B) Rear only C) Both ends D) Middle
**Ans: C.**

**25.** Priority queue is usually implemented with a:
A) Stack B) Heap C) Array D) Trie
**Ans: B.**

**26.** Trie search complexity for a word of length L:
A) O(1) B) O(L) C) O(n) D) O(log n)
**Ans: B.**

**27.** Preorder traversal order:
A) L-Root-R B) Root-L-R C) L-R-Root D) Root-R-L
**Ans: B.**

**28.** Postorder is used for:
A) Sorting B) Deleting a tree C) Copying D) Searching
**Ans: B.**

**29.** Number of nodes in a perfect binary tree of height h:
A) 2^h B) 2^(h+1)−1 C) 2h D) h²
**Ans: B.**

**30.** Union-Find with path compression is nearly:
A) O(n) B) O(log n) C) O(1) amortized D) O(n²)
**Ans: C.**

**31.** Which DS detects cycles in Kruskal's algorithm?
A) Stack B) Union-Find C) Queue D) Trie
**Ans: B.**

**32.** Segment tree query complexity:
A) O(1) B) O(log n) C) O(n) D) O(n log n)
**Ans: B.**

**33.** Fenwick tree uses which bit trick?
A) i & 1 B) i & (−i) C) i << 1 D) i | 1
**Ans: B.**

**34.** Extract-min from a heap is:
A) O(1) B) O(log n) C) O(n) D) O(n log n)
**Ans: B.**

**35.** Peek (top) of a heap is:
A) O(1) B) O(log n) C) O(n) D) O(n²)
**Ans: A.**

**36.** Which is NOT linear?
A) Array B) Stack C) Tree D) Queue
**Ans: C.**

**37.** A doubly linked list node has:
A) One pointer B) Two pointers C) No pointer D) Three pointers
**Ans: B.** (next & prev)

**38.** Heapify to build a heap from array:
A) O(1) B) O(n) C) O(n log n) D) O(log n)
**Ans: B.**

**39.** STL `map` is implemented as:
A) Hash B) Red-Black tree C) Array D) Heap
**Ans: B.**

**40.** Which traversal needs a queue?
A) Inorder B) Preorder C) Level-order D) Postorder
**Ans: C.**

**41.** Load factor of a hash table is:
A) buckets/entries B) entries/buckets C) collisions D) size
**Ans: B.**

**42.** Best-case notation is:
A) Big-O B) Big-Ω C) Big-Θ D) Big-λ
**Ans: B.**

**43.** Which is fastest asymptotically?
A) O(n²) B) O(n log n) C) O(log n) D) O(2ⁿ)
**Ans: C.**

**44.** In BST deletion of a 2-child node, replace with:
A) Root B) Inorder successor C) Leaf D) Parent
**Ans: B.**

**45.** Which DS for undo/redo?
A) Queue B) Stack C) Heap D) Graph
**Ans: B.**

**46.** Which for printer/CPU scheduling?
A) Stack B) Queue C) Trie D) BST
**Ans: B.**

**47.** A DAG is a graph that is:
A) Undirected cyclic B) Directed acyclic C) Complete D) Bipartite
**Ans: B.**

**48.** Right child index in a 0-based heap:
A) 2i B) 2i+1 C) 2i+2 D) i+2
**Ans: C.**

**49.** Which resolves collisions by probing +1²,+2²...?
A) Chaining B) Linear probing C) Quadratic probing D) Double hashing
**Ans: C.**

**50.** Circular queue solves:
A) Overflow B) Wasted space in linear queue C) Collisions D) Balancing
**Ans: B.**

---

## ✍️ 20 Short Questions
1. Define data structure; classify linear vs non-linear.
2. Explain Big-O, Big-Ω, Big-Θ.
3. Array vs linked list (5 points).
4. Types of linked list.
5. Stack operations and 3 applications.
6. Explain infix/prefix/postfix.
7. Queue vs circular queue.
8. What is a deque? Its variants.
9. Tree terminology: root, leaf, height, depth, degree.
10. Types of binary tree (full/complete/perfect/skewed).
11. Explain inorder, preorder, postorder, level-order.
12. BST property and its operation complexities.
13. Why does a BST degrade to O(n)? How to fix?
14. AVL balance factor and rotation cases.
15. Heap property; array index formulas.
16. Explain hashing and collision resolution.
17. Adjacency matrix vs adjacency list.
18. BFS vs DFS (DS used, applications).
19. Union-Find operations and optimizations.
20. Segment tree vs Fenwick tree.

## 🧾 10 Long Questions
1. Explain arrays and linked lists (all types) with operations, complexity, and diagrams.
2. Explain stacks and queues with implementations and applications; infix→postfix conversion.
3. Explain binary trees, all traversals with examples, and tree reconstruction.
4. Explain BST fully — insert, search, delete (all cases) with diagrams.
5. Explain AVL trees with all four rotation cases and worked example.
6. Explain heaps — properties, array representation, insert/delete, heap sort, priority queue.
7. Explain hash tables — hash functions, collisions, chaining vs open addressing, load factor.
8. Explain graphs — representations, BFS, DFS with complexity and applications.
9. Explain Union-Find, segment tree, and Fenwick tree with use cases.
10. Give the full complexity table of all data structures and justify each entry.

## 🎤 20 Viva Questions (answers)
1. **Stack order?** LIFO.
2. **Queue order?** FIFO.
3. **DS for recursion?** Stack.
4. **BFS/DFS DS?** Queue / Stack.
5. **Inorder of BST gives?** Sorted order.
6. **Array vs linked list access?** O(1) vs O(n).
7. **Insert at linked list head?** O(1).
8. **Edges in n-node tree?** n−1.
9. **Max-heap root?** Maximum.
10. **Heap is a BST?** No — complete tree, parent-child order only.
11. **BST worst case?** O(n) when skewed.
12. **AVL balance factor?** ≤ 1.
13. **Hash table average op?** O(1).
14. **Collision resolution methods?** Chaining, open addressing (linear/quadratic/double).
15. **Adjacency list space?** O(V+E).
16. **Priority queue implementation?** Heap.
17. **Trie search time?** O(L).
18. **Union-Find uses?** Kruskal, cycle detection, components.
19. **Circular queue benefit?** Reuses freed front space.
20. **Deque?** Insert/delete at both ends.

## 💻 Coding Exercises
1. Implement a singly linked list (insert front/end, delete, reverse, search).
2. Implement a stack and queue using arrays and using linked lists.
3. Balanced-parentheses checker using a stack.
4. Infix → postfix conversion; evaluate a postfix expression.
5. Implement a BST (insert, search, delete, inorder).
6. Level-order traversal (BFS) of a binary tree.
7. Implement a min-heap (insert, extract-min).
8. Implement a hash table with chaining.
9. Detect a cycle in a linked list (Floyd's tortoise-hare).
10. Implement BFS and DFS on a graph (adjacency list).
11. Reverse a linked list iteratively and recursively.
12. Find the height of a binary tree (recursion).

*(Sample — reverse a linked list):*
```c
struct Node* reverse(struct Node* head) {
    struct Node *prev = NULL, *cur = head, *next;
    while (cur) { next = cur->next; cur->next = prev; prev = cur; cur = next; }
    return prev;
}
```

## 🧩 Interview Questions
- When would you choose a linked list over an array (and vice versa)?
- Why is a hash table O(n) in the worst case, and how do you avoid it?
- How do self-balancing trees keep operations O(log n)?
- Explain how a priority queue powers Dijkstra's algorithm.
- Given a stream of numbers, how to find the median efficiently? (two heaps)

---

# 📄 Cheat Sheet
```
GROWTH: O(1)<O(logn)<O(n)<O(nlogn)<O(n²)<O(2ⁿ)<O(n!)
ARRAY: access O(1), insert/delete-middle O(n)
LINKED LIST: insert-head O(1), access O(n); single/double/circular
STACK: LIFO; push/pop/peek O(1); recursion, infix→postfix, undo, DFS
QUEUE: FIFO; enqueue/dequeue O(1); BFS, scheduling; circular reuses space
DEQUE: both ends O(1)
PRIORITY QUEUE: heap-based; insert/extract O(logn)
TREE: n nodes → n-1 edges; level i max 2^i; height h max 2^(h+1)-1 nodes
TRAVERSAL: In=LRootR(sorted in BST) Pre=RootLR Post=LRRoot Level=BFS(queue)
BST: avg O(logn), skewed O(n); delete 2-child → inorder successor
AVL: balance factor ≤1; LL,RR,LR,RL rotations; always O(logn)
HEAP: complete tree; max/min at root O(1); insert/extract O(logn); build O(n)
   parent (i-1)/2, left 2i+1, right 2i+2
HASH: O(1) avg, O(n) worst; chaining | open addr(linear/quadratic/double)
GRAPH: matrix O(V²) | list O(V+E); BFS=queue, DFS=stack; both O(V+E)
UNION-FIND: find/union ~O(α)≈O(1); Kruskal, cycle detect
SEGTREE: query/update O(logn); FENWICK: prefix sums O(logn), i&(-i)
```

# 🔁 Revision Notes
- Memorize the growth order and the full complexity table — pure MCQ marks.
- Stack=LIFO (recursion, DFS, postfix); Queue=FIFO (BFS, scheduling).
- Array O(1) access but O(n) insert; linked list O(1) head insert but O(n) access.
- Traversals: Root position names it (Pre/In/Post); inorder BST = sorted.
- BST avg O(log n), skewed O(n) → AVL/Red-Black fix it.
- Heap = complete tree, NOT a BST; index formulas.
- Hash: O(1) avg, collisions via chaining/open addressing.
- Graph: matrix O(V²) vs list O(V+E); BFS queue, DFS stack.
- Union-Find near O(1); Segment/Fenwick trees O(log n) range ops.

---
*End of Volume 4. Next: Volume 5 — Algorithms.*
