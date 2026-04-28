# Set Theory — CAT 2026 Mastery Guide

> **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
SET THEORY MASTERY = f(
  OPERATIONS (UNION/INTERSECTION/COMPLEMENT) ×
  VENN DIAGRAM FORMULAS                       ×
  WORD PROBLEM TRANSLATION                    ×
  MAXIMA-MINIMA IN SETS
)
```

---

## PILLAR 1: SET OPERATIONS

```
A ∪ B = elements in A OR B (or both)
A ∩ B = elements in A AND B
A' = complement = elements NOT in A
A − B = elements in A but NOT in B = A ∩ B'
```

---

## PILLAR 2: VENN DIAGRAM FORMULAS

### Two Sets:
```
|A ∪ B| = |A| + |B| − |A ∩ B|
```

### Three Sets:
```
|A ∪ B ∪ C| = |A| + |B| + |C| − |A∩B| − |B∩C| − |A∩C| + |A∩B∩C|
```

### The 7-Region Venn Diagram (3 sets):
```
Let a = only A, b = only B, c = only C
d = only A∩B, e = only B∩C, f = only A∩C
g = A∩B∩C
n = none of them

|A| = a + d + f + g
|B| = b + d + e + g
|C| = c + e + f + g
|A∩B| = d + g
Total = a + b + c + d + e + f + g + n
```

---

## PILLAR 3: MAXIMA & MINIMA IN SETS

### "At least one" = |A ∪ B ∪ C|

### Maximum of intersection:
```
max(|A ∩ B|) = min(|A|, |B|)
```

### Minimum of intersection:
```
min(|A ∩ B|) = max(0, |A| + |B| − |Total|)
```

### CAT Classic Pattern:
"In a class of 100, 60 like Math, 50 like Science. What is the minimum and maximum number who like both?"
```
Max(both) = min(60, 50) = 50
Min(both) = 60 + 50 − 100 = 10
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Draw Venn diagram (2 or 3 circles)              [10 sec]
Step 2: Fill from inside out (intersection first)        [15 sec]
Step 3: Use inclusion-exclusion formula                   [15 sec]
Step 4: For "only A" = |A| − |A∩B| − |A∩C| + |A∩B∩C|   [10 sec]
Step 5: Verify total = sum of all regions                 [10 sec]
```

---

**This completes the QA section! → Proceed to DILR.**
