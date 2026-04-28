# Puzzles & Constraints — CAT 2026 Mastery Guide

> **CAT Frequency:** ⭐⭐⭐ High | **Priority:** ⭐⭐⭐
> **This is the HEART of LR** — most CAT LR sets are constraint-based puzzles.

---

## THE MASTER EQUATION

```
PUZZLE MASTERY = f(
  CONSTRAINT CLASSIFICATION    ×
  GRID/TABLE CONSTRUCTION      ×
  CONSTRAINT PROPAGATION       ×
  CASE MANAGEMENT              ×
  VERIFICATION DISCIPLINE
)
```

---

## PILLAR 1: CONSTRAINT CLASSIFICATION

### Types of Constraints:

| Type | Example | Power |
|------|---------|-------|
| **Absolute/Direct** | "A is in Group 1" | HIGH — fill immediately |
| **Conditional** | "If A is in Group 1, then B is in Group 2" | MEDIUM — triggers chain |
| **Negative** | "A is NOT in Group 1" | LOW alone, HIGH when combined |
| **Relational** | "A and B are in the same group" | MEDIUM — creates links |
| **Quantitative** | "Exactly 3 people are in Group 1" | HIGH — limits possibilities |
| **Ordinal** | "A joined before B" | MEDIUM — creates ordering |

### Processing Order:
```
1. Absolute constraints (fill known values)
2. Quantitative constraints (set limits on each category)
3. Relational constraints (link entities)
4. Conditional constraints (chain implications)
5. Negative constraints (eliminate possibilities)
```

---

## PILLAR 2: GRID CONSTRUCTION

### The Universal Grid:
For any puzzle with n entities and k attributes:
```
         | Attribute 1 | Attribute 2 | Attribute 3 | ...
---------|-------------|-------------|-------------|----
Entity A |             |             |             |
Entity B |             |             |             |
Entity C |             |             |             |
...      |             |             |             |
```

### Grid Filling Strategy:
- **✓** = confirmed (entity has this attribute)
- **✗** = eliminated (entity doesn't have this attribute)
- **?** = unknown

### The Cross-Elimination Rule:
In a one-to-one mapping puzzle, if Entity A has Attribute X:
- Mark ✓ for (A, X)
- Mark ✗ for ALL other entities in column X
- Mark ✗ for ALL other attributes in row A

---

## PILLAR 3: CONSTRAINT PROPAGATION

### The Chain Reaction:
Each confirmed or eliminated value can trigger new deductions.

```
Constraint: "A is a Doctor"
→ A is NOT an Engineer, Lawyer, Teacher
→ If only 1 Doctor position exists → no one else is a Doctor
→ This may leave only 1 possibility for B → fill B
→ Repeat until no more deductions possible
```

### The "Only Option" Rule:
If after elimination, only ONE possibility remains for a cell → it MUST be that value.

### Forward Chaining (Conditional):
"If A → X, then B → Y"
Contrapositive: "If NOT Y → NOT B, then NOT X → NOT A"

**Always derive the contrapositive.** It gives you a second usable constraint for free.

---

## PILLAR 4: CASE MANAGEMENT

### When to Branch:
When constraint propagation stalls (no more certain deductions), pick the cell with FEWEST possibilities and branch.

### Case Tracking:
```
Case 1: A = Doctor
  Propagate → B = Engineer → C = ? 
  Sub-case 1a: C = Lawyer → ...
  Sub-case 1b: C = Teacher → ...

Case 2: A = Engineer
  Propagate → contradiction! → ELIMINATE Case 2
```

### Case Elimination Speed:
Look for CONTRADICTIONS early. The sooner you eliminate a case, the less work you do.

Common contradictions:
- Two entities assigned the same unique attribute
- A constraint is violated
- No valid assignment left for an entity

---

## PILLAR 5: CAT PUZZLE ARCHETYPES

### Archetype 1: Assignment Puzzle
"5 people, 5 professions, 5 cities" → One-to-one grid mapping.

### Archetype 2: Grouping Puzzle
"8 people divided into 3 teams" → Group assignment with size constraints.

### Archetype 3: Scheduling Puzzle
"6 events across 3 days, 2 slots each" → Time-slot assignment.

### Archetype 4: Ordering Puzzle
"Rank 7 items from highest to lowest" → Chain of inequalities.

### Archetype 5: Selection Puzzle
"Select 4 from 8 with constraints" → In/Out binary assignment.

---

## 60-SECOND-PER-QUESTION FRAMEWORK

### For the SET (not per question):
```
Step 1: Read ALL information TWICE                        [45 sec]
Step 2: Draw the grid/table                               [15 sec]
Step 3: Fill absolute constraints                          [15 sec]
Step 4: Propagate (chain elimination)                      [90 sec]
Step 5: Case analysis if needed                            [60 sec]
Step 6: Answer questions from completed grid               [30 sec each]
```

**Total set time budget: 8-12 minutes for 4-5 questions**

---

## EXECUTABLE CHECKLIST
- [ ] Read ALL clues before writing anything
- [ ] Draw the grid with all entities and attributes
- [ ] Process constraints in order: absolute → quantitative → relational → conditional → negative
- [ ] After each deduction, check if new deductions are triggered
- [ ] Branch into cases only when propagation stalls
- [ ] Eliminate cases at the EARLIEST sign of contradiction
- [ ] VERIFY final solution against ALL original constraints

---

**→ Proceed to: [04_Games_and_Tournaments.md](./04_Games_and_Tournaments.md)**
