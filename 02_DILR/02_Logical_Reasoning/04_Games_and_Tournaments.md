# Games & Tournaments — CAT 2026 Mastery Guide

> **CAT Frequency:** 6.14% of LR | **Priority:** ⭐⭐

---

## THE MASTER EQUATION

```
TOURNAMENT MASTERY = f(
  FORMAT UNDERSTANDING         ×
  MATCH/GAME COUNTING          ×
  SCORING LOGIC                ×
  CONSTRAINT-BASED DEDUCTION   ×
  TABLE/BRACKET TRACKING
)
```

---

## PILLAR 1: TOURNAMENT FORMATS

### Format 1: Round-Robin (League)
Every team plays every other team.
```
Total matches = nC2 = n(n−1)/2
Each team plays (n−1) matches
```

**Group Stage Variant:** n teams in k groups → each group is a mini round-robin.

### Format 2: Knockout (Elimination)
Loser is eliminated. Winner advances.
```
Total matches = n − 1 (to get 1 winner from n teams)
Rounds = ⌈log₂(n)⌉
```
If n is not a power of 2 → some teams get "byes" (free pass in round 1).

### Format 3: Double Round-Robin
Each pair plays twice (home and away).
```
Total matches = n(n−1)
```

---

## PILLAR 2: SCORING SYSTEMS

### Common Scoring:
| Result | Winner Points | Loser Points | Draw |
|--------|--------------|-------------|------|
| Standard | 2 | 0 | 1 each |
| FIFA-style | 3 | 0 | 1 each |

### Key Relationship (Round-Robin with n teams):
```
Total points distributed = Total matches × points-per-match
Standard (2 pts): Total = n(n−1)/2 × 2 = n(n−1) [no draws add extra]
With draws: Win+Loss = 2 pts total. Draw+Draw = 2 pts total.
So TOTAL POINTS = n(n−1) regardless of draws (in 2-pt system).
```

### Points Table Deduction:
```
Points = 2×Wins + 1×Draws + 0×Losses
Matches = Wins + Draws + Losses = n−1
```
Given points and matches, solve for W, D, L.

---

## PILLAR 3: COMMON CAT PATTERNS

### Pattern 1: "Maximum/Minimum Points"
- **Maximum points possible:** Win all matches → 2(n−1)
- **Minimum points to guarantee qualification:** Compute worst case where max teams can tie.

### Pattern 2: Goal/Run Difference
Track: Goals For (GF), Goals Against (GA), Goal Difference (GD = GF − GA)
- Total GF across all teams = Total GA across all teams
- Use this as a check/constraint

### Pattern 3: Incomplete Score Table
Given partial results → use total points constraint to fill gaps.

---

## PILLAR 4: SOLVING FRAMEWORK

```
Step 1: Identify format (round-robin/knockout)             [5 sec]
Step 2: Calculate total matches and total points            [10 sec]
Step 3: Build the results grid: Team × Team                 [20 sec]
Step 4: Fill known results                                  [15 sec]
Step 5: Use constraints (total points, total goals) to deduce [60 sec]
Step 6: Answer questions                                    [varies]
```

### The Results Matrix:
```
      A    B    C    D    Total
A     -   W/L  W/L  W/L   Pts
B    W/L   -   W/L  W/L   Pts
C    W/L  W/L   -   W/L   Pts
D    W/L  W/L  W/L   -    Pts
```
Note: Result for (A vs B) and (B vs A) must be consistent (one wins, other loses, or both draw).

---

## EXECUTABLE CHECKLIST
- [ ] Identify tournament format and scoring system
- [ ] Calculate total matches = nC2 (round-robin) or n−1 (knockout)
- [ ] Total points = n(n−1) in standard 2-pt system
- [ ] Build results matrix, fill from constraints
- [ ] Use "total" rows/columns to find missing values

---

**→ Proceed to: [05_Scheduling_Puzzles.md](./05_Scheduling_Puzzles.md)**
