# Logic-Based DI — CAT 2026 Mastery Guide

> **CAT Frequency:** ⭐⭐⭐ Highest (14.04%) | **Priority:** MUST-DO

---

## WHAT IS LOGIC-BASED DI?

DI sets where you need **logical deduction** in addition to (or instead of) calculations. Data may be incomplete, and you must infer missing values using constraints.

---

## THE SOLVING FRAMEWORK

### Step-by-Step:
```
1. READ the data and constraints carefully
2. IDENTIFY what's directly given vs what must be deduced
3. START with the most constrained variable (fewest possibilities)
4. USE elimination and constraint propagation
5. FILL the table progressively
6. VERIFY all constraints are satisfied
```

---

## COMMON PATTERNS

### Pattern 1: Ranking with Partial Information
"A > B, C > D, B > E, D > A" → Build a directed graph → Find the total order.

### Pattern 2: Binary Matrix (Yes/No Grid)
"Among 5 products in 4 stores..." → Build a 5×4 grid, fill Yes/No using constraints.

### Pattern 3: Optimization in Data
"Which combination gives maximum profit?" → Test feasible combinations only.

### Pattern 4: Data with Conditions
"Revenue = Price × Quantity. If price increased by 10% and quantity decreased by..."
→ Combine DI data extraction with arithmetic reasoning.

---

## SPEED TECHNIQUE: THE "LOW-HANGING FRUIT" STRATEGY

1. Scan ALL 4-5 questions in the set
2. Identify which questions can be answered with MINIMAL deduction
3. Solve those FIRST
4. Use answers from easy questions to help solve harder ones
5. If a question requires completing the ENTIRE grid and you're stuck → skip and return

---

**This completes Data Interpretation. → Proceed to Logical Reasoning.**
