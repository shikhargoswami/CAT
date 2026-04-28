# Circular Arrangement — CAT 2026 Mastery Guide

> **CAT Frequency:** ⭐⭐⭐ High | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
CIRCULAR ARRANGEMENT MASTERY = f(
  CIRCULAR POSITION LOGIC      ×
  FIXING ONE ENTITY            ×
  DIRECTION CLARITY (CW/CCW)   ×
  FACING IN/OUT                ×
  CONSTRAINT PROPAGATION
)
```

---

## PILLAR 1: CIRCULAR VS LINEAR

### The Key Difference:
In a circle, there's no "first" or "last" position. Only RELATIVE positions matter.

**Total arrangements of n people in a circle = (n-1)!** (fix one person, arrange rest)

### The "Fix One" Technique:
1. Fix one person at a position (say, top of circle)
2. Define positions relative to that person
3. Now it becomes a linear arrangement problem

```
        [Fixed: A]
       /          \
    [  ]          [  ]
    |                |
    [  ]          [  ]
       \          /
        [  ]
```

---

## PILLAR 2: DIRECTION AND FACING

### Critical Terminology:

**"Immediate left" / "Immediate right":**
Depends on whether person is facing the CENTER or facing OUTSIDE.

| Facing | Immediate Right | Immediate Left |
|--------|----------------|----------------|
| Facing center | Clockwise neighbor | Counter-clockwise neighbor |
| Facing outside | Counter-clockwise neighbor | Clockwise neighbor |

### The Rule:
```
Facing center: Right = Clockwise
Facing outside: Right = Counter-clockwise (REVERSED!)
```

**TRAP:** If some people face center and others face outside, "left" and "right" mean DIFFERENT things for different people.

---

## PILLAR 3: SOLVING FRAMEWORK

### Step-by-Step:
```
Step 1: Draw the circle with correct number of positions  [10 sec]
Step 2: Fix one person (choose the most constrained one)  [5 sec]
Step 3: Mark CW and CCW directions clearly                [5 sec]
Step 4: Process constraints in order of restrictiveness   [60 sec]
Step 5: If facing info given → note who faces in/out      [15 sec]
Step 6: For "who sits opposite" → count n/2 positions away [varies]
```

### "Opposite" in a Circle:
In a circle of n people, person at position i is opposite to person at position (i + n/2).
This only works if n is even.

---

## PILLAR 4: COMMON VARIATIONS

### Variation 1: Rectangular Table
```
    ___  ___  ___
   |              |
   ___          ___
   |              |
    ___  ___  ___
```
People on longer sides and shorter sides face each other.
"Opposite" = directly across the table.

### Variation 2: Mixed Facing (Some center, some outside)
Draw arrows showing facing direction for each position. Apply left/right rules per person.

### Variation 3: Couples / Pairs
"Each couple sits together" → Treat each couple as a BLOCK.
n couples in a circle → (n-1)! × 2ⁿ arrangements.

---

## PILLAR 5: CAT SPEED TECHNIQUES

### The "Anchor and Branch" Method:
1. **Anchor:** Fix the most constrained person
2. **Branch:** From the anchor, place persons directly related to the anchor
3. **Extend:** Continue outward from placed persons
4. **Fill:** Remaining persons by elimination

### "Definite" Questions Speed:
For "Who sits to the immediate right of A?" — if the answer is the same in ALL valid cases → definite. If it varies → "Cannot be determined."

---

## EXECUTABLE CHECKLIST
- [ ] Always draw the circle with numbered seats
- [ ] Fix ONE person first (preferably the most constrained)
- [ ] Clearly mark CW/CCW and facing direction
- [ ] "Right" for center-facing = CW; for outside-facing = CCW
- [ ] "Opposite" = n/2 positions away (even n only)
- [ ] Verify ALL constraints before answering

---

**→ Proceed to: [03_Puzzles_and_Constraints.md](./03_Puzzles_and_Constraints.md)**
