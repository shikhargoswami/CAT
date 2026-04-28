# Triangles — CAT 2026 Mastery Guide

> **CAT Weightage:** Part of Lines & Angles (19 Qs in 5 yrs) | **Priority:** ⭐⭐⭐

---

## THE MASTER EQUATION

```
TRIANGLE MASTERY = f(
  PROPERTIES & CLASSIFICATIONS  ×
  CONGRUENCE & SIMILARITY       ×
  AREA FORMULAS                 ×
  KEY THEOREMS                  ×
  SPECIAL TRIANGLES             ×
  CENTERS OF A TRIANGLE
)
```

---

## PILLAR 1: FUNDAMENTALS

### Level 0: A triangle has 3 sides, 3 angles, angle sum = 180°.

### Triangle Inequality:
```
Sum of any two sides > Third side
|a−b| < c < a+b
```

### Classification:
| By Sides | By Angles |
|----------|-----------|
| Equilateral: a=b=c | Acute: all angles < 90° |
| Isosceles: two equal | Right: one angle = 90° |
| Scalene: all different | Obtuse: one angle > 90° |

### Angle-Side Relationship:
```
If a² + b² > c² → Acute triangle (angle C < 90°)
If a² + b² = c² → Right triangle (angle C = 90°)
If a² + b² < c² → Obtuse triangle (angle C > 90°)
```

---

## PILLAR 2: AREA FORMULAS

### The Complete Arsenal:
```
1. A = ½ × base × height
2. A = ½ × a × b × sin(C)
3. Heron's: A = √[s(s−a)(s−b)(s−c)] where s = (a+b+c)/2
4. A = r × s  (inradius × semi-perimeter)
5. A = abc/(4R)  (circumradius formula)
6. Equilateral: A = (√3/4) × a²
7. Coordinate: A = ½|x₁(y₂−y₃) + x₂(y₃−y₁) + x₃(y₁−y₂)|
```

### Speed Formula Connections:
```
Inradius:    r = A/s = (Area)/(semi-perimeter)
Circumradius: R = abc/(4A)
For equilateral: r = a/(2√3), R = a/√3, R = 2r
```

---

## PILLAR 3: KEY THEOREMS

### Pythagoras Theorem: In a right triangle, c² = a² + b²

### Common Pythagorean Triplets (MEMORIZE):
```
(3,4,5), (5,12,13), (7,24,25), (8,15,17), (9,40,41), (20,21,29)
And all multiples: (6,8,10), (10,24,26), etc.
```

### Apollonius Theorem (Median):
```
AB² + AC² = 2(AD² + BD²)    where D is midpoint of BC
```

### Basic Proportionality Theorem (BPT / Thales):
If a line is parallel to one side of a triangle and intersects the other two sides, it divides them proportionally.
```
If DE ∥ BC in △ABC, with D on AB and E on AC:
AD/DB = AE/EC
```

### Angle Bisector Theorem:
The angle bisector divides the opposite side in the ratio of adjacent sides.
```
BD/DC = AB/AC
```

### Midpoint Theorem:
Line joining midpoints of two sides is parallel to the third and half its length.

---

## PILLAR 4: SIMILARITY & CONGRUENCE

### Similarity Tests:
| Test | Condition |
|------|-----------|
| AA | Two angles equal |
| SAS | One angle equal, adjacent sides proportional |
| SSS | All three sides proportional |

### If △ABC ~ △DEF (ratio k):
```
Corresponding sides: ratio = k
Corresponding areas: ratio = k²
Corresponding volumes (if 3D): ratio = k³
```

### Congruence Tests: SSS, SAS, ASA, AAS, RHS (for right triangles)

---

## PILLAR 5: SPECIAL TRIANGLES

### 30-60-90 Triangle (Sides 1 : √3 : 2):
```
Short side (opposite 30°) = a
Medium side (opposite 60°) = a√3
Hypotenuse (opposite 90°) = 2a
```

### 45-45-90 Triangle (Sides 1 : 1 : √2):
```
Each leg = a
Hypotenuse = a√2
```

### Equilateral Triangle (Side a):
```
Height = (√3/2)a
Area = (√3/4)a²
Inradius = a/(2√3) = a√3/6
Circumradius = a/√3 = a√3/3
```

---

## PILLAR 6: CENTERS OF A TRIANGLE

| Center | Definition | Property |
|--------|-----------|----------|
| Centroid (G) | Intersection of medians | Divides each median in 2:1 from vertex |
| Incenter (I) | Intersection of angle bisectors | Equidistant from all sides (inradius) |
| Circumcenter (O) | Intersection of perpendicular bisectors | Equidistant from all vertices (circumradius) |
| Orthocenter (H) | Intersection of altitudes | G divides OH in 1:2 (Euler line) |

---

## 60-SECOND FRAMEWORK
```
Step 1: Draw the figure (ALWAYS)                          [10 sec]
Step 2: Identify known elements and what's asked           [5 sec]
Step 3: Check for similarity/congruence/special triangles  [10 sec]
Step 4: Apply relevant theorem/formula                     [25 sec]
Step 5: Verify with alternate approach if time permits     [10 sec]
```

---

**→ Proceed to: [02_Circles.md](./02_Circles.md)**
