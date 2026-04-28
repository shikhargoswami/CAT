# Profit & Loss — CAT 2026 Mastery Guide

> **CAT Weightage:** 17 questions in last 5 years (avg 3.4/year) | **Priority:** ⭐⭐⭐
> **Prerequisite:** Percentages (Pillar of all P&L calculations)

---

## THE MASTER EQUATION

```
PROFIT & LOSS MASTERY = f(
  CP-SP-MP TRIANGLE           ×
  PERCENTAGE ON CORRECT BASE   ×
  DISCOUNT-MARKUP MECHANICS    ×
  DISHONEST DEALINGS           ×
  BREAK-EVEN & MIXED SALES     ×
  SPEED PATTERN RECOGNITION
)
```

---

## PILLAR 1: THE CP–SP–MP TRIANGLE

### WHY?
Every P&L question revolves around three numbers: Cost Price, Selling Price, and Marked Price. Confusing which is the base for which percentage causes instant failure.

### WHAT — Atomic Truths

**Level 0 — Definitions:**
| Term | Symbol | Meaning |
|------|--------|---------|
| Cost Price | CP | What the seller PAID to acquire the item |
| Selling Price | SP | What the buyer PAYS to the seller |
| Marked Price | MP | The "sticker price" / listed price (before discount) |
| Profit | P | SP − CP (when SP > CP) |
| Loss | L | CP − SP (when CP > SP) |
| Discount | D | MP − SP |
| Markup | M | MP − CP |

**Level 1 — The Percentage Bases (CRITICAL):**
```
Profit%  = [(SP − CP) / CP] × 100       ← Base is CP
Loss%    = [(CP − SP) / CP] × 100       ← Base is CP
Discount% = [(MP − SP) / MP] × 100      ← Base is MP
Markup%  = [(MP − CP) / CP] × 100       ← Base is CP
```

**The Flow Diagram:**
```
   CP ──[+Markup%]──→ MP ──[−Discount%]──→ SP
   │                                        │
   └────────── Profit or Loss% ─────────────┘
          (depends on whether SP > CP or SP < CP)
```

**Level 2 — The Multiplying Factor Chain:**
```
MP = CP × (1 + Markup%/100)
SP = MP × (1 − Discount%/100)
SP = CP × (1 + Markup%/100) × (1 − Discount%/100)
```

Therefore:
```
(1 + Profit%/100) = (1 + Markup%/100) × (1 − Discount%/100)
```

**This is the MASTER FORMULA of P&L.** Everything derives from this.

### DERIVATION of the Master Formula:
```
Profit% = [(SP − CP)/CP] × 100
SP/CP = 1 + Profit%/100

But SP = MP × (1 − d/100) and MP = CP × (1 + m/100)

So SP/CP = (1 + m/100)(1 − d/100) = 1 + Profit%/100

Expanding: 1 + m/100 − d/100 − md/10000 = 1 + P/100
Therefore: Profit% = m − d − md/100
```

### SPEED TABLE: Common Markup-Discount-Profit Combos

| Markup% | Discount% | Net Profit/Loss% |
|---------|-----------|-------------------|
| 20% | 10% | +8% profit |
| 25% | 20% | 0% (break-even) |
| 30% | 20% | +4% profit |
| 40% | 25% | +5% profit |
| 50% | 30% | +5% profit |
| 50% | 33.33% | 0% (break-even) |
| 20% | 20% | −4% loss |

### FAILURE MODE
> Applying discount% on CP instead of MP, or profit% on SP instead of CP. This single error appears in 70%+ of wrong answers.

### EXECUTABLE CHECKLIST
- [ ] Identify CP, SP, MP in every question
- [ ] Profit/Loss% → base is ALWAYS CP
- [ ] Discount% → base is ALWAYS MP
- [ ] Use the chain: CP → (×markup factor) → MP → (×discount factor) → SP

---

## PILLAR 2: DISHONEST DEALINGS

### WHY?
CAT asks 1-2 dishonest dealer questions every year. They look hard but follow a single formula.

### WHAT — The Framework

A dishonest dealer cheats in one or more ways:
1. **Uses false weights** (gives less quantity)
2. **Claims false cost** (lies about CP)
3. **Both** simultaneously

