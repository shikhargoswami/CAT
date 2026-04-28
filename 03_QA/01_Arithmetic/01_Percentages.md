# Percentages — CAT 2026 Mastery Guide

> **CAT Weightage:** Part of Arithmetic (~40% of QA) | **Priority:** ⭐⭐⭐ Highest
> **Percentages is the FOUNDATION of Arithmetic** — Profit/Loss, SI/CI, Ratio, Data Interpretation ALL reduce to percentage operations.

---

## THE MASTER EQUATION

```
PERCENTAGE MASTERY = f(
  BASE-REFERENCE CLARITY      ×
  FRACTION-PERCENT FLUENCY    ×
  SUCCESSIVE CHANGE MECHANICS ×
  REVERSE PERCENTAGE LOGIC    ×
  SPEED ARITHMETIC            ×
  PATTERN RECOGNITION
)
```

**What this means:** Every percentage question tests one or more of these 6 pillars. Missing ANY one causes systematic errors.

---

## PILLAR 1: BASE-REFERENCE CLARITY

### WHY do I need this pillar?
Without knowing **what the percentage is OF** (the base), every calculation is wrong. 80% of percentage errors in CAT come from choosing the wrong base.

### WHAT is it — Atomic Truth (Level 0)

**Level 0 — The Irreducible Truth:**
> "Percent" = "Per Centum" = "Per Hundred"
> **x% of B = (x/100) × B**
> Here, **B is the BASE** — the quantity we're taking the percentage OF.

**Level 1 — The Base Rule:**
The word **"of"** in a percentage statement tells you the base.
- "A is 30% of B" → Base = B → A = 0.3 × B
- "A is 30% more than B" → Base = B → A = B + 0.3B = 1.3B
- "A is 30% less than B" → Base = B → A = B − 0.3B = 0.7B

**Level 2 — The Asymmetry Trap:**
"A is 25% more than B" ≠ "B is 25% less than A"

| Statement | Equation | Base |
|-----------|----------|------|
| A is 25% more than B | A = 1.25B | B |
| B is what % less than A? | B = A/1.25 = 0.8A → B is 20% less than A | A |

**The trap:** The percentage changes when the base changes.

**Level 3 — Percentage Change Formula:**
```
% Change = [(New − Old) / Old] × 100
```
The base is ALWAYS the **Old** (original) value.

### HOW does it work mechanically?
When we say "increase by 20%," we multiply by (1 + 20/100) = 1.20.
When we say "decrease by 20%," we multiply by (1 − 20/100) = 0.80.

These are **multiplying factors (MF)**:
| Change | Multiplying Factor |
|--------|-------------------|
| +x% | 1 + x/100 |
| −x% | 1 − x/100 |
| +20% | 1.20 |
| −20% | 0.80 |
| +33.33% | 4/3 |
| −25% | 3/4 |

### FAILURE MODE
> **If you don't understand this pillar:** You will confuse "A is 20% more than B" with "B is 20% less than A." On CAT, this single error costs 4 marks (+3 lost, −1 penalty). In 2023-2025, at least 2 questions per slot tested this exact trap.

### EXECUTABLE CHECKLIST
- [ ] Before ANY calculation, identify the BASE (what comes after "of")
- [ ] Write the multiplying factor immediately
- [ ] If the question switches "more than" ↔ "less than," recalculate with new base
- [ ] Never assume symmetry of percentages

---

## PILLAR 2: FRACTION-PERCENT FLUENCY

### WHY do I need this pillar?
CAT is a speed test. Converting percentages to fractions (and back) mentally saves 20-40 seconds per question. That's 5+ extra minutes in the QA section.

### WHAT is it — The Speed Table

**You MUST memorize this table cold (< 1 second recall):**

| Fraction | Percentage | Fraction | Percentage |
|----------|-----------|----------|-----------|
| 1/2 | 50% | 1/8 | 12.5% |
| 1/3 | 33.33% | 1/9 | 11.11% |
| 2/3 | 66.67% | 1/10 | 10% |
| 1/4 | 25% | 1/11 | 9.09% |
| 3/4 | 75% | 1/12 | 8.33% |
| 1/5 | 20% | 1/15 | 6.67% |
| 2/5 | 40% | 1/16 | 6.25% |
| 3/5 | 60% | 1/20 | 5% |
| 4/5 | 80% | 1/25 | 4% |
| 1/6 | 16.67% | 2/7 | 28.57% |
| 5/6 | 83.33% | 3/7 | 42.86% |
| 1/7 | 14.28% | 3/8 | 37.5% |

### HOW — The Conversion Mechanic

**Percentage → Fraction:** Divide by 100, simplify.
- 37.5% = 37.5/100 = 375/1000 = 3/8

**Fraction → Percentage:** Multiply by 100.
- 3/8 × 100 = 37.5%

