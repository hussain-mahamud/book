# 📘 Volume 13 — Mathematics (Discrete Math, Probability, Statistics)

> Permutation/combination, probability, set theory, and Boolean algebra are the recurring exam topics. Focus on formulas you can apply fast.

## Table of Contents
1. [Sets](#1-sets)
2. [Relations & Functions](#2-relations--functions)
3. [Logic & Proofs](#3-logic--proofs)
4. [Permutation & Combination](#4-permutation--combination)
5. [Probability](#5-probability)
6. [Graph Theory](#6-graph-theory)
7. [Number Theory](#7-number-theory)
8. [Matrices](#8-matrices)
9. [Statistics](#9-statistics)
10. [Boolean Algebra](#10-boolean-algebra)
11. [Chapter Question Bank](#-chapter-question-bank)
12. [Cheat Sheet](#-cheat-sheet)
13. [Revision Notes](#-revision-notes)

---

## 1. Sets

A **set** is a collection of distinct objects. `A = {1, 2, 3}`.
- **Types:** empty (∅), finite, infinite, universal (U), subset (⊆), power set (2^n subsets for n elements).
- **Operations:**
  | Op | Symbol | Meaning |
  |----|--------|---------|
  | Union | A ∪ B | in A or B |
  | Intersection | A ∩ B | in both |
  | Difference | A − B | in A not B |
  | Complement | A' | not in A (in U) |
  | Cartesian product | A × B | ordered pairs |
- **De Morgan's:** (A∪B)' = A'∩B'; (A∩B)' = A'∪B'.
- **Inclusion-Exclusion:** |A∪B| = |A| + |B| − |A∩B|.
- **Cardinality** = number of elements; power set has **2ⁿ** subsets.

---

## 2. Relations & Functions

- **Relation** — a subset of A×B (set of ordered pairs).
- **Properties of relations (on a set):** reflexive (aRa), symmetric (aRb⇒bRa), transitive (aRb∧bRc⇒aRc), antisymmetric.
- **Equivalence relation** = reflexive + symmetric + transitive.
- **Function** — each input maps to exactly one output.
  - **Injective (one-to-one):** distinct inputs → distinct outputs.
  - **Surjective (onto):** every output is hit.
  - **Bijective:** both (invertible).
- **Composition:** (f∘g)(x) = f(g(x)).

---

## 3. Logic & Proofs

- **Propositions & connectives:** AND (∧), OR (∨), NOT (¬), implication (→), biconditional (↔).
- **Truth tables**, **tautology** (always true), **contradiction** (always false).
- **Logical equivalences:** De Morgan's, contrapositive (p→q ≡ ¬q→¬p).
- **Quantifiers:** ∀ (for all), ∃ (there exists).
- **Proof techniques:** direct, contradiction, contrapositive, **mathematical induction** (base case + inductive step).

---

## 4. Permutation & Combination

**Counting principles:** multiplication rule (AND), addition rule (OR).

**Factorial:** `n! = n×(n−1)×...×1`, `0! = 1`.

**Permutation (order matters):**
```
nPr = n! / (n−r)!
```
**Combination (order doesn't matter):**
```
nCr = n! / (r!(n−r)!)
```
- `nCr = nC(n−r)`; `nC0 = nCn = 1`.
- Permutations of n distinct items = n!.
- With repetition: permutations = n^r; combinations with repetition = (n+r−1)C r.
- Circular permutations of n = (n−1)!.

**Examples:**
- Arrange 3 of 5 books: `5P3 = 60`.
- Choose 3 of 5: `5C3 = 10`.

> **Exam:** Permutation = arrangement (order matters); Combination = selection (order doesn't). `nPr = nCr × r!`.

---

## 5. Probability

**Probability** = favorable outcomes / total outcomes; range **0 ≤ P ≤ 1**.
```
P(A) = n(A) / n(S)
```
- **Complement:** P(A') = 1 − P(A).
- **Addition rule:** P(A∪B) = P(A) + P(B) − P(A∩B). (Mutually exclusive → P(A∩B)=0.)
- **Multiplication rule:** P(A∩B) = P(A)·P(B) if independent; else P(A)·P(B|A).
- **Conditional:** P(A|B) = P(A∩B)/P(B).
- **Bayes' theorem:** P(A|B) = P(B|A)·P(A) / P(B).

**Examples:**
- One die, P(even) = 3/6 = 1/2.
- Two coins, P(both heads) = 1/4.
- One card, P(king) = 4/52 = 1/13.

---

## 6. Graph Theory

- **Graph** G=(V,E); directed/undirected, weighted, simple, complete (K_n has n(n−1)/2 edges).
- **Degree:** number of edges at a vertex. **Handshaking lemma:** sum of degrees = 2×(edges).
- **Path, cycle, connected, tree** (connected acyclic, n−1 edges).
- **Euler path/circuit:** uses every edge once (Euler circuit exists iff all vertices even degree). **Hamiltonian:** visits every vertex once.
- **Bipartite, planar, coloring** (chromatic number). *(Graph algorithms in Vol 5.)*

---

## 7. Number Theory

- **Divisibility, primes** (only 1 and itself), **GCD** (Euclid's algorithm), **LCM** (`a×b = GCD×LCM`).
- **Modular arithmetic:** `a mod n`; congruence `a ≡ b (mod n)`.
- **Prime factorization**, coprime (GCD=1).
- **Fermat's little theorem**, Euler's totient φ(n) — used in RSA.
- Even/odd, perfect numbers.

---

## 8. Matrices

- **Matrix** = rectangular array; order m×n.
- **Operations:** addition (same order), scalar multiplication, **matrix multiplication** (A m×n × B n×p = m×p; **not commutative**).
- **Types:** square, identity (I), diagonal, symmetric, zero, transpose (Aᵀ).
- **Determinant** (square): 2×2 → `ad − bc`. **Inverse** exists if det ≠ 0: `A⁻¹ = adj(A)/det(A)`.
- **Uses:** linear systems, transformations, graphics.

---

## 9. Statistics

- **Measures of central tendency:** **Mean** (average), **Median** (middle), **Mode** (most frequent).
- **Measures of dispersion:** **Range** (max−min), **Variance** (avg squared deviation), **Standard deviation** (√variance).
```
Mean  = Σx / n
Variance σ² = Σ(x − mean)² / n
SD = √variance
```
- **Normal distribution** (bell curve), correlation, mean/median/mode relationship (for skewed data).

---

## 10. Boolean Algebra

*(Full treatment with logic gates is in Volume 1.)* Quick recap:
- Two values 0/1; operations AND(·), OR(+), NOT(').
- Laws: identity, null, idempotent, complement, distributive, absorption.
- **De Morgan's:** (A·B)' = A'+B'; (A+B)' = A'·B'.
- SOP/POS, K-map minimization.

---

# 📝 Chapter Question Bank

## ✅ 35 Multiple Choice Questions
1. Power set of {1,2,3} has how many subsets? → **8 (2³).**
2. |A∪B| = ? → **|A|+|B|−|A∩B|.**
3. Equivalence relation is reflexive, symmetric, and? → **Transitive.**
4. One-to-one function is? → **Injective.**
5. Onto function is? → **Surjective.**
6. Both injective & surjective? → **Bijective.**
7. p→q is equivalent to? → **¬q→¬p (contrapositive).**
8. Always-true statement? → **Tautology.**
9. 0! = ? → **1.**
10. nPr = ? → **n!/(n−r)!.**
11. nCr = ? → **n!/(r!(n−r)!).**
12. 5P3 = ? → **60.**
13. 5C3 = ? → **10.**
14. nC0 = ? → **1.**
15. Permutation means order? → **Matters.**
16. Combination means order? → **Doesn't matter.**
17. Circular permutations of n? → **(n−1)!.**
18. P(A) range? → **0 to 1.**
19. P(A') = ? → **1 − P(A).**
20. P(even on a die)? → **1/2.**
21. P(king from 52 cards)? → **1/13.**
22. P(A∪B) mutually exclusive? → **P(A)+P(B).**
23. Bayes uses? → **P(B|A)P(A)/P(B).**
24. Complete graph K_n edges? → **n(n−1)/2.**
25. Handshaking lemma: sum of degrees = ? → **2E.**
26. Tree with n nodes has edges? → **n−1.**
27. Euler circuit needs all vertices? → **Even degree.**
28. GCD × LCM = ? → **a × b.**
29. Coprime numbers have GCD? → **1.**
30. 2×2 determinant [[a,b],[c,d]]? → **ad − bc.**
31. Matrix multiplication is? → **Not commutative.**
32. Inverse exists if det? → **≠ 0.**
33. Middle value in sorted data? → **Median.**
34. Most frequent value? → **Mode.**
35. SD = ? → **√variance.**

## ✍️ 12 Short Questions
1. Set operations and De Morgan's laws.
2. Inclusion-exclusion principle.
3. Relation properties; equivalence relation.
4. Injective/surjective/bijective functions.
5. Permutation vs combination with formulas.
6. Solve: arrange 4 of 6, choose 4 of 6.
7. Probability axioms and addition/multiplication rules.
8. Conditional probability and Bayes' theorem.
9. Handshaking lemma; complete graph edges.
10. GCD/LCM relationship; Euclid's algorithm.
11. Matrix multiplication and determinant/inverse.
12. Mean, median, mode, variance, standard deviation.

## 🧾 6 Long Questions
1. Explain set theory: types, operations, De Morgan's, inclusion-exclusion.
2. Explain relations and functions with all properties and types.
3. Explain permutation and combination fully with derivations and examples.
4. Explain probability: rules, conditional, Bayes' theorem, with examples.
5. Explain matrices: operations, determinant, inverse, applications.
6. Explain statistics: central tendency and dispersion with formulas.

## 🎤 12 Viva Questions (answers)
1. **Power set size?** 2ⁿ.
2. **Equivalence relation?** Reflexive+symmetric+transitive.
3. **Bijective?** One-to-one and onto.
4. **nPr vs nCr?** Order matters vs not.
5. **0!?** 1.
6. **P(A') ?** 1−P(A).
7. **Mutually exclusive P(A∪B)?** P(A)+P(B).
8. **Bayes theorem?** P(A|B)=P(B|A)P(A)/P(B).
9. **K_n edges?** n(n−1)/2.
10. **GCD×LCM?** a×b.
11. **Determinant 2×2?** ad−bc.
12. **Median?** Middle value of sorted data.

## 💻 Practice Problems
1. Compute 7P3, 7C3, 10C2.
2. From 5 men and 4 women, form a committee of 3 with ≥1 woman.
3. Two dice: P(sum = 7)?
4. A bag has 3 red, 2 blue; P(2 red drawn without replacement)?
5. Find GCD(48, 36) and LCM.
6. Multiply two 2×2 matrices; find determinant and inverse.
7. Find mean, median, mode, SD of {2,4,4,6,8}.
8. Prove by induction: 1+2+...+n = n(n+1)/2.

## 🧩 Interview Questions
- Why is `nPr = nCr × r!`?
- Explain Bayes' theorem with a real example (disease testing).
- When is a matrix invertible?
- Difference between correlation and causation.

---

# 📄 Cheat Sheet
```
SETS: |A∪B|=|A|+|B|−|A∩B|; power set 2ⁿ; De Morgan (A∪B)'=A'∩B'
RELATION: equivalence=reflexive+symmetric+transitive
FUNCTION: injective(1-1) surjective(onto) bijective(both)
LOGIC: p→q ≡ ¬q→¬p; tautology(always T); ∀ ∃; induction
COUNT: n! ; nPr=n!/(n−r)! (order) ; nCr=n!/(r!(n−r)!) (no order); nPr=nCr·r!
  circular=(n−1)!; 0!=1; nC0=nCn=1
PROB: 0≤P≤1; P(A')=1−P(A); P(A∪B)=P(A)+P(B)−P(A∩B)
  conditional P(A|B)=P(A∩B)/P(B); Bayes=P(B|A)P(A)/P(B)
GRAPH: K_n edges=n(n−1)/2; ΣdegE=2E; tree n−1 edges; Euler=all even degree
NUMBER: GCD×LCM=a×b; coprime GCD=1; Euclid; primes
MATRIX: A(m×n)×B(n×p)=m×p, NOT commutative; det2×2=ad−bc; inverse if det≠0
STATS: mean=Σx/n; median=middle; mode=frequent; var=Σ(x−μ)²/n; SD=√var
BOOLEAN: AND OR NOT; De Morgan (AB)'=A'+B'
```

# 🔁 Revision Notes
- Sets: inclusion-exclusion, 2ⁿ subsets, De Morgan's.
- nPr (order) vs nCr (no order); memorize formulas; nPr=nCr·r!.
- Probability rules + conditional + Bayes.
- K_n edges n(n−1)/2; handshaking 2E; tree n−1 edges.
- GCD×LCM=ab; Euclid's algorithm.
- Matrix multiply not commutative; det 2×2 = ad−bc; inverse if det≠0.
- Mean/median/mode; variance and SD.

---
*End of Volume 13. Next: Volume 14 — English.*
