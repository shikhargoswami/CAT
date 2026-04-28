# Permutation & Combination — CAT 2026 Mastery Guide

> **CAT Weightage:** Part of P&C + Probability (6 Qs in 5 years, but trending UP — 4 in 2024) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
P&C MASTERY = f(
  FUNDAMENTAL COUNTING PRINCIPLE ×
  PERMUTATIONS (ORDER MATTERS)   ×
  COMBINATIONS (ORDER DOESN'T)   ×
  SPECIAL ARRANGEMENTS           ×
  DISTRIBUTION PROBLEMS          ×
  PATTERN RECOGNITION
)
```

---

## PILLAR 1: FUNDAMENTAL COUNTING PRINCIPLE

### Level 0:
- **Multiplication Principle:** If task A can be done in m ways AND task B in n ways → Total = m × n
- **Addition Principle:** If task A can be done in m ways OR task B in n ways (mutually exclusive) → Total = m + n

### The Decision: AND = multiply, OR = add.

---

## PILLAR 2: PERMUTATIONS

### Definition: Arrangement where ORDER MATTERS.

### Formulas:
```
nPr = n! / (n−r)!     [Arrange r items from n]
n! = n × (n−1) × ... × 1
```

### Special Cases:
| Scenario | Formula |
|----------|---------|
| Arrange n items in a line | n! |
| Arrange n items, p alike, q alike | n! / (p! × q!) |
| Circular arrangement of n items | (n−1)! |
| Circular with necklace/garland (flips) | (n−1)!/2 |

### The "Identical Objects" Pattern:
"MISSISSIPPI" has 11 letters: M(1), I(4), S(4), P(2)
```
Arrangements = 11! / (4! × 4! × 2!) = 34,650
```

---

## PILLAR 3: COMBINATIONS

### Definition: Selection where ORDER DOESN'T MATTER.

### Formula:
```
nCr = n! / [r! × (n−r)!] = nPr / r!
```

### Key Properties:
```
nC0 = nCn = 1
nCr = nC(n−r)         [Symmetry]
nCr + nC(r+1) = (n+1)C(r+1)   [Pascal's Rule]
nC1 = n
nC2 = n(n−1)/2
```

### CAT Decision Framework:
```
Does the question involve:
├── Arrangement/order/position → PERMUTATION
└── Selection/choosing/groups → COMBINATION
```

---

## PILLAR 4: SPECIAL PROBLEMS

### Distribution of Identical Objects:
"Distribute n identical items into r distinct groups (each ≥ 0):"
```
Stars and Bars: C(n+r−1, r−1)
```

"Each group gets at least 1:"
```
C(n−1, r−1)
```

### Distribution of Distinct Objects:
"Distribute n distinct items into r distinct groups:"
```
Each item has r choices → rⁿ total ways
```

### Derangements (No item in original position):
```
D(n) = n! × [1 − 1/1! + 1/2! − 1/3! + ... + (−1)ⁿ/n!]
D(1) = 0, D(2) = 1, D(3) = 2, D(4) = 9, D(5) = 44
```

### Selecting from Groups:
"At least one from each group" → Total − (missing group A) − (missing B) + (missing both) [Inclusion-Exclusion]

---

## PILLAR 5: GEOMETRY IN P&C

### Lines from n points (no 3 collinear): nC2
### Triangles from n points (no 3 collinear): nC3
### Diagonals of n-gon: nC2 − n = n(n−3)/2

### With collinear points:
If p points are collinear among n total:
```
Triangles = nC3 − pC3
Lines = nC2 − pC2 + 1
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Is it arrangement or selection?                   [5 sec]
Step 2: Arrangement → Permutation; Selection → Combination [5 sec]
Step 3: Are there identical items? Constraints?           [5 sec]
Step 4: Apply formula with constraints                    [30 sec]
Step 5: For "at least/at most" → complementary counting   [10 sec]
Step 6: Compute and verify                                [5 sec]
```

---

**→ Proceed to: [02_Probability.md](./02_Probability.md)**
