# Linear Equations — CAT 2026 Mastery Guide

> **CAT Weightage:** Part of Equations & Polynomials (34 questions in 5 years) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
LINEAR EQUATIONS MASTERY = f(
  SOLUTION METHODS             ×
  WORD PROBLEM TRANSLATION     ×
  SPECIAL CASES (no/infinite)  ×
  INTEGER SOLUTION CONSTRAINTS ×
  SPEED TECHNIQUES
)
```

---

## PILLAR 1: SYSTEMS OF LINEAR EQUATIONS

### Level 0: One variable → ax = b → x = b/a

### Level 1: Two Variables — Three Methods:

**Method 1 — Substitution:** Solve one equation for one variable, substitute.
**Method 2 — Elimination:** Multiply to make coefficients equal, subtract.
**Method 3 — Cross-Multiplication (Fastest for CAT):**

For a₁x + b₁y + c₁ = 0 and a₂x + b₂y + c₂ = 0:
```
x/(b₁c₂ − b₂c₁) = y/(c₁a₂ − c₂a₁) = 1/(a₁b₂ − a₂b₁)
```

### Level 2: Condition for Solutions

| Condition | Result | Geometric Meaning |
|-----------|--------|-------------------|
| a₁/a₂ ≠ b₁/b₂ | Unique solution | Lines intersect |
| a₁/a₂ = b₁/b₂ = c₁/c₂ | Infinite solutions | Lines coincide |
| a₁/a₂ = b₁/b₂ ≠ c₁/c₂ | No solution | Lines parallel |

### Level 3: Integer Solutions (Diophantine)
For ax + by = c with integer solutions:
- Solutions exist iff GCD(a,b) divides c
- If (x₀, y₀) is one solution, general solution: x = x₀ + bt, y = y₀ − at

---

## PILLAR 2: WORD PROBLEM TRANSLATION

### The Framework:
```
Step 1: Define variables (what does x represent?)
Step 2: Extract equations from statements
Step 3: Count: #variables must = #equations for unique solution
Step 4: Solve using fastest method
```

### Common Translation Patterns:
| English | Math |
|---------|------|
| "sum of two numbers" | x + y |
| "one number is k more than the other" | x = y + k |
| "ratio of x to y is a:b" | x/y = a/b → bx = ay |
| "age problems: n years ago/hence" | (x−n) or (x+n) |

### CAT Speed Trick — "Think Ratios":
Many CAT linear equation problems can be solved by ratios without setting up full equations.

"5 pens and 3 pencils cost ₹110. 3 pens and 5 pencils cost ₹90. Find cost of 1 pen + 1 pencil."
```
Add both: 8 pens + 8 pencils = 200 → 1 pen + 1 pencil = 25 ✓
(No need to solve for individual values!)
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Identify what's asked (individual value or combination?)  [5 sec]
Step 2: Can you add/subtract equations to get answer directly?    [10 sec]
Step 3: If yes → do it. If no → elimination/substitution          [30 sec]
Step 4: Check for integer constraints if applicable               [10 sec]
Step 5: Verify in original equations                              [5 sec]
```

---

**→ Proceed to: [02_Quadratic_Equations.md](./02_Quadratic_Equations.md)**
