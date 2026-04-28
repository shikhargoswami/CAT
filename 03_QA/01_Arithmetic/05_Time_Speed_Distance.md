# Time, Speed & Distance — CAT 2026 Mastery Guide

> **CAT Weightage:** 18 questions in last 5 years | **Priority:** ⭐⭐⭐
> **The most versatile Arithmetic topic** — combines ratio, percentage, and algebra.

---

## THE MASTER EQUATION

```
TSD MASTERY = f(
  S = D/T CORE RELATIONSHIP    ×
  RELATIVE SPEED               ×
  AVERAGE SPEED (NOT arithmetic mean!) ×
  PROPORTIONALITY              ×
  BOATS/TRAINS/CIRCULAR TRACKS ×
  MEETING & CATCHING PATTERNS
)
```

---

## PILLAR 1: THE FUNDAMENTAL RELATIONSHIP

### Level 0 — The Atomic Truth:
```
Distance = Speed × Time
    D    =   S   ×   T
```

This gives us three formulas:
```
D = S × T     S = D / T     T = D / S
```

### Level 1 — Unit Conversions (MUST memorize):
```
km/h to m/s:  multiply by 5/18
m/s to km/h:  multiply by 18/5
```

**Derivation:** 1 km/h = 1000m/3600s = 5/18 m/s

### Level 2 — Proportionality (The Power Tool):

| Condition | Relationship |
|-----------|-------------|
| Distance constant | Speed ∝ 1/Time (S₁T₁ = S₂T₂) |
| Time constant | Speed ∝ Distance (D₁/S₁ = D₂/S₂) |
| Speed constant | Distance ∝ Time |

**This eliminates calculation in 40%+ of TSD questions.**

**Example:** If speed increases by 25% (×5/4), time decreases to 4/5 of original (when distance is same).

---

## PILLAR 2: RELATIVE SPEED

### WHY?
Two-body problems (trains meeting, people chasing) are unsolvable without relative speed.

### WHAT
```
Same direction:     Relative Speed = |S₁ − S₂|
Opposite direction: Relative Speed = S₁ + S₂
```

### HOW — The "One-Body Reduction":
Convert a two-body problem into a one-body problem:
- Fix one body (treat as stationary)
- The other moves at relative speed
- Distance = gap between them

**Example:** A and B are 100 km apart, moving toward each other at 40 and 60 km/h.
```
Relative speed = 40 + 60 = 100 km/h (opposite direction)
Time to meet = 100/100 = 1 hour
```

**Example:** A at 60 km/h chases B at 40 km/h, B has 30 km head start.
```
Relative speed = 60 − 40 = 20 km/h
Time to catch = 30/20 = 1.5 hours
```

---

## PILLAR 3: AVERAGE SPEED

### THE CRITICAL TRAP:
> **Average Speed ≠ (S₁ + S₂)/2** unless the TIME spent at each speed is equal.

### The Correct Formulas:

**Case 1: Same DISTANCE at different speeds:**
```
Average Speed = 2S₁S₂ / (S₁ + S₂)    [Harmonic Mean]
```

**Derivation:**
```
Total Distance = 2D
Total Time = D/S₁ + D/S₂ = D(S₁+S₂)/(S₁S₂)
Avg Speed = 2D / [D(S₁+S₂)/(S₁S₂)] = 2S₁S₂/(S₁+S₂)
```

**Case 2: Same TIME at different speeds:**
```
Average Speed = (S₁ + S₂) / 2    [Arithmetic Mean]
```

**Case 3: Three different speeds for equal distances:**
```
Average Speed = 3S₁S₂S₃ / (S₁S₂ + S₂S₃ + S₁S₃)
```

### SPEED TABLE for "Equal Distance" Average:
| S₁ | S₂ | Avg Speed |
|----|-----|-----------|
| 20 | 30 | 24 |
| 30 | 60 | 40 |
| 40 | 60 | 48 |
| 20 | 60 | 30 |
| 30 | 50 | 37.5 |

