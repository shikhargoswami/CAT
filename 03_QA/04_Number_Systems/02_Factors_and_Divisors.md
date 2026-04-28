# Factors & Divisors — CAT 2026 Mastery Guide

> **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
FACTORS MASTERY = f(
  PRIME FACTORIZATION          ×
  NUMBER OF FACTORS            ×
  SUM OF FACTORS               ×
  FACTOR PROPERTIES
)
```

---

## PILLAR 1: PRIME FACTORIZATION

Every integer > 1 can be uniquely expressed as: N = p₁^a₁ × p₂^a₂ × ... × pₖ^aₖ

---

## PILLAR 2: FACTOR FORMULAS

For N = p₁^a₁ × p₂^a₂ × ... × pₖ^aₖ:

### Number of Factors:
```
τ(N) = (a₁+1)(a₂+1)...(aₖ+1)
```

### Sum of Factors:
```
σ(N) = [(p₁^(a₁+1)−1)/(p₁−1)] × [(p₂^(a₂+1)−1)/(p₂−1)] × ...
```

### Number of Factor Pairs:
```
= τ(N)/2  if N is not a perfect square
= (τ(N)−1)/2 + 1  if N is a perfect square
```

### Product of All Factors:
```
= N^(τ(N)/2)
```

**Derivation of Number of Factors:**
```
Each factor of N = p₁^b₁ × p₂^b₂ × ... where 0 ≤ bᵢ ≤ aᵢ
Choices for b₁: (a₁+1), for b₂: (a₂+1), ...
Total = (a₁+1)(a₂+1)...(aₖ+1)  ∎
```

---

## PILLAR 3: SPECIAL PROPERTIES

### Number of ODD factors: Ignore all factors of 2.
If N = 2^a × (odd part), odd factors = factors of odd part.

### Number of EVEN factors: Total factors − Odd factors.

### Sum of EVEN factors: σ(N) − σ(odd part of N).

### Perfect Square condition: All exponents in prime factorization are EVEN.

### Example: N = 360 = 2³ × 3² × 5¹
```
Total factors = (3+1)(2+1)(1+1) = 4×3×2 = 24
Sum = [(2⁴−1)/1] × [(3³−1)/2] × [(5²−1)/4] = 15 × 13 × 6 = 1170
Odd factors = factors of 3²×5¹ = (2+1)(1+1) = 6
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Prime factorize the number                     [15 sec]
Step 2: Apply the appropriate formula                    [15 sec]
Step 3: For "number of factors of N²" → use 2aᵢ+1       [10 sec]
Step 4: Compute                                          [15 sec]
Step 5: Verify with small example if unsure               [5 sec]
```

---

**→ Proceed to: [03_Remainder_Theorems.md](./03_Remainder_Theorems.md)**
