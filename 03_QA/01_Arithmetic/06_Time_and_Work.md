# Time & Work — CAT 2026 Mastery Guide

> **CAT Weightage:** 15 questions in last 5 years | **Priority:** ⭐⭐⭐
> **Mathematically identical to TSD** — Rate × Time = Work (like Speed × Time = Distance)

---

## THE MASTER EQUATION

```
TIME & WORK MASTERY = f(
  RATE (EFFICIENCY) CONCEPT    ×
  LCM METHOD                   ×
  COMBINED WORK                ×
  PIPES & CISTERNS             ×
  WORK EQUIVALENCE             ×
  ALTERNATE/PARTIAL WORK
)
```

---

## PILLAR 1: THE RATE CONCEPT

### Level 0 — Atomic Truth:
```
Rate × Time = Work
If A completes a job in n days, A's rate = 1/n per day (or W/n if total work = W)
```

### The LCM Method (FASTEST approach for CAT)

**Instead of working with fractions, assume Total Work = LCM of all given times.**

**Example:** A does a job in 12 days, B in 18 days.
```
Total Work = LCM(12, 18) = 36 units
A's rate = 36/12 = 3 units/day
B's rate = 36/18 = 2 units/day
Together = 5 units/day
Time together = 36/5 = 7.2 days
```

**Why LCM?** It eliminates fractions entirely. All calculations become integer arithmetic.

---

## PILLAR 2: COMBINED WORK

### The Formula:
```
1/T_combined = 1/T_A + 1/T_B + 1/T_C + ...
```

### With LCM Method:
```
Combined rate = Rate_A + Rate_B + Rate_C + ...
Time = Total Work / Combined Rate
```

### "A and B together, then one leaves" Pattern:

**Example:** A and B together take 12 days. A alone takes 20 days. After working together for 8 days, B leaves. How many more days for A?
```
Total Work = LCM(12, 20) = 60
Combined rate = 60/12 = 5/day
A's rate = 60/20 = 3/day → B's rate = 5 − 3 = 2/day

Work done in 8 days together = 8 × 5 = 40
Remaining = 60 − 40 = 20
Time for A alone = 20/3 = 6.67 days
```

---

## PILLAR 3: PIPES & CISTERNS

### The Framework:
- **Inlet pipe** fills → POSITIVE rate
- **Outlet pipe** drains → NEGATIVE rate
- **Net rate** = Sum of all rates (with signs)

```
Net filling rate = Σ(inlet rates) − Σ(outlet rates)
```

**Example:** Pipe A fills in 10 hrs, B fills in 15 hrs, C empties in 30 hrs.
```
Work = LCM(10,15,30) = 30 units
A = +3, B = +2, C = −1
Net = 3 + 2 − 1 = 4 units/hr
Time = 30/4 = 7.5 hours
```

---

## PILLAR 4: WORK EQUIVALENCE (MDH FORMULA)

### The Formula:
```
M₁ × D₁ × H₁ × E₁ / W₁ = M₂ × D₂ × H₂ × E₂ / W₂
```
Where M = men, D = days, H = hours/day, E = efficiency, W = work

**This is the universal formula for "comparison of work" problems.**

**Example:** 10 men finish a job in 12 days working 8 hrs/day. How many days for 15 men working 10 hrs/day?
```
10 × 12 × 8 = 15 × D₂ × 10
D₂ = (10 × 12 × 8) / (15 × 10) = 960/150 = 6.4 days
```

---

## PILLAR 5: ALTERNATE WORK & SPECIAL PATTERNS

### Pattern 1: A and B work on alternate days
```
Work done in 2-day cycle = Rate_A + Rate_B
Number of complete cycles = Total Work ÷ (Rate_A + Rate_B)
Handle remainder separately
```

### Pattern 2: Efficiency ratio given
"A is twice as efficient as B" → Rate_A = 2 × Rate_B
If B takes 20 days, A takes 10 days.

### Pattern 3: Wages proportional to work
```
Wage_A / Wage_B = Work_A / Work_B = Rate_A × Time_A / Rate_B × Time_B
```

---

## 60-SECOND FRAMEWORK

```
Step 1: Identify all workers/pipes and their individual times   [5 sec]
Step 2: Total Work = LCM of all times                           [10 sec]
Step 3: Calculate individual rates (integers!)                   [10 sec]
Step 4: Apply the specific pattern (combined/alternate/leaving)  [25 sec]
Step 5: Time = Remaining Work / Net Rate                         [10 sec]
```

### EXECUTABLE CHECKLIST
- [ ] ALWAYS use LCM method (never work with fractions 1/n)
- [ ] Pipes emptying → NEGATIVE rate
- [ ] "Alternate days" → find 2-day cycle output first
- [ ] MDH formula for comparison problems

---

## BRIDGE
Time & Work connects to **Mixtures & Alligation** — both involve combining rates/quantities.

**→ Proceed to: [07_Mixture_and_Alligation.md](./07_Mixture_and_Alligation.md)**
