# Probability — CAT 2026 Mastery Guide

> **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
PROBABILITY MASTERY = f(
  CLASSICAL DEFINITION          ×
  ADDITION & MULTIPLICATION RULES ×
  CONDITIONAL PROBABILITY       ×
  BAYES THEOREM (BASIC)         ×
  COMMON CAT PATTERNS
)
```

---

## PILLAR 1: CLASSICAL PROBABILITY

### Level 0:
```
P(E) = Favorable outcomes / Total outcomes
0 ≤ P(E) ≤ 1
P(not E) = 1 − P(E)
```

---

## PILLAR 2: RULES

### Addition Rule:
```
P(A or B) = P(A) + P(B) − P(A and B)
If mutually exclusive: P(A or B) = P(A) + P(B)
```

### Multiplication Rule:
```
P(A and B) = P(A) × P(B|A)
If independent: P(A and B) = P(A) × P(B)
```

---

## PILLAR 3: CONDITIONAL PROBABILITY

```
P(A|B) = P(A ∩ B) / P(B)
```

### Bayes' Theorem:
```
P(A|B) = P(B|A) × P(A) / P(B)
```

Where P(B) = P(B|A)P(A) + P(B|A')P(A')  [Total Probability]

---

## PILLAR 4: COMMON CAT PATTERNS

### Dice Problems:
- Two dice: 36 total outcomes
- P(sum = 7) = 6/36 = 1/6 (highest probability sum)
- P(sum = 2) = P(sum = 12) = 1/36

### Card Problems:
- 52 cards: 4 suits × 13 ranks
- P(Ace) = 4/52 = 1/13
- P(same suit for 2 cards) = C(13,2)/C(52,2)

### Coin Problems:
- n coins: 2ⁿ total outcomes
- P(exactly k heads) = C(n,k)/2ⁿ

### "At Least One" Pattern:
```
P(at least 1) = 1 − P(none) = 1 − P(all fail)
```
This is the MOST important trick. Always use complementary counting.

### Expected Value:
```
E(X) = Σ [xᵢ × P(xᵢ)]
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Define the sample space (total outcomes)         [10 sec]
Step 2: Count favorable outcomes (use P&C)               [20 sec]
Step 3: "At least" → use complement: 1 − P(none)        [10 sec]
Step 4: Multiple events → check independence             [10 sec]
Step 5: Compute P = favorable/total                      [10 sec]
```

---

**→ Proceed to: [03_Set_Theory.md](./03_Set_Theory.md)**
