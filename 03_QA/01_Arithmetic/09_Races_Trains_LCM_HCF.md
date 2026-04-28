# Races, Trains & LCM/HCF — CAT 2026 Mastery Guide

> **CAT Weightage:** Low (but appears every year) | **Priority:** ⭐
> **These are TSD + Number Theory applications** — not separate concepts.

---

## THE MASTER EQUATION

```
MASTERY = f(
  RACE MECHANICS (Head Start, Dead Heat)  ×
  TRAIN CROSSING (Length-aware TSD)        ×
  LCM-HCF FOUNDATIONS                     ×
  APPLICATIONS IN WORD PROBLEMS
)
```

---

## PILLAR 1: RACES

### Framework:
In a race of D meters between A and B:
- **A beats B by x meters:** When A finishes D, B has covered D−x
- **A beats B by t seconds:** A finishes t seconds before B
- **Dead heat:** Both finish at the same time
- **Head start of x meters:** B starts x meters ahead → B runs D−x, A runs D

### Key Relationship:
```
Speed_A / Speed_B = D / (D − x)    [A beats B by x meters in a D-meter race]
```

### The "Give and Take" Formula:
If A beats B by a meters, and B beats C by b meters in a D-meter race:
```
A beats C by: a + b − ab/D meters
```

---

## PILLAR 2: LCM & HCF

### Atomic Truths:
```
HCF(a,b) × LCM(a,b) = a × b
HCF = product of LOWEST powers of COMMON primes
LCM = product of HIGHEST powers of ALL primes
```

### Euclidean Algorithm (Speed Method for HCF):
```
HCF(48, 18): 48 = 2×18 + 12 → HCF(18,12)
             18 = 1×12 + 6  → HCF(12,6)
             12 = 2×6 + 0   → HCF = 6
```

### CAT Applications:
| Problem Type | Use |
|-------------|-----|
| "Largest number dividing a, b, c leaving same remainder r" | HCF(a−r, b−r, c−r) |
| "Smallest number divisible by a, b, c" | LCM(a, b, c) |
| "Bells ring together again" | LCM of intervals |
| "Maximum size of tiles for a floor" | HCF of length and width |
| "Minimum distance on circular track to meet again" | LCM(C/S₁, C/S₂) |

### Co-prime Numbers:
HCF(a,b) = 1 → a and b are co-prime.
- Consecutive integers are always co-prime
- If HCF(a,b) = h, then a = hx, b = hy where HCF(x,y) = 1

---

## 60-SECOND FRAMEWORK
```
RACE: Speed ratio = distance ratio (same time) or inverse time ratio
TRAINS: Always add lengths, always use relative speed
LCM/HCF: Prime factorize → LCM uses max powers, HCF uses min powers
```

---

**This completes the Arithmetic section. → Proceed to Algebra: [../02_Algebra/01_Linear_Equations.md](../02_Algebra/01_Linear_Equations.md)**
