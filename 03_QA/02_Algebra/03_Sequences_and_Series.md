# Sequences & Series — CAT 2026 Mastery Guide

> **CAT Weightage:** 28 questions in 5 years (2nd highest!) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
SEQUENCES MASTERY = f(
  AP FORMULAE & PROPERTIES     ×
  GP FORMULAE & PROPERTIES     ×
  SPECIAL SERIES (Σn, Σn², Σn³) ×
  SERIES IDENTIFICATION        ×
  AGP & HP BASICS              ×
  SPEED PATTERN RECOGNITION
)
```

---

## PILLAR 1: ARITHMETIC PROGRESSION (AP)

### Level 0: Definition
A sequence where the **common difference (d)** between consecutive terms is constant.
```
a, a+d, a+2d, a+3d, ...
```

### Level 1: Formulas (All Derived from Level 0)

**nth term:** Tₙ = a + (n−1)d

**Derivation:** T₁=a, T₂=a+d, T₃=a+2d, ... pattern → Tₙ = a+(n−1)d ∎

**Sum of n terms:** Sₙ = n/2 × [2a + (n−1)d] = n/2 × [first + last]

**Derivation:**
```
Sₙ = a + (a+d) + (a+2d) + ... + (a+(n-1)d)
Write reversed: Sₙ = l + (l−d) + (l−2d) + ... + a   where l = last term
Add: 2Sₙ = n(a+l)
Sₙ = n(a+l)/2 = n/2 × [2a + (n−1)d]  ∎
```

### Level 2: Properties
1. If a, b, c are in AP → 2b = a + c (b is arithmetic mean)
2. Sum of n terms of AP: Sₙ = An² + Bn (quadratic in n) where A=d/2, B=a−d/2
3. **If Sₙ is given as a quadratic function of n, the sequence IS an AP**
4. Tₙ = Sₙ − Sₙ₋₁

### Speed Tricks for AP:
| Property | Application |
|----------|-------------|
| Middle term = average | In odd-length AP, sum = middle term × count |
| Equally spaced terms sum | Sum = middle pair average × count |
| Select terms | 3 terms: a−d, a, a+d. 4 terms: a−3d, a−d, a+d, a+3d |

---

## PILLAR 2: GEOMETRIC PROGRESSION (GP)

### Level 0: Definition
A sequence where the **common ratio (r)** between consecutive terms is constant.
```
a, ar, ar², ar³, ...
```

### Level 1: Formulas

**nth term:** Tₙ = arⁿ⁻¹

**Sum of n terms:**
```
Sₙ = a(rⁿ − 1)/(r − 1)    when r > 1
Sₙ = a(1 − rⁿ)/(1 − r)    when r < 1
```

**Sum to infinity (|r| < 1):**
```
S∞ = a / (1 − r)
```

**Derivation:**
```
Sₙ = a + ar + ar² + ... + arⁿ⁻¹
rSₙ = ar + ar² + ... + arⁿ
Sₙ − rSₙ = a − arⁿ
Sₙ(1−r) = a(1−rⁿ)
Sₙ = a(1−rⁿ)/(1−r)  ∎
```

### Level 2: Properties
1. If a, b, c are in GP → b² = ac (b is geometric mean)
2. GM ≤ AM always (equality when all terms equal)
3. Product of terms equidistant from ends is constant = a × l
4. Select terms: 3 terms → a/r, a, ar. 4 terms → a/r³, a/r, ar, ar³

---

## PILLAR 3: SPECIAL SERIES

### Sum Formulas (MUST memorize):
```
Σk (k=1 to n)  = n(n+1)/2
Σk² (k=1 to n) = n(n+1)(2n+1)/6
Σk³ (k=1 to n) = [n(n+1)/2]² = (Σk)²
```

### Derivation of Σk²:
```
Using (k+1)³ − k³ = 3k² + 3k + 1
Sum from k=1 to n: (n+1)³ − 1 = 3Σk² + 3Σk + n
n³ + 3n² + 3n = 3Σk² + 3n(n+1)/2 + n
3Σk² = n³ + 3n² + 2n − 3n(n+1)/2
Σk² = n(n+1)(2n+1)/6  ∎
```

### Other Useful Series:
```
1 + 3 + 5 + ... + (2n−1) = n²     (sum of first n odd numbers)
2 + 4 + 6 + ... + 2n = n(n+1)     (sum of first n even numbers)
```

---

## PILLAR 4: HP & AGP (Less frequent but appears)

### Harmonic Progression (HP):
If a₁, a₂, a₃, ... are in HP, then 1/a₁, 1/a₂, 1/a₃, ... are in AP.
**There's NO direct formula for sum of HP.** Always convert to AP.

### Arithmetic-Geometric Progression (AGP):
Terms: a, (a+d)r, (a+2d)r², ...

Sum to infinity (|r| < 1):
```
S∞ = a/(1−r) + dr/(1−r)²
```

---

## PILLAR 5: CAT PATTERNS & SPEED

### Decision Tree
```
SERIES QUESTION
├── Constant difference between terms?
│   └── AP → use Sₙ = n/2(first+last)
├── Constant ratio between terms?
│   └── GP → use Sₙ = a(rⁿ−1)/(r−1)
├── Sum of natural numbers / squares / cubes?
│   └── Direct formulae
├── "Find the sum of series 1/1×2 + 1/2×3 + ..."?
│   └── Telescoping: 1/k(k+1) = 1/k − 1/(k+1)
├── Infinite GP?
│   └── S∞ = a/(1−r) if |r| < 1
└── Pattern not obvious?
    └── Find differences of consecutive terms → is THAT an AP/GP?
```

### Telescoping Series (CAT Favorite):
```
Σ 1/[k(k+1)] = Σ [1/k − 1/(k+1)] = 1 − 1/(n+1) = n/(n+1)
Σ 1/[k(k+2)] = (1/2)Σ [1/k − 1/(k+2)]
```

### 60-SECOND FRAMEWORK
```
Step 1: Identify type (AP/GP/Special/Telescoping)   [10 sec]
Step 2: Extract a, d (or r), and n                  [10 sec]
Step 3: Apply formula                                [20 sec]
Step 4: Simplify                                     [15 sec]
Step 5: Cross-check with small case                  [5 sec]
```

---

**→ Proceed to: [04_Logarithms.md](./04_Logarithms.md)**
