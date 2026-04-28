# Ratio & Proportion — CAT 2026 Mastery Guide

> **CAT Weightage:** 22 questions in last 5 years (highest in Arithmetic!) | **Priority:** ⭐⭐⭐
> **This is the LANGUAGE of comparison** — nearly every arithmetic word problem uses ratios.

---

## THE MASTER EQUATION

```
RATIO & PROPORTION MASTERY = f(
  RATIO AS MULTIPLIER         ×
  PROPORTION TYPES            ×
  COMPONENDO-DIVIDENDO        ×
  VARIATION (DIRECT/INVERSE)  ×
  RATIO MANIPULATION SPEED    ×
  WORD-PROBLEM TRANSLATION
)
```

---

## PILLAR 1: RATIO AS A MULTIPLIER

### WHY?
Without understanding that a:b = ak:bk for any k, you cannot solve distribution, partnership, or comparison problems.

### WHAT — Atomic Truth

**Level 0:**
> A ratio a:b means "for every a units of the first, there are b units of the second."
> a:b = a/b. The ratio IS a fraction.

**Level 1 — The Multiplier Concept (k):**
If A:B = 3:5, then A = 3k and B = 5k for some positive constant k.
- Total = A + B = 8k
- Difference = B − A = 2k
- If total = 400, then 8k = 400 → k = 50 → A = 150, B = 250

**This single technique solves 60%+ of ratio questions.**

**Level 2 — Combining Ratios:**

| Given | Method | Result |
|-------|--------|--------|
| A:B = 2:3 and B:C = 4:5 | Make B common: A:B = 8:12, B:C = 12:15 | A:B:C = 8:12:15 |
| A:B = 2:3 and A:C = 4:7 | Make A common: A:B = 4:6, A:C = 4:7 | A:B:C = 4:6:7 |

**Speed Rule:** To combine a:b and b:c, take LCM of the two b-values.

**Level 3 — Duplicate, Triplicate, Sub-duplicate Ratios:**
| Type | Definition | Example (2:3) |
|------|-----------|---------------|
| Duplicate | a²:b² | 4:9 |
| Triplicate | a³:b³ | 8:27 |
| Sub-duplicate | √a:√b | √2:√3 |

### FAILURE MODE
> Forgetting that ratio gives RELATIVE values, not absolute. A:B = 2:3 does NOT mean A=2 and B=3.

---

## PILLAR 2: PROPORTION TYPES

### WHAT — The Four Types

**1. Direct Proportion:** A/B = constant → If A doubles, B doubles.
```
A₁/B₁ = A₂/B₂
```

**2. Inverse Proportion:** A × B = constant → If A doubles, B halves.
```
A₁ × B₁ = A₂ × B₂
```

**3. Componendo-Dividendo:**
If a/b = c/d, then:
```
(a + b)/(a − b) = (c + d)/(c − d)
```

**Derivation:**
```
Let a/b = c/d = k
Then a = bk, c = dk
(a+b)/(a−b) = (bk+b)/(bk−b) = b(k+1)/b(k−1) = (k+1)/(k−1)
(c+d)/(c−d) = (dk+d)/(dk−d) = d(k+1)/d(k−1) = (k+1)/(k−1)
Hence equal. ∎
```

**4. Continued Proportion:** a:b = b:c → b² = ac (b is the geometric mean)

### SPEED APPLICATION — Componendo-Dividendo

**CAT Classic:** If (x+y)/(x−y) = 7/3, find x:y.
```
By Componendo-Dividendo in reverse:
x/y = (7+3)/(7−3) = 10/4 = 5/2
So x:y = 5:2
```
This saves 30+ seconds vs. cross-multiplication and solving.

---

## PILLAR 3: VARIATION

### WHAT

**Direct Variation:** y = kx (y ∝ x)
**Inverse Variation:** y = k/x (y ∝ 1/x)
**Joint Variation:** z = kxy (z varies directly with both x and y)
**Partial Variation:** y = kx + c (mix of constant and variable parts)

### The "Chain Rule" for Multi-Variable Problems

When multiple quantities are related:
```
Men × Days × Hours = Work (constant if same work)
M₁ × D₁ × H₁ = M₂ × D₂ × H₂
```
This is the foundation of Time & Work problems.

---

## PILLAR 4: CAT PATTERNS & SPEED TECHNIQUES

### Decision Tree

```
RATIO QUESTION
├── "Divide X in ratio a:b:c"?
│   └── Parts = X×a/(a+b+c), X×b/(a+b+c), X×c/(a+b+c)
├── "A:B and B:C given, find A:C"?
│   └── Make B common using LCM
├── "Ratio changed after addition/removal"?
│   └── Use a:b = ak:bk, set up equation with k
├── "Income:Expenditure and Savings given"?
│   └── Savings = Income − Expenditure = (a−b)k
├── "Componendo-Dividendo pattern"?
│   └── (a+b)/(a−b) = (c+d)/(c−d)
└── Partnership / Investment problem?
    └── Profit share ∝ Capital × Time
```

### Partnership Formula
```
Profit_A : Profit_B = (Capital_A × Time_A) : (Capital_B × Time_B)
```

### 60-SECOND FRAMEWORK
```
Step 1: Express all quantities using ratio multiplier k     [10 sec]
Step 2: Use the given absolute value to find k              [15 sec]
Step 3: Calculate required quantities                        [25 sec]
Step 4: Verify by checking if ratio holds                    [10 sec]
```

---

## BRIDGE TO NEXT TOPIC

Ratios lead directly into **Averages** — weighted averages are ratios of quantities, and the alligation method uses ratios to find mixing proportions.

**→ Proceed to: [04_Averages.md](./04_Averages.md)**
