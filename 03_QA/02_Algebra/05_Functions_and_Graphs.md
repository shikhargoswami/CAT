# Functions & Graphs — CAT 2026 Mastery Guide

> **CAT Weightage:** 15 questions in 5 years | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
FUNCTIONS MASTERY = f(
  DOMAIN & RANGE              ×
  COMPOSITE FUNCTIONS          ×
  INVERSE FUNCTIONS            ×
  MODULUS & PIECEWISE          ×
  GRAPH TRANSFORMATIONS        ×
  EVEN/ODD FUNCTIONS
)
```

---

## PILLAR 1: DOMAIN & RANGE

### Level 0:
A **function** f: A → B assigns EXACTLY one output to each input.
- **Domain:** Set of all valid inputs
- **Range:** Set of all possible outputs
- **Codomain:** Set where outputs live (range ⊆ codomain)

### Domain Restrictions (What makes inputs invalid):
| Expression | Restriction | Why |
|-----------|-------------|-----|
| 1/(x−a) | x ≠ a | Division by zero |
| √(x−a) | x ≥ a | Square root of negative |
| log(x−a) | x > a | Log of non-positive |
| aˣ | None (all reals) | Always defined |

### Speed Method — Find Domain:
1. Denominators ≠ 0
2. Expressions under √ ≥ 0
3. Arguments of log > 0
4. Take INTERSECTION of all constraints

---

## PILLAR 2: COMPOSITE & INVERSE FUNCTIONS

### Composite: (f∘g)(x) = f(g(x))
- Compute INSIDE first, then OUTSIDE
- f∘g ≠ g∘f in general
- Domain of f∘g: all x in domain of g such that g(x) is in domain of f

### Inverse Function:
f⁻¹(x) exists iff f is **one-to-one** (bijective).

**Finding f⁻¹:** 
1. Write y = f(x)
2. Solve for x in terms of y
3. Replace y with x

**Example:** f(x) = (2x+3)/(x−1)
```
y = (2x+3)/(x−1)
y(x−1) = 2x+3
xy − y = 2x + 3
x(y−2) = y+3
x = (y+3)/(y−2)
f⁻¹(x) = (x+3)/(x−2)
```

### Key Property: f(f⁻¹(x)) = f⁻¹(f(x)) = x

---

## PILLAR 3: MODULUS (ABSOLUTE VALUE) FUNCTION

### Level 0:
```
|x| = x  if x ≥ 0
|x| = −x if x < 0
```
Geometrically: |x| = distance of x from 0.

### Key Properties:
```
|x| ≥ 0 always
|xy| = |x|·|y|
|x+y| ≤ |x| + |y|     (Triangle Inequality)
|x−y| ≥ ||x| − |y||
```

### Solving Modulus Equations:
**|f(x)| = a:** Split into f(x) = a and f(x) = −a

**|f(x)| = |g(x)|:** Square both sides → f(x)² = g(x)² → [f(x)−g(x)][f(x)+g(x)] = 0

### Graph of |f(x)| vs f(|x|):
- **|f(x)|:** Reflect negative portions above x-axis
- **f(|x|):** Replace left half with mirror of right half

---

## PILLAR 4: GRAPH TRANSFORMATIONS

### The Transformation Table:
| Transformation | Effect on Graph |
|---------------|----------------|
| f(x) + k | Shift UP by k |
| f(x) − k | Shift DOWN by k |
| f(x+k) | Shift LEFT by k |
| f(x−k) | Shift RIGHT by k |
| −f(x) | Reflect across x-axis |
| f(−x) | Reflect across y-axis |
| kf(x), k>1 | Vertical STRETCH |
| kf(x), 0<k<1 | Vertical COMPRESS |
| f(kx), k>1 | Horizontal COMPRESS |

### Even & Odd Functions:
```
Even: f(−x) = f(x)    → Symmetric about y-axis (e.g., x², cos x, |x|)
Odd:  f(−x) = −f(x)   → Symmetric about origin (e.g., x³, sin x, x)
```

---

## PILLAR 5: CAT PATTERNS

### Decision Tree
```
FUNCTION QUESTION
├── "Find f(f(f(...)))"?
│   └── Compute iteratively, look for cycles
├── "Find domain"?
│   └── Denominator≠0, √≥0, log>0, intersect all
├── Modulus equation/inequality?
│   └── Split into cases based on sign
├── "Find f⁻¹(x)"?
│   └── Swap x and y, solve for y
├── Graph-based?
│   └── Apply transformation rules
└── "Number of solutions of f(x) = g(x)"?
    └── Sketch both graphs, count intersections
```

### 60-SECOND FRAMEWORK
```
Step 1: Identify function type (polynomial/modulus/log/composite)  [5 sec]
Step 2: Apply relevant constraint/property                          [10 sec]
Step 3: For modulus → split into cases                              [15 sec]
Step 4: Solve                                                       [20 sec]
Step 5: Verify domain/range validity                                [10 sec]
```

---

**→ Proceed to: [06_Inequalities.md](./06_Inequalities.md)**
