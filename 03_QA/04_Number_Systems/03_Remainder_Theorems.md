# Remainder Theorems — CAT 2026 Mastery Guide

> **Priority:** ⭐⭐ (Appears in tricky QA questions)

---

## THE MASTER EQUATION

```
REMAINDER MASTERY = f(
  BASIC REMAINDER ARITHMETIC   ×
  CYCLICITY                    ×
  FERMAT'S LITTLE THEOREM      ×
  EULER'S THEOREM              ×
  CHINESE REMAINDER THEOREM    ×
  WILSON'S THEOREM
)
```

---

## PILLAR 1: REMAINDER ARITHMETIC

### Level 0:
```
a = bq + r → a mod b = r (remainder when a÷b)
```

### Level 1 — Properties:
```
(a + b) mod n = [(a mod n) + (b mod n)] mod n
(a × b) mod n = [(a mod n) × (b mod n)] mod n
(a − b) mod n = [(a mod n) − (b mod n) + n] mod n
```

### Speed Application:
"Remainder when 47 × 53 ÷ 7?"
```
47 mod 7 = 5, 53 mod 7 = 4
5 × 4 = 20, 20 mod 7 = 6
Answer: 6
```

---

## PILLAR 2: CYCLICITY (UNIT DIGIT)

### Unit Digit Cycles:
| Base ending | Cycle | Period |
|-------------|-------|--------|
| 0 | 0,0,0,0 | 1 |
| 1 | 1,1,1,1 | 1 |
| 2 | 2,4,8,6 | 4 |
| 3 | 3,9,7,1 | 4 |
| 4 | 4,6,4,6 | 2 |
| 5 | 5,5,5,5 | 1 |
| 6 | 6,6,6,6 | 1 |
| 7 | 7,9,3,1 | 4 |
| 8 | 8,4,2,6 | 4 |
| 9 | 9,1,9,1 | 2 |

### Method: For unit digit of aⁿ:
1. Find the cycle of a's unit digit (period p)
2. Find n mod p → that position in the cycle gives the answer

---

## PILLAR 3: FERMAT'S LITTLE THEOREM

### Statement:
If p is prime and gcd(a,p) = 1:
```
a^(p−1) ≡ 1 (mod p)
```

### Application:
"Remainder when 2¹⁰⁰ ÷ 7?"
```
p=7, p−1=6. So 2⁶ ≡ 1 (mod 7)
100 = 6×16 + 4
2¹⁰⁰ = (2⁶)¹⁶ × 2⁴ ≡ 1¹⁶ × 16 ≡ 16 mod 7 ≡ 2
Answer: 2
```

---

## PILLAR 4: EULER'S THEOREM (Generalization)

### Statement:
If gcd(a,n) = 1:
```
a^φ(n) ≡ 1 (mod n)
```
Where φ(n) = Euler's totient function = count of numbers 1 to n co-prime with n.

### Computing φ(n):
```
φ(n) = n × ∏(1 − 1/p) for each prime factor p of n
```

**Example:** φ(12) = 12 × (1−1/2) × (1−1/3) = 12 × 1/2 × 2/3 = 4

---

## PILLAR 5: CHINESE REMAINDER THEOREM

If N ≡ r₁ (mod m₁) and N ≡ r₂ (mod m₂) where gcd(m₁,m₂)=1:
There exists a unique solution mod (m₁×m₂).

### CAT Application:
"Find the smallest number that gives remainder 2 when divided by 3 and remainder 3 when divided by 5."
```
N ≡ 2 (mod 3): N = 3k+2 → 2, 5, 8, 11, 14, 17, ...
N ≡ 3 (mod 5): N = 5m+3 → 3, 8, 13, 18, ...
Common: N = 8 (smallest). General: N = 15t + 8.
```

---

## PILLAR 6: WILSON'S THEOREM

```
(p−1)! ≡ −1 (mod p)  iff p is prime
```

### CAT Application: "Remainder when 16! ÷ 17?"
Answer: 16! ≡ −1 ≡ 16 (mod 17)

---

## 60-SECOND FRAMEWORK
```
Step 1: Is it unit digit? → Use cyclicity              [5 sec]
Step 2: Is divisor prime? → Fermat's Little Theorem     [5 sec]
Step 3: Not prime? → Euler's Theorem                    [10 sec]
Step 4: Multiple conditions? → CRT                      [10 sec]
Step 5: Compute using remainder arithmetic               [25 sec]
Step 6: Verify with small case                           [5 sec]
```

---

**→ Proceed to: [04_Factorials.md](./04_Factorials.md)**
