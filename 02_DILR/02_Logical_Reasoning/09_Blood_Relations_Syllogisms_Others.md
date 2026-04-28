# Blood Relations, Syllogisms & Other LR Topics — CAT 2026 Mastery Guide

> **CAT Frequency:** Low individually, but appear occasionally | **Priority:** ⭐

---

## 1. BLOOD RELATIONS

### The Framework:
Build a **family tree** from clues.

### Key Relationships:
| Relationship | Meaning |
|-------------|---------|
| Father's/Mother's father | Grandfather |
| Father's/Mother's mother | Grandmother |
| Father's/Mother's brother | Uncle |
| Father's/Mother's sister | Aunt |
| Brother's/Sister's son | Nephew |
| Brother's/Sister's daughter | Niece |
| Son's wife | Daughter-in-law |
| Daughter's husband | Son-in-law |

### Solving Method:
1. Identify all persons mentioned
2. Start with the person whose generation is clearest
3. Draw the family tree top-down (oldest to youngest)
4. Use gender-specific terms to determine male/female
5. "Father of" → one generation up; "Son of" → one generation down

### Coded Blood Relations:
"A + B" means A is father of B, "A − B" means A is mother of B, etc.
→ Decode step by step, building the tree as you go.

---

## 2. SYLLOGISMS

### The Venn Diagram Method:

| Statement | Venn Diagram |
|-----------|-------------|
| All A are B | Circle A completely inside Circle B |
| Some A are B | Circles A and B overlap |
| No A is B | Circles A and B don't overlap |
| Some A are not B | Part of A is outside B |

### Valid Conclusions:
| Premises | Valid Conclusion |
|----------|-----------------|
| All A are B + All B are C | All A are C |
| All A are B + No B is C | No A is C |
| Some A are B + All B are C | Some A are C |
| All A are B + Some B are C | No definite conclusion about A and C |

### The "Possibility" Trap:
"Is it POSSIBLE that All A are C?" ≠ "Is it DEFINITE that All A are C?"
- Possible → Can you draw a valid Venn diagram where it's true?
- Definite → Is it true in ALL valid Venn diagrams?

---

## 3. CODING-DECODING

### Types:
| Type | Method |
|------|--------|
| Letter shifting | Each letter replaced by letter n positions away |
| Reverse order | Word spelled backward then coded |
| Number coding | Letters assigned numbers by position or pattern |
| Condition-based | Different rules for vowels vs consonants |

### Speed: Look for the PATTERN in given examples first, then apply.

---

## 4. DIRECTION SENSE

### The Compass:
```
        N
        |
   W ———+——— E
        |
        S
```

### Rules:
- Right turn from North → East
- Left turn from North → West
- 180° turn → opposite direction
- Track cumulative displacement: Net X (East-West) and Net Y (North-South)
- Final distance = √(X² + Y²)

---

## 5. CLOCKS & CALENDARS

### Clock Angle:
```
Angle between hands = |30H − 5.5M| degrees
```
Where H = hour, M = minutes.

Hands overlap when: 30H = 5.5M → M = 60H/11
→ Hands overlap 11 times in 12 hours (not 12, because 12:00 overlap counts once).

### Calendar:
- Odd days concept: Extra days beyond complete weeks
- Leap year: 2 odd days. Normal year: 1 odd day.
- Leap year rule: Divisible by 4, except centuries not divisible by 400.

---

## 6. INPUT-OUTPUT

### Method:
Track the transformation rule across steps.
Common rules:
- Sorting (ascending/descending) one element at a time
- Swapping specific positions
- Shifting elements by pattern

### Strategy:
Compare Input → Step 1 → Step 2 to identify the rule. Apply to the question.

---

**This completes the Logical Reasoning section. → Proceed to VARC.**
