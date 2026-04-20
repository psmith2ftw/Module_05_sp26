# Kinetics Parameters — Krzyzanowski, Elizabeth
## Parameter Set 07

---

## Your Arrhenius Parameters

| Parameter | Symbol | Value | Units |
|-----------|--------|-------|-------|
| Pre-exponential factor, ortho | A₁ | 1.799e+03 | L/(mol·min) |
| Pre-exponential factor, para  | A₂ | 2.695e+03 | L/(mol·min) |
| Activation energy, ortho      | Ea₁ | 46,450 | J/mol |
| Activation energy, para       | Ea₂ | 54,004 | J/mol |

Selectivity at 300 K (reference): 13.8

---

## Fixed Operating Conditions

| Parameter | Value |
|-----------|-------|
| Initial toluene concentration | 2.0 mol/L |
| HNO₃ concentration | 10.0 mol/L (excess) |
| Reactor volume | **1,000 L** |
| Temperature range | 300–500 K (steps of 10 K, 21 values) |
| Reaction time range | 0–180 min (steps of 10 min, 19 values) |
| MW of nitrotoluene isomers | 137.14 g/mol |
| Gas constant R | 8.314 J/(mol·K) |
| Batches per day | **1 batch per day** (logistics constraint) |
| Safety limit | **T ≤ 420 K** (higher T risks TNT formation) |

---

## Economic Parameters

| Item | Value |
|------|-------|
| ortho-Nitrotoluene | $18,500/tonne |
| para-Nitrotoluene | $2,400/tonne |
| Baseline operating rate | $200/hr |
| Additional cost per 10 K above 300 K | $50/hr |

**Per-batch profit formula:**

```
ortho produced (tonne) = [ortho](T,t) × 1,000 L × 137.14 g/mol / 1,000,000
para  produced (tonne) = [para](T,t)  × 1,000 L × 137.14 g/mol / 1,000,000

Revenue per batch ($) = ortho_tonne × $18,500 + para_tonne × $2,400

Operating rate ($/hr) = 200 + 50 × max(0, (T − 300) / 10)
Cost per batch ($)    = operating_rate × t / 60

Profit per batch ($) = Revenue − Cost
```

Since you run **one batch per day**, profit per batch is also your daily profit.

---

## Notes for Your Analysis

- Your goal is to find the (T, t) pair that **maximizes profit per batch** within the
  safe operating region (T ≤ 420 K).
- Running a shorter batch does not allow a second batch in the same day.
- Selectivity decreases with temperature — check how much it changes across your
  parameter set and discuss the economic implications.

Follow the Implementation Guide for spreadsheet layout, formulas, CSV export,
and MATLAB plotting code.
