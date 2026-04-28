# Quant-Based Reasoning — CAT 2026 Mastery Guide

> **CAT Frequency:** 11.40% of LR (HIGHEST!) | **Priority:** ⭐⭐⭐ MUST-DO

---

## THE MASTER EQUATION

```
QUANT-REASONING MASTERY = f(
  ALGEBRAIC MODELING            ×
  OPTIMIZATION UNDER CONSTRAINTS ×
  NUMERICAL DEDUCTION           ×
  HYBRID DI-LR THINKING
)
```

---

## WHAT IS QUANT-BASED REASONING?

LR sets that require **significant mathematical computation** alongside logical deduction. These are hybrid DI-LR sets — the most challenging and highest-weighted type.

---

## PILLAR 1: COMMON TYPES

### Type 1: Cost/Revenue Optimization
"A company produces 3 products with different costs and selling prices. Given production constraints, maximize profit."
→ Set up: Revenue = Σ(price × quantity), Cost = Σ(cost × quantity)
→ Profit = Revenue − Cost, subject to constraints.

### Type 2: Resource Allocation
"A factory has 3 machines with different capacities. Each product requires specific machine hours..."
→ Linear programming-style constraints (solve by enumeration, not simplex).

### Type 3: Score/Rating Calculations
"5 judges give ratings 1-10. Remove highest and lowest. Average the rest."
→ Compute averages, ranks, differences — all with constraints.

### Type 4: Distance/Route Problems
"4 cities connected by roads. Distances given. Find shortest route visiting all."
→ Small-scale optimization: enumerate feasible routes.

---

## PILLAR 2: SOLVING FRAMEWORK

```
Step 1: Identify all variables and what's being optimized  [15 sec]
Step 2: Write constraint equations                          [30 sec]
Step 3: Fix known values, express unknowns                  [30 sec]
Step 4: Enumerate feasible solutions (small scale)          [60 sec]
     OR solve algebraically (if equations are clean)
Step 5: Apply optimization criterion                        [30 sec]
Step 6: Answer questions                                    [varies]
```

---

## PILLAR 3: SPEED TECHNIQUES

### Technique 1: Bound First, Compute Later
Before solving exactly, establish upper/lower bounds:
"Maximum possible revenue? At MOST, sell everything at highest price."
"Minimum possible cost? At LEAST, buy everything at lowest price."
→ If bounds match an option → answer without full calculation.

### Technique 2: Sensitivity Analysis
"What happens if one constraint changes?"
→ Check which constraints are BINDING (tight) vs slack.
→ Only binding constraints affect the optimal solution.

### Technique 3: Extreme Cases
Test boundary conditions: "What if we produce ONLY product A?" "What if production = 0 for C?"
Optimal solutions often lie at vertices (corner points) of the feasible region.

---

## EXECUTABLE CHECKLIST
- [ ] Model the problem: variables, constraints, objective
- [ ] Fill direct data, derive relationships
- [ ] For small problems (n ≤ 5): enumerate all possibilities
- [ ] For optimization: check corner points first
- [ ] Verify solution satisfies ALL constraints

---

**→ Proceed to: [09_Blood_Relations_Syllogisms_Others.md](./09_Blood_Relations_Syllogisms_Others.md)**
