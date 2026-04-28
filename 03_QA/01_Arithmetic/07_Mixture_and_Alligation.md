# Mixture & Alligation — CAT 2026 Mastery Guide

> **CAT Weightage:** Medium | **Priority:** ⭐⭐
> **The visual shortcut for ALL weighted average problems** — not just mixtures.

---

## THE MASTER EQUATION

```
MIXTURE MASTERY = f(
  ALLIGATION RULE              ×
  SUCCESSIVE REPLACEMENT       ×
  MIXTURE OF MIXTURES          ×
  PATTERN RECOGNITION
)
```

---

## PILLAR 1: THE ALLIGATION RULE

### Atomic Truth:
When two quantities with concentrations/prices C₁ and C₂ are mixed, the resulting concentration Cₘ satisfies:

```
Quantity₁ / Quantity₂ = (C₂ − Cₘ) / (Cₘ − C₁)
```

### The Visual Cross Method:
```
     C₁                C₂
       \              /
        \            /
         Cₘ (mean)
        /            \
       /              \
   (C₂ − Cₘ)    (Cₘ − C₁)
   
Ratio of quantities = (C₂ − Cₘ) : (Cₘ − C₁)
```

**Derivation:**
```
Let quantities be Q₁ and Q₂.
Q₁C₁ + Q₂C₂ = (Q₁+Q₂)Cₘ
Q₁C₁ + Q₂C₂ = Q₁Cₘ + Q₂Cₘ
Q₁(C₁ − Cₘ) = Q₂(Cₘ − C₂)    [Note: C₁ < Cₘ < C₂]
Q₁/Q₂ = (C₂ − Cₘ)/(Cₘ − C₁)  ∎
```

### Applications Beyond Mixtures:
Alligation works for ANY weighted average problem:
- Average marks of two classes
- Average price of mixed goods
- Average speed (same distance traveled)

---

## PILLAR 2: SUCCESSIVE REPLACEMENT

### The Formula:
If a container has V units of pure liquid, and R units are replaced with water each time, after n operations:

```
Concentration of original liquid = V × [(V−R)/V]ⁿ = V × (1 − R/V)ⁿ
Amount remaining = V × [(V−R)/V]ⁿ
```

**Example:** 80L of milk. 8L replaced with water each time, 3 times.
```
Milk remaining = 80 × (72/80)³ = 80 × (9/10)³ = 80 × 729/1000 = 58.32L
```

### SPEED TABLE:
| Fraction replaced (R/V) | After 1 round | After 2 rounds | After 3 rounds |
|--------------------------|--------------|----------------|----------------|
| 1/10 | 9/10 | 81/100 | 729/1000 |
| 1/5 | 4/5 | 16/25 | 64/125 |
| 1/4 | 3/4 | 9/16 | 27/64 |
| 1/3 | 2/3 | 4/9 | 8/27 |

---

## PILLAR 3: CAT PATTERNS

### Decision Tree
```
MIXTURE QUESTION
├── Two items mixed to get desired average/concentration?
│   └── Alligation cross method
├── Successive replacement?
│   └── Remaining = V(1 − R/V)ⁿ
├── Mixture of two mixtures?
│   └── Find concentrations of each, then alligation
└── "In what ratio should two be mixed?"
    └── Direct alligation: (C₂−Cₘ):(Cₘ−C₁)
```

### 60-SECOND FRAMEWORK
```
Step 1: Identify concentrations/prices of components  [5 sec]
Step 2: Identify target concentration                  [5 sec]
Step 3: Apply alligation cross                         [20 sec]
Step 4: Simplify ratio                                 [10 sec]
Step 5: Use ratio to find actual quantities if needed  [15 sec]
```

---

**→ Proceed to: [08_Simple_and_Compound_Interest.md](./08_Simple_and_Compound_Interest.md)**
