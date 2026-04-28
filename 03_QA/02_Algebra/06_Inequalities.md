# Inequalities — CAT 2026 Mastery Guide

> **CAT Weightage:** 12 questions in 5 years (trending UP) | **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
INEQUALITIES MASTERY = f(
  LINEAR INEQUALITIES          ×
  QUADRATIC INEQUALITIES       ×
  MODULUS INEQUALITIES          ×
  WAVY CURVE METHOD            ×
  AM-GM-HM INEQUALITY          ×
  MAX/MIN APPLICATIONS
)
```

---

## PILLAR 1: LINEAR INEQUALITIES

### Atomic Truth:
```
If a > b, then:
  a + c > b + c       (addition preserves)
  a − c > b − c       (subtraction preserves)
  ac > bc  if c > 0   (multiply by positive preserves)
  ac < bc  if c < 0   (multiply by NEGATIVE FLIPS)
```

**THE CRITICAL RULE:** Multiplying or dividing by a NEGATIVE number FLIPS the inequality.

---

## PILLAR 2: QUADRATIC INEQUALITIES — WAVY CURVE METHOD

### WHY?
This single technique solves ALL polynomial and rational inequalities on CAT.

### The Method:
For f(x) = (x−a)(x−b)(x−c)... / (x−p)(x−q)...

1. Find all roots of numerator and denominator
2. Plot them on a number line
3. Starting from the RIGHT, the function is POSITIVE
4. Sign ALTERNATES at each root (if root has odd multiplicity)
5. Sign STAYS SAME at roots with even multiplicity

### Example: Solve (x−1)(x−3)(x+2) > 0
```
Roots: −2, 1, 3
Number line: ——(−2)————(1)————(3)————→
Signs:        −    +      −      +
Solution: x ∈ (−2, 1) ∪ (3, ∞)
```

### For Quadratic ax² + bx + c ≤ 0 (a > 0):
If roots are α, β (α < β): solution is α ≤ x ≤ β
If D < 0: no real roots → ax² + bx + c > 0 for all x (when a > 0)

---

## PILLAR 3: MODULUS INEQUALITIES

### Key Results:
```
|x| < a  ⟺  −a < x < a       (a > 0)
|x| > a  ⟺  x < −a or x > a  (a > 0)
|x| ≤ a  ⟺  −a ≤ x ≤ a
```

### Triangle Inequality:
```
|x + y| ≤ |x| + |y|
|x − y| ≥ ||x| − |y||
```

---

## PILLAR 4: AM-GM-HM INEQUALITY

### The Hierarchy:
For positive numbers a₁, a₂, ..., aₙ:
```
AM ≥ GM ≥ HM
```
Equality holds when all numbers are equal.

### For Two Numbers:
```
AM = (a+b)/2
GM = √(ab)
HM = 2ab/(a+b)

(a+b)/2 ≥ √(ab) ≥ 2ab/(a+b)
```

### Derivation of AM ≥ GM (for 2 numbers):
```
(a+b)/2 ≥ √(ab)
⟺ a+b ≥ 2√(ab)
⟺ a + b − 2√(ab) ≥ 0
⟺ (√a − √b)² ≥ 0    ✓ (always true)  ∎
```

### CAT Application — Finding Max/Min:
**"Find minimum value of x + 1/x for x > 0"**
```
By AM-GM: x + 1/x ≥ 2√(x · 1/x) = 2
Minimum = 2 (when x = 1/x → x = 1)
```

**"Find minimum of a²+b² given a+b = k"**
```
By QM-AM: √[(a²+b²)/2] ≥ (a+b)/2
a²+b² ≥ (a+b)²/2 = k²/2
```

### General Trick: To minimize sum when product is fixed, make all terms EQUAL.

---

## PILLAR 5: CAT PATTERNS

### Decision Tree
```
INEQUALITY QUESTION
├── Linear inequality?
│   └── Solve like equation, FLIP sign when multiplying by negative
├── Quadratic/polynomial inequality?
│   └── Wavy Curve Method
├── Modulus inequality?
│   └── |x| < a → (−a, a); |x| > a → (−∞,−a) ∪ (a,∞)
├── "Find max/min of expression"?
│   └── AM-GM inequality (product fixed → minimize sum)
└── Rational inequality (fraction ≥ 0)?
    └── Wavy Curve on numerator × denominator
```

### 60-SECOND FRAMEWORK
```
Step 1: Identify type (linear/quadratic/modulus/AM-GM)  [5 sec]
Step 2: For polynomial → factor completely               [15 sec]
Step 3: Apply wavy curve or modulus split                 [15 sec]
Step 4: Write solution set                                [15 sec]
Step 5: Check boundary points (≤ vs <)                    [10 sec]
```

---

**→ Proceed to: [07_Indices_and_Surds.md](./07_Indices_and_Surds.md)**
