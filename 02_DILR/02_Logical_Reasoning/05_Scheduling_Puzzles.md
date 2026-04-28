# Scheduling Puzzles — CAT 2026 Mastery Guide

> **CAT Frequency:** 7.89% of LR | **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
SCHEDULING MASTERY = f(
  TIME-SLOT FRAMEWORK          ×
  CONSTRAINT TYPES             ×
  SEQUENTIAL DEPENDENCY        ×
  RESOURCE ALLOCATION          ×
  CONFLICT RESOLUTION
)
```

---

## PILLAR 1: FRAMEWORK

### The Grid:
```
         | Slot 1 | Slot 2 | Slot 3 | Slot 4 |
---------|--------|--------|--------|--------|
Day 1    |        |        |        |        |
Day 2    |        |        |        |        |
Day 3    |        |        |        |        |
```

### Constraint Types:
| Type | Example |
|------|---------|
| **Ordering** | "A must happen before B" |
| **Gap** | "At least 2 slots between A and B" |
| **Same-day** | "A and B on the same day" |
| **Different-day** | "A and B on different days" |
| **Fixed** | "A is on Day 2, Slot 1" |
| **Capacity** | "Each day has at most 3 events" |
| **Dependency** | "B can only happen after A is done" |

---

## PILLAR 2: SOLVING METHOD

### The Process:
```
1. Build the time-slot grid
2. Place fixed events first
3. Apply ordering constraints (create dependency chain)
4. Place events with most constraints
5. Fill remaining by elimination
6. Verify all constraints
```

### Dependency Chain:
"A before B, B before C, D after A but before E"
```
A → B → C
A → D → E
```
Draw the dependency DAG (Directed Acyclic Graph). The topological order constrains scheduling.

---

## PILLAR 3: COMMON PATTERNS

### Pattern 1: Shift Scheduling
"3 shifts per day, 5 workers, each works exactly 4 shifts over 3 days"
→ Total shifts = 3 × 3 = 9. Total worker-shifts = 5 × 4 = 20. Possible? Need slots × capacity.

### Pattern 2: Meeting Scheduling
"6 meetings, some must be consecutive, some have fixed times"
→ Place fixed first, then consecutive blocks, then flexible ones.

### Pattern 3: Project Task Ordering
"Tasks with prerequisites" → Topological sort → Find earliest/latest start times.

---

## EXECUTABLE CHECKLIST
- [ ] Draw the day × slot grid
- [ ] Build dependency chain/DAG from ordering constraints
- [ ] Fixed events → fill immediately
- [ ] Process from most-to-least constrained
- [ ] Check capacity limits at each step

---

**→ Proceed to: [06_Distribution_Puzzles.md](./06_Distribution_Puzzles.md)**
