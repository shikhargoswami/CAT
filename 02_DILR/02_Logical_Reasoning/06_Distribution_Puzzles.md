# Distribution Puzzles — CAT 2026 Mastery Guide

> **CAT Frequency:** 7.02% of LR | **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
DISTRIBUTION MASTERY = f(
  GROUP ASSIGNMENT LOGIC       ×
  CONSTRAINT SATISFACTION      ×
  NUMERICAL DISTRIBUTION       ×
  ITEM ALLOCATION
)
```

---

## PILLAR 1: TYPES OF DISTRIBUTION

### Type 1: People → Groups
"8 people divided into 2 teams of 4 each, with constraints."

### Type 2: Items → People
"5 items distributed among 3 people such that each gets at least 1."

### Type 3: Properties → Entities
"Each of 6 students has exactly 2 of 4 hobbies."

---

## PILLAR 2: SOLVING FRAMEWORK

### The Binary Grid:
```
         | Group A | Group B | Group C |
---------|---------|---------|---------|
Person 1 |   ?     |   ?     |   ?     |
Person 2 |   ?     |   ?     |   ?     |
...
```
Each row has exactly ONE ✓ (each person in exactly one group).
Each column has a fixed count (group size).

### Numerical Distribution:
"Total = 20 distributed among 4 people, each gets at least 2, at most 8."
```
Constraints: x₁ + x₂ + x₃ + x₄ = 20, 2 ≤ xᵢ ≤ 8
After minimum allocation: Remaining = 20 − 4×2 = 12 to distribute with max 6 extra each.
```

---

## PILLAR 3: COMMON PATTERNS

### Pattern 1: "Exactly One Common"
"Any two groups share exactly one member" → Pigeonhole + constraint.

### Pattern 2: "At Least / At Most"
Use complementary counting: "At least 2 in group A" → Total − (0 in A) − (1 in A).

### Pattern 3: "Conditional Distribution"
"If A is in Group 1, then B must be in Group 2."
Contrapositive: "If B is NOT in Group 2, then A is NOT in Group 1."

---

## EXECUTABLE CHECKLIST
- [ ] Identify: What's being distributed? Into how many groups/recipients?
- [ ] Set up binary grid or allocation table
- [ ] Note size constraints (min/max per group)
- [ ] Place fixed/most-constrained assignments first
- [ ] Propagate constraints → eliminate → verify

---

**→ Proceed to: [07_Venn_Diagrams_LR.md](./07_Venn_Diagrams_LR.md)**
