# Simple & Compound Interest — CAT 2026 Mastery Guide

> **CAT Weightage:** Low-Medium | **Priority:** ⭐⭐
> **SI is linear growth, CI is exponential growth** — CI connects to successive percentages.

---

## THE MASTER EQUATION

```
INTEREST MASTERY = f(
  SI FORMULA & APPLICATIONS   ×
  CI FORMULA & COMPOUNDING    ×
  SI vs CI DIFFERENCE         ×
  INSTALLMENT PROBLEMS        ×
  EFFECTIVE RATE
)
```

---

## PILLAR 1: SIMPLE INTEREST

### Formula:
```
SI = P × R × T / 100
Amount = P + SI = P(1 + RT/100)
```
Where P = Principal, R = Rate% per annum, T = Time in years

### Key Properties:
- SI is the SAME every year: SI per year = PR/100
- Amount grows LINEARLY with time
- Doubling time: T = 100/R years (when Amount = 2P, so SI = P)

### Speed Table — Doubling Time:
| Rate | Doubling Time (SI) |
|------|--------------------|
| 5% | 20 years |
| 10% | 10 years |
| 12.5% | 8 years |
| 20% | 5 years |
| 25% | 4 years |

---

## PILLAR 2: COMPOUND INTEREST

### Formula:
```
A = P(1 + R/100)ᵀ
CI = A − P = P[(1 + R/100)ᵀ − 1]
```

### Key Insight — CI as Successive Percentages:
CI for year 1 = SI for year 1
CI for year 2 = SI + interest on year 1's interest
```
CI₂ − SI₂ = P × (R/100)²    [for 2 years]
CI₃ − SI₃ = P × (R/100)² × (3 + R/100)    [for 3 years]
```

### The 2-Year Shortcut:
```
CI − SI (for 2 years) = SI × R / (2 × 100) × 2 = P(R/100)²
More precisely: CI₂ − SI₂ = P(R/100)²
```

This is CAT's FAVORITE formula for SI vs CI comparison questions.

### Compounding Frequency:
| Compounding | Effective Formula |
|------------|-------------------|
| Annually | A = P(1 + R/100)ᵀ |
| Semi-annually | A = P(1 + R/200)²ᵀ |
| Quarterly | A = P(1 + R/400)⁴ᵀ |

---

## PILLAR 3: INSTALLMENTS

### Equal Installment (CI):
If a loan P at R% CI is repaid in n equal installments of I each:
```
P = I/(1+R/100) + I/(1+R/100)² + ... + I/(1+R/100)ⁿ
P = I × [(1+R/100)ⁿ − 1] / [R/100 × (1+R/100)ⁿ]
```

### For 2 installments (CAT level):
```
P = I/(1+r) + I/(1+r)²     where r = R/100
```

---

## 60-SECOND FRAMEWORK
```
Step 1: Is it SI or CI?                          [5 sec]
Step 2: SI → direct formula. CI → use (1+R/100)ᵀ [5 sec]
Step 3: "Difference between CI and SI" → P(R/100)² [15 sec]
Step 4: Calculate using fraction for R             [25 sec]
Step 5: Verify units (annual vs semi-annual)       [10 sec]
```

---

**→ Proceed to: [09_Races_Trains_LCM_HCF.md](./09_Races_Trains_LCM_HCF.md)**
