# Divisibility Rules — CAT 2026 Mastery Guide

> **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
DIVISIBILITY MASTERY = f(
  RULES FOR ALL KEY DIVISORS   ×
  COMBINED DIVISIBILITY        ×
  SPEED APPLICATION
)
```

---

## THE COMPLETE DIVISIBILITY TABLE

| Divisor | Rule |
|---------|------|
| **2** | Last digit is even (0,2,4,6,8) |
| **3** | Sum of digits divisible by 3 |
| **4** | Last two digits divisible by 4 |
| **5** | Last digit is 0 or 5 |
| **6** | Divisible by BOTH 2 AND 3 |
| **7** | Double the last digit, subtract from rest. Repeat. Result divisible by 7. |
| **8** | Last three digits divisible by 8 |
| **9** | Sum of digits divisible by 9 |
| **10** | Last digit is 0 |
| **11** | Alternating sum of digits (odd position − even position) divisible by 11 |
| **12** | Divisible by BOTH 3 AND 4 |
| **13** | Add 4× last digit to the rest. Repeat. Result divisible by 13. |
| **25** | Last two digits divisible by 25 |

### Combined Divisibility Principle:
To check divisibility by n, factorize n into CO-PRIME factors and check each.
```
Example: Divisible by 12? → Check 3 AND 4 (co-prime factors)
NOT: Check 2 AND 6 (not co-prime — both share factor 2)
```

### Speed Application:
"Is 3,924 divisible by 12?"
```
By 3: 3+9+2+4 = 18 ✓ (divisible by 3)
By 4: Last two digits = 24, 24/4 = 6 ✓
Therefore 3924 is divisible by 12 ✓
```

### Divisibility Rule for 7 (Worked Example):
"Is 2,394 divisible by 7?"
```
239 − 2(4) = 239 − 8 = 231
23 − 2(1) = 23 − 2 = 21
21/7 = 3 ✓ → 2394 is divisible by 7
```

---

**→ Proceed to: [02_Factors_and_Divisors.md](./02_Factors_and_Divisors.md)**