**The "Complement" Trick:**
If increase = 1/n, then the multiplying factor = (n+1)/n
If decrease = 1/n, then the multiplying factor = (n−1)/n

Example: Increase of 1/7 (14.28%) → MF = 8/7
Decrease of 1/7 (14.28%) → MF = 6/7

### INVERSE PAIR TABLE (Critical for "more/less than" questions)

| If A is x% MORE than B | Then B is y% LESS than A |
|------------------------|-------------------------|
| 10% more (11/10) | 9.09% less (10/11) |
| 20% more (6/5) | 16.67% less (5/6) |
| 25% more (5/4) | 20% less (4/5) |
| 33.33% more (4/3) | 25% less (3/4) |
| 50% more (3/2) | 33.33% less (2/3) |
| 100% more (2/1) | 50% less (1/2) |

**Derivation of the inverse:**
If A = (1 + x/100) × B, then B = A / (1 + x/100)
% decrease from A to B = [x/(100+x)] × 100

### EXECUTABLE CHECKLIST
- [ ] Memorize all fraction-percent pairs (test yourself: cover one column)
- [ ] Practice converting any percentage to its fraction form in < 2 seconds
- [ ] For every "more than" question, instantly recall the inverse "less than" value

---

## PILLAR 3: SUCCESSIVE PERCENTAGE CHANGES

### WHY do I need this pillar?
CAT loves chaining percentage changes (2 or 3 in succession). If you add percentages linearly, you WILL get the wrong answer.

### WHAT is it — Atomic Truth

**Level 0:** Successive changes MULTIPLY, they don't ADD.

If a value changes by a% then b%, the net effect is:
```
Final = Original × (1 + a/100) × (1 + b/100)
```

**Level 1 — The Net Effect Formula:**
For two successive changes of a% and b%:
```
Net % change = a + b + (ab/100)
```

**Derivation:**
```
Let Original = 100
After a% change: 100 × (1 + a/100) = 100 + a
After b% change: (100 + a)(1 + b/100) = 100 + a + b + ab/100
Net change = a + b + ab/100
```

**Level 2 — Three Successive Changes:**
For a%, b%, c%:
```
Net = a + b + c + (ab + bc + ac)/100 + abc/10000
```
But for CAT speed, just multiply the three factors: (1+a/100)(1+b/100)(1+c/100)

### HOW — Worked Examples

**Example 1:** Price increases by 20%, then decreases by 20%. Net change?
```
Net = 20 + (−20) + (20)(−20)/100 = 0 − 4 = −4%
```
**TRAP:** Most students say 0%. It's actually a 4% DECREASE.

**Example 2:** Population increases by 10% each year for 3 years.
```
Final = P × (1.1)³ = P × 1.331
Net increase = 33.1% (NOT 30%)
```

**The General Pattern for equal successive changes:**
| Successive Change | Net Effect |
|-------------------|-----------|
| +10%, +10% | +21% |
| +20%, +20% | +44% |
| +10%, −10% | −1% |
| +20%, −20% | −4% |
| +25%, −25% | −6.25% |
| +x%, −x% | −(x²/100)% — ALWAYS a decrease |

### SPEED TECHNIQUE: The "Cross" Method for Two Changes
```
   a%     b%
    \   /
     × 
    / \
  a+b   ab/100
  
Net = (a + b) + ab/100
```
Just mentally add the two percentages, then add their product divided by 100.

### FAILURE MODE
> **If you don't know this:** You'll linearly add successive percentages. On a "price increased by 20% then decreased by 15%" question, you'll say net = +5% instead of the correct +2%.

### EXECUTABLE CHECKLIST
- [ ] NEVER add successive percentages — always multiply factors
- [ ] For two changes: use a + b + ab/100
- [ ] Remember: +x% then −x% always gives −x²/100 (net loss)
- [ ] For equal successive increases of r% for n times: (1 + r/100)ⁿ

---

## PILLAR 4: REVERSE PERCENTAGE (WORKING BACKWARD)

### WHY do I need this pillar?
CAT frequently gives the FINAL value and asks for the original. If you apply the percentage forward instead of backward, you fail.

### WHAT is it

**Level 0:** If the final value is known after a% change, the original is:
```
Original = Final / (1 + a/100)    [for increase]
Original = Final / (1 − a/100)    [for decrease]
```

**Level 1 — The Framework:**

| Given | Find | Formula |
|-------|------|---------|
| Original + x% increase = Final | Original | Final / (1 + x/100) |
| Original − x% decrease = Final | Original | Final / (1 − x/100) |
| Original + x% = Final | x% | [(Final − Original)/Original] × 100 |

### HOW — The "Denominator" Speed Method

**Instead of dividing, convert to fractions:**

"After a 20% increase, the value is 600. Find original."
- 20% increase → MF = 6/5
- Original × 6/5 = 600
- Original = 600 × 5/6 = 500 ✓

