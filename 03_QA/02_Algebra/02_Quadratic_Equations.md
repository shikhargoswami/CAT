# Quadratic Equations — CAT 2026 Mastery Guide

> **CAT Weightage:** Part of Equations & Polynomials (34 Qs in 5 years — HIGHEST in QA) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
QUADRATIC MASTERY = f(
  ROOTS & DISCRIMINANT         ×
  VIETA'S FORMULAE            ×
  NATURE OF ROOTS              ×
  MAX/MIN OF QUADRATICS        ×
  HIGHER-DEGREE EQUATIONS      ×
  SPEED FACTORING
)
```

---

## PILLAR 1: THE QUADRATIC & ITS ROOTS

### Level 0: Standard Form
```
ax² + bx + c = 0,  a ≠ 0
```

### Level 1: The Quadratic Formula (Derivation by Completing the Square)
```
ax² + bx + c = 0
x² + (b/a)x = −c/a
x² + (b/a)x + (b/2a)² = (b/2a)² − c/a
(x + b/2a)² = (b² − 4ac) / 4a²
x + b/2a = ±√(b² − 4ac) / 2a
x = [−b ± √(b² − 4ac)] / 2a
```

### Level 2: The Discriminant (D = b² − 4ac)

| Discriminant | Nature of Roots |
|-------------|----------------|
| D > 0 | Two distinct real roots |
| D = 0 | Two equal (repeated) real roots |
| D < 0 | No real roots (complex) |
| D = perfect square (& a,b,c rational) | Rational roots |

---

## PILLAR 2: VIETA'S FORMULAE

### WHY?
60%+ of CAT quadratic questions can be solved using Vieta's WITHOUT finding individual roots.

### The Formulae:
If α and β are roots of ax² + bx + c = 0:
```
Sum of roots:    α + β = −b/a
Product of roots: αβ = c/a
```

### Derived Expressions (memorize these):
```
α² + β² = (α+β)² − 2αβ
α² − β² = (α+β)(α−β)
|α − β| = √[(α+β)² − 4αβ] = √D / |a|
α³ + β³ = (α+β)³ − 3αβ(α+β)
1/α + 1/β = (α+β)/αβ = −b/c
```

### Speed Application:
"If roots of x² − 7x + 12 = 0 are α, β, find α² + β²."
```
α + β = 7, αβ = 12
α² + β² = 49 − 24 = 25 ✓    [No need to find α=3, β=4]
```

---

## PILLAR 3: FACTORING SPEED TECHNIQUES

### Method 1 — Split the Middle Term:
For x² + bx + c: Find two numbers whose product = c and sum = b.

### Method 2 — The AC Method (for ax² + bx + c):
Find two numbers whose product = a×c and sum = b.

### Speed Table — Common Quadratics:
| Quadratic | Roots | Sum | Product |
|-----------|-------|-----|---------|
| x² − 5x + 6 | 2, 3 | 5 | 6 |
| x² − 7x + 12 | 3, 4 | 7 | 12 |
| x² − 8x + 15 | 3, 5 | 8 | 15 |
| x² − 9x + 20 | 4, 5 | 9 | 20 |
| x² − x − 6 | 3, −2 | 1 | −6 |
| x² + x − 12 | 3, −4 | −1 | −12 |

---

## PILLAR 4: MAX/MIN OF QUADRATIC FUNCTIONS

### The Vertex Formula:
For f(x) = ax² + bx + c:
```
Vertex at x = −b/(2a)
f(vertex) = c − b²/(4a)
```

| If a > 0 | Parabola opens UP → vertex is MINIMUM |
| If a < 0 | Parabola opens DOWN → vertex is MAXIMUM |

### CAT Application:
"Find the minimum value of 2x² − 8x + 13"
```
Min at x = 8/(2×2) = 2
Min value = 13 − 64/8 = 13 − 8 = 5
```

---

## PILLAR 5: CONSTRUCTING EQUATIONS FROM ROOTS

### The Formula:
If roots are α, β:
```
x² − (α+β)x + αβ = 0
x² − (sum)x + (product) = 0
```

### Transforming Roots:
| If original roots are α, β | New roots | New equation |
|---------------------------|-----------|--------------|
| 1/α, 1/β | Sum = −b/c, Product = a/c | cx² + bx + a = 0 |
| α², β² | Sum = (α+β)²−2αβ, Prod = (αβ)² | Use Vieta's |
| α+k, β+k | Sum = (α+β)+2k, Prod = αβ+k(α+β)+k² | Substitute x→(x−k) |

---

## 60-SECOND FRAMEWORK
```
Step 1: Is it "find roots" or "expression of roots"?       [5 sec]
Step 2: Expression → use Vieta's (DON'T solve for roots)   [5 sec]
Step 3: Find roots → try factoring first (< 10 sec)        [10 sec]
Step 4: Can't factor → quadratic formula                    [20 sec]
Step 5: Nature of roots → check discriminant                [10 sec]
Step 6: Max/min → vertex formula                            [10 sec]
```

---

**→ Proceed to: [03_Sequences_and_Series.md](./03_Sequences_and_Series.md)**
