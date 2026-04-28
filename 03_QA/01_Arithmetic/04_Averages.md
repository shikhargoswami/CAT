# Averages — CAT 2026 Mastery Guide

> **CAT Weightage:** 19 questions in last 5 years | **Priority:** ⭐⭐⭐
> **Averages is the BRIDGE between Ratios and Mixtures** — Weighted average IS alligation.

---

## THE MASTER EQUATION

```
AVERAGES MASTERY = f(
  SIMPLE AVERAGE MECHANICS     ×
  WEIGHTED AVERAGE             ×
  DEVIATION METHOD             ×
  INCLUSION-EXCLUSION          ×
  SPEED ARITHMETIC
)
```

---

## PILLAR 1: SIMPLE AVERAGE — THE ATOMIC TRUTH

### Level 0:
```
Average = Sum / Count
Sum = Average × Count
```

### Level 1 — The "Balancing" Interpretation:
The average is the BALANCING POINT. Deviations above = Deviations below.

If average of {2, 5, 8} = 5:
- 2 is 3 below → deficit = −3
- 5 is 0 → neutral
- 8 is 3 above → surplus = +3
- Net deviation = 0 ✓

**This is why the average is the "center of mass" of the data.**

### Level 2 — Properties:
1. Average always lies between the minimum and maximum values
2. If all values are equal, average = that value
3. Adding a value equal to the current average doesn't change the average
4. Adding a value above the average raises it; below lowers it

### Level 3 — The "New Average" Formulas:

**Adding one value x to a group of n values with average A:**
```
New Average = (nA + x) / (n + 1)
Change in average = (x − A) / (n + 1)
```

**Removing one value x from a group:**
```
New Average = (nA − x) / (n − 1)
```

**Replacing value x with y:**
```
New Average = A + (y − x) / n
```

---

## PILLAR 2: WEIGHTED AVERAGE

### WHY?
Simple average assumes equal weights. In CAT, groups have different sizes — you MUST use weighted average.

### WHAT — The Formula
```
Weighted Average = (w₁x₁ + w₂x₂ + ... + wₙxₙ) / (w₁ + w₂ + ... + wₙ)
```

### The Lever Rule (Visual Speed Method)
For TWO groups with averages A₁ and A₂ and weights w₁ and w₂:
```
          A₁ ←——d₁——→ Aw ←——d₂——→ A₂
          
w₁/w₂ = d₂/d₁ = (A₂ − Aw)/(Aw − A₁)
```

**The weighted average is CLOSER to the group with MORE weight.**

### HOW — Speed Application

"Class A has 30 students with avg 60. Class B has 20 students with avg 80. Combined average?"
```
Combined = (30×60 + 20×80) / 50 = (1800 + 1600) / 50 = 3400/50 = 68
```

**Using Lever Rule:**
```
w₁:w₂ = 30:20 = 3:2
Aw = A₁ + (A₂−A₁) × w₂/(w₁+w₂) = 60 + 20 × 2/5 = 60 + 8 = 68 ✓
```

---

## PILLAR 3: DEVIATION METHOD (ASSUMED MEAN)

### WHY?
When numbers are large and close together, this saves enormous calculation time.

### HOW
1. Choose an "assumed mean" (a) close to the actual average
2. Calculate deviations: dᵢ = xᵢ − a
3. Average = a + (Σdᵢ)/n

**Example:** Average of 78, 82, 85, 79, 76
```
Assumed mean = 80
Deviations: −2, +2, +5, −1, −4 → Sum = 0
Average = 80 + 0/5 = 80
```

**Example:** Average of 1023, 1047, 1031, 1059
```
Assumed mean = 1040
Deviations: −17, +7, −9, +19 → Sum = 0
Average = 1040 + 0/4 = 1040
```

---

## PILLAR 4: CAT PATTERNS & 60-SECOND METHODS

### Decision Tree
```
AVERAGES QUESTION
├── Simple "find average" / "find sum"?
│   └── Sum = Avg × Count
├── Value added/removed/replaced?
│   └── New Avg = A ± (change)/new count
├── Two groups combined?
│   └── Weighted average or Lever Rule
├── "Average increased/decreased by k when..."?
│   └── Change × count = individual contribution
├── Cricket/batting average?
│   └── Track cumulative sum and count
└── Large numbers close together?
    └── Deviation method
```

### CAT Classic: "Average Changes" Pattern

"Average of n numbers is A. When one number x is replaced by y, average becomes B."
```
y − x = n(B − A)
y = x + n(B − A)
```

"Average of n numbers is A. One more number added, average becomes B."
```
New number = (n+1)B − nA = nB + B − nA = n(B−A) + B
```

### EXECUTABLE CHECKLIST
- [ ] Always compute Sum first (Sum = Avg × Count)
- [ ] For two-group problems, use Lever Rule for speed
- [ ] For large numbers, use Deviation Method
- [ ] "Average changed by k" → total change = k × count

---

## BRIDGE TO NEXT TOPIC

Averages connects directly to **Time, Speed & Distance** — average speed is a weighted average (weighted by time or distance), NOT a simple average of speeds.

**→ Proceed to: [05_Time_Speed_Distance.md](./05_Time_Speed_Distance.md)**
