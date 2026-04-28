# Maxima & Minima (Algebraic) — CAT 2026 Mastery Guide

> **CAT Weightage:** Medium | **Priority:** ⭐⭐
> **No calculus needed** — CAT tests optimization through AM-GM, quadratic vertex, and constraints.

---

## THE MASTER EQUATION

```
OPTIMIZATION MASTERY = f(
  AM-GM TECHNIQUE              ×
  QUADRATIC VERTEX             ×
  CONSTRAINT-BASED REASONING   ×
  COMMON CAT PATTERNS
)
```

---

## PILLAR 1: AM-GM FOR OPTIMIZATION

### The Rule:
For positive numbers, Sum is minimized (for fixed product) and Product is maximized (for fixed sum) when all terms are EQUAL.

### Key Applications:

**Type 1: Minimize x + k/x (x > 0)**
```
By AM-GM: x + k/x ≥ 2√k
Minimum = 2√k at x = √k
```

**Type 2: Maximize xy given x + y = S**
```
By AM-GM: xy ≤ [(x+y)/2]² = S²/4
Maximum = S²/4 at x = y = S/2
```

**Type 3: Minimize x² + y² given x + y = S**
```
x² + y² = (x+y)² − 2xy = S² − 2xy
Maximize xy (= S²/4) → Minimize x²+y² = S² − S²/2 = S²/2
```

---

## PILLAR 2: QUADRATIC VERTEX

For f(x) = ax² + bx + c:
- If a > 0: minimum = c − b²/(4a) at x = −b/(2a)
- If a < 0: maximum = c − b²/(4a) at x = −b/(2a)

---

## PILLAR 3: COMMON CAT OPTIMIZATION PATTERNS

| Problem | Answer | Condition |
|---------|--------|-----------|
| Min of (x + 1/x), x>0 | 2 | x = 1 |
| Min of (x + a/x), x>0 | 2√a | x = √a |
| Max of x(S−x) | S²/4 | x = S/2 |
| Min of (x² + y²), x+y = S | S²/2 | x = y |
| Max of xᵃyᵇ, ax+by = S | Proportional allocation | x/a = y/b |
| Min perimeter for fixed area (rectangle) | Square | l = b |
| Max area for fixed perimeter (rectangle) | Square | l = b |

### EXECUTABLE CHECKLIST
- [ ] "Minimize sum when product is fixed" → make all terms equal (AM-GM)
- [ ] "Maximize product when sum is fixed" → make all terms equal (AM-GM)
- [ ] Quadratic expression → vertex formula
- [ ] If no algebraic trick works → try substitution and differentiation (rare in CAT)

---

**This completes the Algebra section. → Proceed to Geometry: [../03_Geometry_and_Mensuration/01_Triangles.md](../03_Geometry_and_Mensuration/01_Triangles.md)**