**Notice:** Average speed is ALWAYS closer to the lower speed (since more time is spent at lower speed).

---

## PILLAR 4: TRAINS

### The Key Insight:
A train has LENGTH. When crossing something, the train must cover its own length too.

| Scenario | Distance Covered |
|----------|-----------------|
| Train crosses a pole/person | Length of train (L) |
| Train crosses a platform | L(train) + L(platform) |
| Train crosses another train (same dir) | L₁ + L₂, speed = S₁ − S₂ |
| Train crosses another train (opp dir) | L₁ + L₂, speed = S₁ + S₂ |
| Train crosses a person walking | L(train), speed = relative speed |

### Master Formula:
```
Time = (Sum of relevant lengths) / (Relative Speed)
```

---

## PILLAR 5: BOATS & STREAMS

### The Framework:
```
Downstream speed = Boat speed + Stream speed = B + S
Upstream speed   = Boat speed − Stream speed = B − S
```

**Derived Formulas:**
```
B = (Downstream + Upstream) / 2
S = (Downstream − Upstream) / 2
```

**Time for round trip (same distance D):**
```
Total Time = D/(B+S) + D/(B−S) = 2BD/(B²−S²)
```

---

## PILLAR 6: CIRCULAR TRACKS & MEETING PROBLEMS

### Two People on a Circular Track (circumference C):

**Same direction:**
```
First meeting time = C / |S₁ − S₂|
They meet at the SAME point again = LCM(C/S₁, C/S₂)
```

**Opposite direction:**
```
First meeting time = C / (S₁ + S₂)
```

**Number of meeting points in one full round of the slower person:**
```
Same direction: (S_fast/S_slow) − 1 distinct points
Opposite direction: (S_fast/S_slow) + 1 distinct points (if ratio is integer)
```

---

## CAT PATTERNS & 60-SECOND FRAMEWORK

### Decision Tree
```
TSD QUESTION
├── Single body, simple D=ST?
│   └── Direct calculation
├── Two bodies?
│   ├── Same direction → Relative speed = difference
│   └── Opposite → Relative speed = sum
├── Average speed?
│   ├── Same distance → Harmonic mean: 2S₁S₂/(S₁+S₂)
│   └── Same time → Arithmetic mean: (S₁+S₂)/2
├── Train problem?
│   └── Add lengths, use relative speed
├── Boat/Stream?
│   └── B+S downstream, B−S upstream
├── Circular track?
│   └── Meeting time = C/relative speed
└── Speed changed midway?
    └── Split journey, use T = D₁/S₁ + D₂/S₂
```

### Speed Tricks

**Trick 1 — Proportionality Shortcut:**
"If A takes 20% more time than B for same distance, B is what % faster?"
→ Time ratio = 6:5, Speed ratio = 5:6. B is 1/5 = 20% faster? NO!
→ A is slower. B is faster by (6−5)/5 = 1/5 = 20% faster than A. But A is 1/6 = 16.67% slower than B.

**Trick 2 — "Fraction of journey" method:**
"After covering 2/3 of the distance, speed is halved. Time increase?"
→ Remaining 1/3 at half speed takes same time as 2/3 at full speed. Total time = 2×original. Increase = 100%.

### EXECUTABLE CHECKLIST
- [ ] Identify: one body or two? Same/opposite direction?
- [ ] Average speed: check if DISTANCE is same (harmonic) or TIME is same (arithmetic)
- [ ] Trains: always add lengths to get total distance
- [ ] Convert units (km/h ↔ m/s) at the START

---

## BRIDGE TO NEXT TOPIC

TSD and **Time & Work** share the same mathematical structure: Rate × Time = Output. Speed is a rate (distance per unit time), and Work efficiency is a rate (work per unit time).

**→ Proceed to: [06_Time_and_Work.md](./06_Time_and_Work.md)**