"After 25% discount, price is ₹450. Find original."
- 25% decrease → MF = 3/4
- Original × 3/4 = 450
- Original = 450 × 4/3 = 600 ✓

### COMMON CAT PATTERN: "What is the original price?"
```
Successive changes: +a% then −b% then the result is X.
Original = X / [(1 + a/100)(1 − b/100)]
```

### FAILURE MODE
> **Classic error:** "Price increased by 20% to become 600. What was original?" 
> Wrong: 600 − 20% of 600 = 600 − 120 = 480 ✗
> Right: 600 / 1.2 = 500 ✓
> The base for the 20% was the ORIGINAL, not the final value.

### EXECUTABLE CHECKLIST
- [ ] When working backward, DIVIDE by the multiplying factor
- [ ] Convert to fractions for speed (avoid decimal division)
- [ ] Never take percentage of the final value when finding the original

---

## PILLAR 5: SPEED ARITHMETIC FOR PERCENTAGES

### WHY do I need this pillar?
Without speed arithmetic, even if you know the concept, you won't finish in 60 seconds.

### The "10% Anchor" Method
Calculate any percentage by breaking it into known chunks:

**Find 37% of 840:**
```
10% of 840 = 84
30% = 84 × 3 = 252
5% = 84/2 = 42
2% = 84/5 = 16.8
37% = 252 + 42 + 16.8 = 310.8
```

**Speed Decompositions:**
| Target % | Decomposition |
|----------|--------------|
| 15% | 10% + 5% |
| 17.5% | 20% − 2.5% |
| 22% | 20% + 2% |
| 33% | 1/3 |
| 37.5% | 3/8 |
| 62.5% | 5/8 |
| 87.5% | 7/8 |

### The "Fraction First" Method
Whenever possible, convert to fraction BEFORE calculating:
- 12.5% of 480 = (1/8) × 480 = 60 (instant!)
- 66.67% of 270 = (2/3) × 270 = 180 (instant!)

### Percentage of Percentage (Nested)
"What is 20% of 30% of 500?"
```
= 0.2 × 0.3 × 500 = 0.06 × 500 = 30
Shortcut: Multiply the percentages first: 20% × 30% = 6% of 500 = 30
```

### EXECUTABLE CHECKLIST
- [ ] Always try fraction conversion first
- [ ] Use 10% anchor for odd percentages
- [ ] For "% of % of X" → multiply the percentages first

---

## PILLAR 6: PATTERN RECOGNITION — CAT QUESTION TYPES

### Decision Tree for Percentage Questions

```
PERCENTAGE QUESTION
├── Is it a direct "find x% of Y"?
│   └── Use fraction method or 10% anchor
├── Is it "A is x% more/less than B"?
│   ├── Forward: Multiply by MF
│   └── Backward (find base): Divide by MF
├── Does it involve successive changes?
│   └── Use Net = a + b + ab/100
├── Is it a "reverse percentage" (given final, find original)?
│   └── Divide by the multiplying factor
├── Is it a "percentage change" question?
│   └── % change = [(New − Old)/Old] × 100
└── Is it a multi-step word problem?
    └── Identify base at each step → chain MFs
```

### CAT Variant Patterns

**Variant 1 — Population/Compound Growth:**
"Population increases by 10% each year. After 3 years?"
→ P × (1.1)³

**Variant 2 — Price × Quantity = Revenue:**
"Price ↑20%, Quantity ↓10%. Revenue change?"
→ Net = 20 + (−10) + (20)(−10)/100 = 10 − 2 = +8%

**Variant 3 — The "Student Marks" Problem:**
"A student scores 40% and fails by 30 marks. Another scores 60% and gets 50 marks more than passing."
→ 60% − 40% = 20% of total = 30 + 50 = 80
→ Total = 400, Pass marks = 400 × 0.4 + 30 = 190

**Variant 4 — Election/Voting Problems:**
"In an election, candidate A gets 60% of votes and wins by 800 votes."
→ A gets 60%, B gets 40%. Difference = 20% of total = 800. Total = 4000.

### 60-SECOND FRAMEWORK

```
Step 1: Read → Identify the TYPE (direct/reverse/successive/word)    [5 sec]
Step 2: Identify the BASE                                             [5 sec]
Step 3: Convert to fraction or multiplying factor                     [5 sec]
Step 4: Calculate using speed arithmetic                              [30 sec]
Step 5: Verify the base hasn't shifted                                [10 sec]
Step 6: Mark answer                                                    [5 sec]
```

---

## BRIDGE TO NEXT TOPIC

Percentages flow directly into **Profit & Loss** — which is simply percentages applied to Cost Price and Selling Price. Every P&L formula is a percentage formula with renamed variables:
- Profit% = [(SP − CP)/CP] × 100 — this is just % change with CP as base
- Discount% = [(MP − SP)/MP] × 100 — % change with MP as base

**→ Proceed to: [02_Profit_and_Loss.md](./02_Profit_and_Loss.md)**
