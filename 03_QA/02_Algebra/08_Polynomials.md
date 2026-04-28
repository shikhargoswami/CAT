# Polynomials — CAT 2026 Mastery Guide

> **CAT Weightage:** Part of Equations & Polynomials (34 Qs total) | **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
POLYNOMIALS MASTERY = f(
  REMAINDER THEOREM            ×
  FACTOR THEOREM               ×
  POLYNOMIAL DIVISION          ×
  VIETA'S FOR HIGHER DEGREE    ×
  SPECIAL IDENTITIES
)
```

---

## PILLAR 1: REMAINDER & FACTOR THEOREMS

### Remainder Theorem:
When polynomial P(x) is divided by (x − a), the remainder = P(a).

**Derivation:**
```
P(x) = (x−a)·Q(x) + R    [where Q is quotient, R is remainder]
Put x = a: P(a) = 0·Q(a) + R = R  ∎
```

### Factor Theorem:
(x − a) is a factor of P(x) if and only if P(a) = 0.

**This is just Remainder Theorem with R = 0.**

### Generalized Remainder:
When P(x) is divided by (ax + b), remainder = P(−b/a).

---

## PILLAR 2: ALGEBRAIC IDENTITIES (Speed Tools)

### Must-Know Identities:
```
(a+b)² = a² + 2ab + b²
(a−b)² = a² − 2ab + b²
(a+b)(a−b) = a² − b²
(a+b)³ = a³ + 3a²b + 3ab² + b³ = a³ + b³ + 3ab(a+b)
(a−b)³ = a³ − 3a²b + 3ab² − b³ = a³ − b³ − 3ab(a−b)
a³ + b³ = (a+b)(a² − ab + b²)
a³ − b³ = (a−b)(a² + ab + b²)
a³ + b³ + c³ − 3abc = (a+b+c)(a² + b² + c² − ab − bc − ca)
```

### The Special Case:
```
If a + b + c = 0, then a³ + b³ + c³ = 3abc
```
**CAT loves this identity.** Appears almost every year.

### Extended Vieta's (Cubic ax³+bx²+cx+d=0 with roots α,β,γ):
```
α + β + γ = −b/a
αβ + βγ + αγ = c/a
αβγ = −d/a
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Identify — is it remainder, factor, or identity?   [5 sec]
Step 2: Remainder/Factor → substitute the root value       [15 sec]
Step 3: Identity → match pattern from the list above       [10 sec]
Step 4: a+b+c=0 → use a³+b³+c³=3abc shortcut             [15 sec]
Step 5: Simplify and verify                                 [15 sec]
```

---

**→ Proceed to: [09_Maxima_Minima_Algebraic.md](./09_Maxima_Minima_Algebraic.md)**