**The Universal Formula:**
```
Actual Gain% = [(True Value / Given Value) × (1 + Claimed Gain%/100) − 1] × 100
```

**Simplified for weight-only cheating (no claimed profit):**
```
Gain% = [(True Weight − False Weight) / False Weight] × 100
```

### HOW — Worked Examples

**Example 1:** A shopkeeper uses 800g weight instead of 1kg and sells at CP. Actual profit?
```
Gain% = (1000 − 800)/800 × 100 = 200/800 × 100 = 25%
```
He claims no profit but makes 25%.

**Example 2:** Uses 900g weight and also marks up by 10%. Actual gain?
```
= (1000/900) × (1.10) − 1 = (10/9)(11/10) − 1 = 11/9 − 1 = 2/9 = 22.22%
```

### EXECUTABLE CHECKLIST
- [ ] Identify: Is the dealer lying about weight, cost, or both?
- [ ] Use: True/False × (1 + claimed%) − 1
- [ ] Always check: is the answer reasonable?

---

## PILLAR 3: BREAK-EVEN & MIXED SALES

### WHY?
Many CAT problems involve selling some items at profit and some at loss, asking for overall result.

### WHAT — The Framework

**Selling n₁ items at P₁% profit and n₂ items at L₂% loss:**
```
Overall Profit/Loss = [n₁ × CP₁ × P₁% − n₂ × CP₂ × L₂%] / [n₁ × CP₁ + n₂ × CP₂]
```

**If same CP:**
```
Overall% = [n₁ × P₁ − n₂ × L₂] / (n₁ + n₂)
```

**Break-even condition:** Total SP = Total CP → Overall profit = 0.

### The "Same SP, Different Profit/Loss%" Trap

**"An article is sold at the same SP — once at x% profit and once at x% loss. Net result?"**
```
Net Loss% = x²/100 %
```
This is ALWAYS a loss. Always.

**Derivation:**
```
Let CP₁ and CP₂ be the costs. Same SP:
CP₁(1 + x/100) = CP₂(1 − x/100) = SP
Total CP = CP₁ + CP₂ = SP/(1+x/100) + SP/(1−x/100) = SP × 2/[(1−x²/10000)]
Total SP = 2SP
Loss = Total CP − Total SP > 0 always since denominator < 1
Net Loss% = x²/100 %
```

---

## PILLAR 4: CAT PATTERN RECOGNITION & 60-SECOND FRAMEWORKS

### Decision Tree

```
P&L QUESTION
├── Simple CP/SP/Profit% given?
│   └── Direct formula: SP = CP(1 ± P%/100)
├── Markup + Discount involved?
│   └── Use: (1+P/100) = (1+m/100)(1−d/100)
├── Dishonest dealer?
│   └── True/False weight × (1+claimed%) − 1
├── "Same SP, x% profit and x% loss"?
│   └── Net loss = x²/100 %
├── Multiple items at different profits?
│   └── Weighted average of individual P/L
└── Successive discounts?
    └── Use: net = a + b + ab/100 (from Percentages)
```

### CAT Speed Tricks

**Trick 1 — Fraction Conversion:**
- 20% profit → SP = (6/5)CP
- 25% loss → SP = (3/4)CP
- 33.33% profit → SP = (4/3)CP

**Trick 2 — "Revenue = Price × Quantity" Extension:**
If price ↑ by a% and sales ↓ by b%, Revenue change = a − b − ab/100

**Trick 3 — Successive Discounts:**
Two discounts of 20% and 10% ≠ 30%.
Net discount = 20 + 10 − (20×10)/100 = 28%

### 60-SECOND FRAMEWORK
```
Step 1: Identify CP, SP, MP (assign variables if needed)  [10 sec]
Step 2: Identify what % is asked & its BASE               [5 sec]
Step 3: Write multiplying factor chain                     [10 sec]
Step 4: Solve using fractions (avoid decimals)             [25 sec]
Step 5: Verify base correctness                            [10 sec]
```

---

## BRIDGE TO NEXT TOPIC

P&L flows into **Ratio & Proportion** — many word problems express CP, SP as ratios. Also, mixture problems use the concept of "cost per unit" which is a direct P&L application.

**→ Proceed to: [03_Ratio_and_Proportion.md](./03_Ratio_and_Proportion.md)**
