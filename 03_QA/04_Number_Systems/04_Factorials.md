# Factorials — CAT 2026 Mastery Guide

> **Priority:** ⭐⭐

---

## KEY CONCEPTS

### Definition: n! = 1 × 2 × 3 × ... × n, 0! = 1

---

## PILLAR 1: HIGHEST POWER OF PRIME p IN n!

### Legendre's Formula:
```
Highest power of p in n! = ⌊n/p⌋ + ⌊n/p²⌋ + ⌊n/p³⌋ + ...
```
(Continue until pᵏ > n)

### CAT Classic: "How many trailing zeros in 100!?"
Trailing zeros = highest power of 10 = min(power of 2, power of 5) = power of 5
```
⌊100/5⌋ + ⌊100/25⌋ + ⌊100/125⌋ = 20 + 4 + 0 = 24 trailing zeros
```

### Quick Reference:
| n! | Trailing Zeros |
|-----|---------------|
| 10! | 2 |
| 20! | 4 |
| 25! | 6 |
| 50! | 12 |
| 100! | 24 |
| 200! | 49 |
| 1000! | 249 |

---

## PILLAR 2: HIGHEST POWER OF COMPOSITE IN n!

For composite number (e.g., 12 = 2² × 3):
1. Find highest power of each prime factor in n!
2. Divide by the exponent needed
3. Take the MINIMUM

**Example:** Highest power of 12 in 30!
```
Power of 2 in 30! = 15+7+3+1 = 26 → available 2²s = ⌊26/2⌋ = 13
Power of 3 in 30! = 10+3+1 = 14 → available 3¹s = 14
Min(13, 14) = 13 → 12¹³ divides 30!
```

---

## 60-SECOND FRAMEWORK
```
Step 1: "Trailing zeros" → count power of 5 in n!       [5 sec]
Step 2: "Highest power" → Legendre's formula              [10 sec]
Step 3: Composite? → factorize, find each prime, take min [20 sec]
Step 4: Compute the floor divisions                        [20 sec]
Step 5: Answer                                             [5 sec]
```

---

**→ Proceed to: [05_Digit_and_Base_Problems.md](./05_Digit_and_Base_Problems.md)**
