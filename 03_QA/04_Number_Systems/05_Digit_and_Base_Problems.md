# Digit & Base Number Problems — CAT 2026 Mastery Guide

> **Priority:** ⭐

---

## DIGIT-BASED PROBLEMS

### Representation: A 2-digit number with tens digit a and unit digit b:
```
Number = 10a + b    (where 1 ≤ a ≤ 9, 0 ≤ b ≤ 9)
Reversed number = 10b + a
Sum = 11(a+b)
Difference = 9|a−b|
```

### A 3-digit number (a, b, c):
```
Number = 100a + 10b + c
Reversed = 100c + 10b + a
Difference = 99|a−c|
```

### Key Insight: The difference of a number and its reverse is ALWAYS divisible by 9 (2-digit) or 99 (3-digit).

---

## BASE NUMBER SYSTEMS

### Conversion: Base b to Base 10:
```
(d₃d₂d₁d₀)_b = d₃×b³ + d₂×b² + d₁×b + d₀
```

### Conversion: Base 10 to Base b:
Repeatedly divide by b, collect remainders (bottom to top).

### Example: Convert 156₁₀ to base 7:
```
156 ÷ 7 = 22 rem 2
22 ÷ 7 = 3 rem 1
3 ÷ 7 = 0 rem 3
Answer: 312₇
```

### Key Fact: A number in base b has digits only from 0 to (b−1).

---

**This completes Number Systems. → Proceed to Modern Mathematics.**
