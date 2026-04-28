# Linear Arrangement — CAT 2026 Mastery Guide

> **CAT Frequency:** High | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
LINEAR ARRANGEMENT MASTERY = f(
  POSITION FRAMEWORK           ×
  CONSTRAINT PROCESSING        ×
  CASE ANALYSIS                ×
  ELIMINATION SPEED            ×
  VISUALIZATION
)
```

---

## PILLAR 1: THE POSITION FRAMEWORK

### WHY?
Every linear arrangement question reduces to placing entities in fixed positions. Without a systematic position framework, you'll drown in possibilities.

### WHAT — Atomic Truth

**Level 0:**
> n entities in a row have n! possible arrangements. Constraints reduce this.
> Positions are numbered 1 to n (left to right or top to bottom).

**Level 1 — The Grid Setup:**
Always draw this FIRST:
```
Position:  1    2    3    4    5    6    7
Entity:   ___  ___  ___  ___  ___  ___  ___
```

### Level 2 — Types of Constraints:

| Constraint Type | Example | How to Use |
|----------------|---------|-----------|
| **Fixed Position** | "A sits at position 3" | Fill immediately |
| **Relative Position** | "A is to the left of B" | A's position < B's position |
| **Adjacent** | "A and B sit next to each other" | Treat as a BLOCK (AB or BA) |
| **Not Adjacent** | "A and B don't sit together" | Total − Adjacent cases |
| **Gap Constraint** | "Exactly 2 people between A and B" | |pos(A) − pos(B)| = 3 |
| **Extreme Position** | "A sits at an end" | Position 1 or n |
| **Ordering** | "A, B, C in that order (not necessarily adjacent)" | pos(A) < pos(B) < pos(C) |

---

## PILLAR 2: THE SOLVING METHOD

### The "Most Constrained First" (MCF) Strategy:
```
Step 1: Read ALL clues before placing anything           [30 sec]
Step 2: Identify the MOST constrained entity             [10 sec]
        (entity with most restrictions or fixed position)
Step 3: Place that entity first                          [5 sec]
Step 4: Use constraints to place related entities        [30 sec]
Step 5: Fill remaining using elimination                 [20 sec]
Step 6: If multiple arrangements possible, list cases    [varies]
```

### WHY "Most Constrained First"?
If A must be at position 1 or 7 (2 choices) and B can be anywhere (7 choices), start with A. This eliminates more possibilities faster.

---

## PILLAR 3: CASE ANALYSIS

### WHEN to Split into Cases:
When a constraint gives 2-3 possibilities and you can't narrow further.

### HOW:
```
Case 1: A is at position 1
  → Apply remaining constraints
  → If contradiction → eliminate case
  → If valid → continue

Case 2: A is at position 7
  → Apply remaining constraints
  → ...
```

### The Golden Rule:
**A good case split reduces possibilities by 50%+.** A bad split just doubles your work.

---

## PILLAR 4: COMMON CAT PATTERNS

### Pattern 1: Row of Seats (Single Row)
- Face same direction → straightforward left/right
- Face opposite direction → "left of" becomes relative to person's facing

### Pattern 2: Two-Row Arrangement
```
Row 1 (North-facing): ___ ___ ___ ___
Row 2 (South-facing): ___ ___ ___ ___
```
People in Row 1 face people in Row 2. "Opposite to" = same column.

### Pattern 3: Ranking/Ordering
"A scored more than B but less than C" → C > A > B
Build a chain of inequalities.

---

## PILLAR 5: SPEED TECHNIQUES

### Technique 1 — Block Method:
If A and B must be adjacent, treat [AB] as a single entity.
n entities with one block → (n-1)! × 2 (internal arrangement of block)

### Technique 2 — Complementary Counting:
"A and B NOT together" = Total arrangements − (A and B together)

### Technique 3 — "Definite vs Possible":
CAT asks:
- "Which MUST be true?" → True in ALL valid arrangements
- "Which CAN be true?" → True in at least ONE valid arrangement
- "Which CANNOT be true?" → True in NONE

**For "MUST be true":** Check across all cases. If true in every case → definite.
**For "CAN be true":** If true in even one case → possible.

---

## EXECUTABLE CHECKLIST
- [ ] Draw the position grid immediately
- [ ] List all constraints before solving
- [ ] Start with fixed positions and most constrained entities
- [ ] Split into cases only when necessary
- [ ] Track "definite" vs "possible" conclusions
- [ ] Cross-verify final arrangement against ALL clues

---

## FAILURE MODE
> **If you don't follow MCF:** You'll place an unconstrained entity first, get 5 possible positions, branch into 5 cases, and run out of time.
> **If you don't verify:** One missed constraint = wrong arrangement = 4-5 questions wrong (−3 each for MCQ).

---

**→ Proceed to: [02_Circular_Arrangement.md](./02_Circular_Arrangement.md)**
