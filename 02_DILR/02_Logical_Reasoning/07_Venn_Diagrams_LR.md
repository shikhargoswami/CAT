# Venn Diagrams (LR) — CAT 2026 Mastery Guide

> **CAT Frequency:** 8.77% of LR (2nd highest!) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
VENN DIAGRAM (LR) MASTERY = f(
  REGION IDENTIFICATION        ×
  INCLUSION-EXCLUSION          ×
  MAX-MIN ANALYSIS             ×
  CONSTRAINT FILLING           ×
  INTERPRETATION PRECISION
)
```

---

## PILLAR 1: THE 7-REGION MODEL (3 SETS)

### Level 0: Label All Regions
For sets A, B, C, define:
```
a = only A
b = only B
c = only C
d = only A∩B (not C)
e = only B∩C (not A)
f = only A∩C (not B)
g = A∩B∩C (all three)
n = none of the three
```

### Key Equations:
```
|A| = a + d + f + g
|B| = b + d + e + g
|C| = c + e + f + g
|A∩B| = d + g
|B∩C| = e + g
|A∩C| = f + g
|A∩B∩C| = g
Total = a + b + c + d + e + f + g + n
```

---

## PILLAR 2: SOLVING LR VENN SETS

### The "Inside-Out" Method:
```
Step 1: Start with the innermost region (g = A∩B∩C)
Step 2: Compute pairwise-only regions: d = |A∩B| − g
Step 3: Compute single-only regions: a = |A| − d − f − g
Step 4: Compute none: n = Total − (a+b+c+d+e+f+g)
```

### The "Outside-In" Method (when given "only" values):
Fill a, b, c first → then overlaps → then total.

---

## PILLAR 3: MAX-MIN PROBLEMS

### "Maximum number who have exactly two of three"
= Maximize (d + e + f). Constrained by set sizes and total.

### "Minimum who have at least one"
= Total − maximum(none). To maximize "none," minimize union.

### "At least how many have all three"
Use: g ≥ |A| + |B| + |C| − 2×Total + 2×none (derived from inclusion-exclusion).

---

## PILLAR 4: CAT-SPECIFIC PATTERNS

### Pattern 1: Survey Data
"Of 200 people, 120 read newspaper A, 100 read B, 80 read C..."
→ Standard Venn with total constraint.

### Pattern 2: "Exactly k categories"
- Exactly 1 = a + b + c
- Exactly 2 = d + e + f
- Exactly 3 = g
- At least 1 = a + b + c + d + e + f + g
- At least 2 = d + e + f + g

### Pattern 3: With "None" and "All"
Given "none" and "all three" → compute the 5 remaining regions using equations.

---

## EXECUTABLE CHECKLIST
- [ ] Draw the 3-circle Venn diagram and label ALL 8 regions (including "none")
- [ ] Start from the CENTER (g) and work outward
- [ ] Write equations: |A| = a + d + f + g, etc.
- [ ] Solve the system of equations
- [ ] Verify: sum of all 8 regions = Total

---

**→ Proceed to: [08_Quant_Based_Reasoning.md](./08_Quant_Based_Reasoning.md)**
