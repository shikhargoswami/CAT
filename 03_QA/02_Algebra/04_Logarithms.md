# Logarithms — CAT 2026 Mastery Guide

> **CAT Weightage:** 20 questions in 5 years (trending UP — 8 in 2024!) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
LOGARITHM MASTERY = f(
  DEFINITION (LOG = INVERSE OF EXPONENT) ×
  LOG LAWS                                ×
  CHANGE OF BASE                          ×
  LOG EQUATIONS & INEQUALITIES            ×
  SPEED COMPUTATION
)
```

---

## PILLAR 1: THE DEFINITION

### Level 0 — Atomic Truth:
```
log_a(b) = c   ⟺   aᶜ = b
```
"Log base a of b equals c" means "a raised to c gives b."

**The log IS the exponent.** log₂(8) = 3 because 2³ = 8.

### Level 1 — Domain Constraints:
```
log_a(b) is defined only when: a > 0, a ≠ 1, b > 0
```

### Special Values:
```
log_a(1) = 0       (because a⁰ = 1)
log_a(a) = 1       (because a¹ = a)
log_a(aⁿ) = n      (by definition)
a^(log_a(b)) = b   (inverse property)
```

---

## PILLAR 2: THE LOG LAWS

### The Three Fundamental Laws:

```
1. log_a(xy) = log_a(x) + log_a(y)     [Product Rule]
2. log_a(x/y) = log_a(x) − log_a(y)    [Quotient Rule]
3. log_a(xⁿ) = n × log_a(x)            [Power Rule]
```

### Derivations:
```
Let log_a(x) = p → aᵖ = x
Let log_a(y) = q → aᵠ = y

Product: xy = aᵖ × aᵠ = aᵖ⁺ᵠ → log_a(xy) = p+q = log_a(x) + log_a(y)  ∎
Quotient: x/y = aᵖ/aᵠ = aᵖ⁻ᵠ → log_a(x/y) = p−q  ∎
Power: xⁿ = (aᵖ)ⁿ = aⁿᵖ → log_a(xⁿ) = np = n·log_a(x)  ∎
```

### Corollary:
```
log_a(1/x) = −log_a(x)      [Put n = −1 in power rule]
log_a(√x) = (1/2)log_a(x)   [Put n = 1/2]
```

---

## PILLAR 3: CHANGE OF BASE

### The Formula:
```
log_a(b) = log_c(b) / log_c(a)     [for any valid base c]
```

### Derivation:
```
Let log_a(b) = x → aˣ = b
Take log_c of both sides: x·log_c(a) = log_c(b)
x = log_c(b) / log_c(a)  ∎
```

### Critical Consequences:
```
log_a(b) = 1 / log_b(a)                    [RECIPROCAL RULE]
log_a(b) × log_b(c) = log_a(c)             [CHAIN RULE]
log_a(b) × log_b(c) × log_c(a) = 1         [CYCLIC RULE]
```

### CAT Favorite Pattern:
"Find 1/log₂(n) + 1/log₃(n) + 1/log₅(n)"
```
= log_n(2) + log_n(3) + log_n(5) = log_n(30)     [Using reciprocal + product rule]
```

---

## PILLAR 4: LOG EQUATIONS & INEQUALITIES

### Solving Log Equations:
```
Step 1: Check domain (argument > 0, base > 0 and ≠ 1)
Step 2: Combine logs using laws
Step 3: Convert to exponential form
Step 4: Solve and verify solutions satisfy domain
```

### Log Inequalities — THE TRAP:
```
If a > 1:  log_a(x) > log_a(y)  ⟺  x > y     [inequality preserved]
If 0 < a < 1: log_a(x) > log_a(y)  ⟺  x < y   [inequality FLIPPED]
```

**This is because log base < 1 is a DECREASING function.**

---

## PILLAR 5: SPEED COMPUTATION

### Know These Cold:
```
log₂(1) = 0     log₁₀(10) = 1
log₂(2) = 1     log₁₀(100) = 2
log₂(4) = 2     log₁₀(1000) = 3
log₂(8) = 3     log₁₀(2) ≈ 0.301
log₂(16) = 4    log₁₀(3) ≈ 0.477
log₂(32) = 5    log₁₀(5) = log₁₀(10/2) = 1 − 0.301 = 0.699
log₂(64) = 6    log₁₀(7) ≈ 0.845
log₃(9) = 2     log₁₀(e) ≈ 0.434
log₃(27) = 3    ln(10) ≈ 2.303
```

### 60-SECOND FRAMEWORK
```
Step 1: All logs to same base (usually 10 or natural)  [10 sec]
Step 2: Apply log laws to simplify                       [15 sec]
Step 3: Convert to exponential form if needed            [10 sec]
Step 4: Solve                                            [15 sec]
Step 5: Check domain (arguments > 0)                     [10 sec]
```

---

**→ Proceed to: [05_Functions_and_Graphs.md](./05_Functions_and_Graphs.md)**
