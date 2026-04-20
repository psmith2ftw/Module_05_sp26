# Module 5: Reaction Selectivity Optimization
## Competing Reactions and Temperature-Dependent Kinetics

---

## Overview

In this module, you will analyze how **temperature and reaction time affect selectivity and profitability** in competing parallel reactions for industrial toluene nitration. Building on your aspirin synthesis work, you will discover why chemical engineers must balance **reaction completeness** (converting as much starting material as possible) with **product selectivity** (making the *right* product) when designing reactor operating conditions.

**Key challenge:** This is a **two-stage computational assignment** that mirrors real engineering practice:

1. **Spreadsheet calculations** — use analytical equations in Excel (or Google Sheets) to generate a complete kinetic and economic dataset across all temperatures and times
2. **MATLAB visualization** — import your exported CSV data and create professional 3D surface and contour plots for optimization and reporting

---

## The Problem: Toluene Nitration

### The Reactions

When toluene reacts with nitric acid under controlled conditions, two competing pathways occur simultaneously:

```
Toluene + HNO₃  →  ortho-Nitrotoluene   [k₁, Ea₁ ≈ 45 kJ/mol]    (desired)
Toluene + HNO₃  →  para-Nitrotoluene    [k₂, Ea₂ ≈ 52 kJ/mol]    (undesired)
```

### Why This Matters

| Product | Market Value | Uses |
|---------|-------------|------|
| **ortho-Nitrotoluene** | **$18,500 / tonne** | Pharmaceutical intermediates (saccharin, analgesics), high-performance dyes |
| **para-Nitrotoluene** | **$2,400 / tonne** | Industrial solvents, commodity chemical intermediates |

The $16,100/tonne value difference between the two isomers means that **selectivity is worth real money**. A 10% improvement in ortho selectivity can be worth more than doubling your production rate.

### Safety: The TNT Problem

At high temperatures and long residence times, over-nitration can occur:
```
Nitrotoluene  +  2 HNO₃  →  Trinitrotoluene (TNT)
```
TNT is a primary explosive. Industrial nitration facilities have exploded due to runaway reactions. **Temperature control is not optional — it is a safety-critical design requirement.**

In this assignment, you should treat **T > 420 K as an unsafe operating region** due to TNT formation risk. Your optimization must respect this constraint.

### The Core Engineering Challenge

- **Low temperature:** High selectivity for the valuable ortho-product — but the reaction is very slow and a long batch time is needed for acceptable conversion
- **Moderate temperature:** Better conversion in a reasonable batch time — but selectivity begins to decrease
- **High temperature:** Fast reaction, but poor selectivity and unacceptable TNT risk

You must find the best operating conditions within safe limits.

---

## Operating Context: One Batch Per Day

Your reactor facility operates on a **one batch per day** schedule due to preparation, loading, and cleaning logistics. This has an important consequence for the optimization:

> **Your goal is to maximize the profit from a single batch.**

There is no throughput benefit to running a short batch — you cannot run multiple batches in a day. A batch that completes in 30 minutes and a batch that runs for 120 minutes both occupy the same calendar day. What matters is **how much money the batch generates**, which depends on how much valuable product you produce and how much it cost to run the reactor.

This means:
- Running a batch **too short** leaves product on the table (incomplete conversion, low revenue)
- Running a batch **too long** wastes operating cost once conversion has plateaued
- The optimal batch time balances these two effects at each temperature

---

## Conceptual Foundation

### Why Activation Energy Controls Selectivity

Both pathways follow the Arrhenius equation:
$$k = A\,e^{-E_a/RT}$$

Because **Ea₁ < Ea₂**, the ortho pathway is less sensitive to temperature than the para pathway. As temperature increases, the para rate grows faster than the ortho rate — selectivity for the desired ortho product **decreases**.

This is the fundamental kinetic trade-off:
- **Lower T** → higher selectivity (more ortho per mole reacted) → higher revenue per unit product
- **Higher T** → lower selectivity (more para formation) → lower revenue per unit product
- **Higher T** also → faster rate → you can achieve the same conversion in less time → lower batch cost

These competing effects create a genuine profit optimum.

### Pseudo-First-Order Kinetics

HNO₃ is supplied in large excess ([HNO₃]₀ = 10.0 mol/L vs. [Toluene]₀ = 2.0 mol/L). The acid concentration stays essentially constant, so we define pseudo-first-order rate constants:

```
k₁' = k₁ × [HNO₃]₀ = k₁ × 10.0     [min⁻¹]
k₂' = k₂ × [HNO₃]₀ = k₂ × 10.0     [min⁻¹]
k_total = k₁' + k₂'                [min⁻¹]
```

### Analytical Solutions

For this pseudo-first-order parallel system, exact closed-form solutions exist — no numerical integration required:

$$[\text{Toluene}](t) = [\text{Toluene}]_0 \cdot e^{-k_{total} \cdot t}$$

$$[\text{ortho}](t) = [\text{Toluene}]_0 \cdot \frac{k_1'}{k_{total}} \cdot \left(1 - e^{-k_{total} \cdot t}\right)$$

$$[\text{para}](t) = [\text{Toluene}]_0 \cdot \frac{k_2'}{k_{total}} \cdot \left(1 - e^{-k_{total} \cdot t}\right)$$

$$X(t) = \frac{[\text{Toluene}]_0 - [\text{Toluene}](t)}{[\text{Toluene}]_0}$$

$$S = \frac{k_1'}{k_2'} = \frac{k_1}{k_2} \quad \text{(constant with time — depends only on T)}$$

**Key result:** Selectivity is **independent of time**. It is set entirely by the ratio k₁/k₂, which depends only on temperature through the Arrhenius equation. You should be able to explain this physically in your report.

---

## Your Parameters

Each student receives a unique parameter set. Your packet includes:

| Parameter | Symbol | Units |
|-----------|--------|-------|
| Pre-exponential factor, ortho | A₁ | L/(mol·min) |
| Pre-exponential factor, para | A₂ | L/(mol·min) |
| Activation energy, ortho | Ea₁ | J/mol |
| Activation energy, para | Ea₂ | J/mol |

**Fixed conditions (same for all students):**

| Condition | Value |
|-----------|-------|
| Initial toluene concentration | 2.0 mol/L |
| HNO₃ concentration | 10.0 mol/L (large excess) |
| Reactor volume | 1,000 L |
| Temperature range | 300 – 500 K (steps of 10 K, **21 values**) |
| Time range | 0 – 180 min (steps of 10 min, **19 values**) |
| Molecular weight of nitrotoluene isomers | 137.14 g/mol |
| Gas constant | R = 8.314 J/(mol·K) |

---

## Analysis Workflow

Your analysis has two stages. In **Stage 1** you will use your spreadsheet to compute the complete kinetic and economic picture of the process — what is happening chemically at every possible operating condition, and what it would cost. In **Stage 2** you will use MATLAB to visualize that data as 3D surface plots and identify the optimal operating point.

Before getting into calculations, it is worth understanding exactly what you are modeling and why each piece of the analysis matters.

---

### The Reactor

You are designing operating conditions for a **1,000 L jacketed batch reactor**. Here is what that means in practice.

At the start of each batch, the reactor is charged with toluene solution (2.0 mol/L) and a large excess of nitric acid (10.0 mol/L). The jacket circulates heating or cooling fluid to hold the reactor contents at a chosen temperature T. You start the reaction by mixing, and you stop it — by cooling and draining — after a chosen batch time t. The two nitrotoluene products are then separated and sold.

The key engineering decisions are: **what temperature do you run at, and for how long?** You are free to choose any T from 300 to 500 K and any batch time from 0 to 180 minutes. The goal is to find the combination that maximizes the profit from a single batch.

**One batch per day.** The facility operates on a one-batch-per-day schedule due to preparation, loading, and cleaning logistics. A batch that finishes in 30 minutes and one that runs for 120 minutes both occupy the same calendar day. There is no throughput benefit to running short — what matters entirely is how much money a single batch generates.

**Safety constraint.** Above 420 K, the risk of over-nitration to TNT becomes unacceptable. Temperature must stay at or below 420 K. Your final recommendation must respect this limit.

---

### The Operating Cost Model

Running a batch reactor costs money whether or not the reaction is still producing meaningful amounts of product. Costs fall into two categories.

**Baseline utilities ($200/hr).** At any temperature, the facility has fixed ongoing costs: electrical power for agitation and monitoring, basic conditioning of the feed, and process control staff. These apply at every operating condition.

**Temperature premium ($50/hr per 10 K above 300 K).** Higher temperatures require progressively more intensive infrastructure. The additional cost captures: more energy input to maintain temperature against heat losses, a more robust cooling system to intercept any exothermic runaway, specialized corrosion-resistant materials required at elevated temperatures, and a higher level of safety monitoring. Each 10 K step above 300 K adds $50/hr to the operating rate.

The **total operating cost per batch** is simply the rate multiplied by how long the batch runs:

```
Operating rate ($/hr) = 200 + 50 × max(0, (T − 300) / 10)
Cost per batch ($)    = Operating rate × t / 60
```

Some examples to build intuition:

| Temperature | Operating Rate | Cost for 30 min batch | Cost for 60 min batch | Cost for 120 min batch |
|-------------|---------------|----------------------|----------------------|------------------------|
| 300 K | $200/hr | $100 | $200 | $400 |
| 350 K | $450/hr | $225 | $450 | $900 |
| 400 K | $700/hr | $350 | $700 | $1,400 |
| 420 K | $800/hr | $400 | $800 | $1,600 |

Notice that cost scales with both T and t. A hot reactor that runs a long time is expensive in both dimensions simultaneously. This is what creates a genuine economic penalty for choosing the wrong batch time, even at a fixed temperature.

---

### Three Investigations

The analysis is organized around three questions, each building on the last. This is not arbitrary — it reflects how a chemical engineer would actually approach the problem.

---

#### Investigation 1: How do the rates of the two reactions respond to temperature?

**Why this comes first.** Before we can say anything about yields or economics, we need to understand the kinetics. Specifically, we need to know not just how fast each reaction is, but how their *relative* rates change as we raise the temperature. That ratio — selectivity — is what determines how much ortho versus para we make from every mole of toluene consumed. If selectivity is roughly constant across our temperature range, temperature is essentially a free variable for the kinetics. If it changes dramatically, then temperature is a critical process lever.

**What you will find.** Because Ea₂ > Ea₁, the para pathway is more temperature-sensitive than the ortho pathway. As temperature increases, k₂ grows faster than k₁, so the selectivity ratio S = k₁/k₂ falls. The question is: how much does it fall? Plot ln k₁ and ln k₂ vs. 1000/T (an Arrhenius plot). The difference in slopes — which equals (Ea₂ − Ea₁)/R — quantifies exactly how much faster selectivity degrades with temperature for your parameter set. Students with a large activation energy gap will see selectivity collapse quickly with temperature; those with a small gap will have more operating flexibility.

**What to calculate** (one row per temperature, 300–500 K):
```
k₁(T) = A₁ × EXP(−Ea₁ / (8.314 × T))
k₂(T) = A₂ × EXP(−Ea₂ / (8.314 × T))
k₁'(T) = k₁(T) × 10.0      [pseudo-first-order, absorbing [HNO₃]₀]
k₂'(T) = k₂(T) × 10.0
k_total(T) = k₁'(T) + k₂'(T)
S(T) = k₁(T) / k₂(T)        [selectivity — independent of time]
```

Create an Arrhenius plot: ln(k₁) and ln(k₂) vs. 1000/T, with linear trendlines and R² values. Both R² values must exceed 0.99 — this confirms your calculations are self-consistent. Report selectivity at 300 K and 420 K and discuss what the change means economically, given the large value gap between ortho (\$18,500/tonne) and para (\$2,400/tonne).

---

#### Investigation 2: How do batch yields evolve with temperature and time?

**Why this comes second.** Knowing the rate constants at each temperature tells us how fast the reaction goes, but not how much product we have in the tank at a given moment. That depends on the interaction of the rate constants with time through the integrated rate law. This is where the batch reactor context becomes concrete: you are not just running reactions — you are deciding when to stop them. The concentration at the moment you drain the tank is all that matters for revenue.

**What you will find.** The analytical solution for this parallel pseudo-first-order system has an elegant structure. The total rate of toluene disappearance is governed by $k_{total}$, but the fraction that goes to ortho versus para is fixed by the ratio $\frac{k₁'}{k_{total}}$ and never changes as the batch progresses. This means selectivity is literally baked in at the moment you choose T — no amount of extra reaction time will improve it. What time *does* control is conversion: how much of the toluene has reacted. At a given temperature, conversion climbs toward 100% as t increases, but with diminishing returns as toluene is depleted. At a higher temperature, that same conversion is reached in less time.

The result is a two-dimensional landscape: conversion is high when either T is high (fast kinetics) or t is long (sufficient time for slow kinetics to accumulate). Your spreadsheet grids will make this landscape visible across all 399 (T, t) combinations.

**What to calculate** (grids with 21 temperatures × 19 time points):

For each (T, t) pair, using k_total(T) from Investigation 1:
```
[Toluene](T,t) = 2.0 × EXP(−k_total × t)
[ortho](T,t)   = 2.0 × (k₁'/k_total) × (1 − EXP(−k_total × t))
[para](T,t)    = 2.0 × (k₂'/k_total) × (1 − EXP(−k_total × t))
Conversion(T,t) = ([Toluene]₀ − [Toluene](T,t)) / [Toluene]₀
```

**Mass balance check:** Verify that $[Toluene](T,t) + [ortho](T,t) + [para](T,t) = 2.0 M$ at every grid point. Any deviation greater than 0.01% indicates a formula error. Fix it before building the economic grids — errors here propagate into revenue and profit.

Also plot concentration profiles vs. time at three temperatures (one low, one moderate, one near the safety limit) to see the characteristic kinetic behavior at different operating conditions.

---

#### Investigation 3: What batch conditions maximize daily profit within safe limits?

**Why this comes last.** The first two investigations gave us the chemistry. Now we combine it with the economics to answer the question that actually matters for plant design: given everything we know about selectivity, conversion, and costs, which (T, t) operating point makes the most money from one batch — while keeping the plant safe?

**The profit landscape.** Revenue per batch depends on how much ortho and para you produce, valued at their market prices. It is bounded above by the maximum possible conversion (when all toluene is consumed) and reduced by poor selectivity at high temperatures. Operating cost is a separate function that increases with both T and t regardless of what is happening chemically. Profit is the difference.

This creates a genuine two-dimensional optimum. Running too short gives low conversion and low revenue — the reactor never reached its potential. Running too long plateaus the revenue while cost keeps climbing — you are paying to run a reactor that has essentially finished its work. Running too hot increases costs and reduces selectivity (less ortho → lower revenue per mole converted). The sweet spot, within the safety constraint of T ≤ 420 K, is where these effects balance.

**What to calculate** (grids matching the concentration grids):

*Production per batch (in the 1,000 L reactor):*
```
ortho produced (tonne) = [ortho](T,t) × 1,000 L × 137.14 g/mol / 1,000,000
para produced  (tonne) = [para](T,t)  × 1,000 L × 137.14 g/mol / 1,000,000
```

*Revenue and cost per batch:*
```
Revenue_batch ($) = ortho_tonne × $18,500 + para_tonne × $2,400
Cost_batch ($)    = (200 + 50 × max(0, (T − 300) / 10)) × t / 60
```

*Daily profit (one batch per day, so profit per batch = daily profit):*
```
Profit_batch ($) = Revenue_batch − Cost_batch
```

**What to look for in the profit grid.** At very low T (300 K), profits will be small or negative — the reaction is too slow to generate enough product to cover even the modest operating cost. As T increases toward 380–420 K, profits rise because conversion improves significantly in a reasonable batch time. At each temperature, there is an optimal batch time: shorter than this leaves revenue on the table, longer than this pays operating cost for no meaningful additional yield. Above 420 K, you are in the unsafe operating region and those conditions should not be recommended regardless of the profit values shown.

---

### Stage 1 Summary: What Your Spreadsheet Produces

After completing the three investigations, your spreadsheet contains:
- A rate constant table (21 rows, one per temperature) with k₁, k₂, k_total, and S
- Four kinetic grids (21 × 19): [Toluene], [ortho], [para], Conversion
- Three economic grids (21 × 19): Cost per batch, Revenue per batch, Profit per batch
- An Arrhenius validation plot
- A mass balance confirmation

Export the full grid data as a long-format CSV for MATLAB. See the Implementation Guide for exact column names and export instructions.

---

### Stage 2: MATLAB Visualization

MATLAB's role is visualization only — it imports your pre-computed spreadsheet data and renders it as 3D surfaces. No calculations happen in MATLAB. See the Implementation Guide for complete import and plotting code.

**The three required plots, and what each one reveals:**

1. **Conversion vs. Temperature and Time** — shows the kinetic landscape. Where is conversion high? What combination of T and t is needed to achieve 90% conversion? This surface establishes the feasible region where the process is actually doing useful work.

2. **Cost per Batch vs. Temperature and Time** — shows the economic penalty landscape. This surface rises with both T and t and has no maximum within the grid — it just keeps increasing. Comparing it to the conversion surface makes the core tradeoff visible: conversion eventually plateaus while cost never does.

3. **Profit per Batch vs. Temperature and Time** — the primary optimization surface. This is where the chemistry and economics meet. The profit surface will show a ridge structure with a well-defined maximum somewhere within the safe operating region (T ≤ 420 K). Mark the optimal point with a star, annotate the T_opt and t_opt values, and draw the safety limit line at 420 K. This plot is the centerpiece of your process design recommendation.

---

## Visualization Requirements

Every submitted plot must include all of the following:

| Element | Requirement |
|---------|-------------|
| **Title** | Descriptive, states what is plotted (≥ 14 pt, bold) |
| **X-axis label** | "Time (min)" (≥ 12 pt) |
| **Y-axis label** | "Temperature (K)" (≥ 12 pt) |
| **Z-axis label** | Quantity with units, e.g. "Profit per Batch ($)" (≥ 12 pt) |
| **Colorbar** | Present on every plot, labeled with quantity and units |
| **Font size** | All text ≥ 12 pt (`set(gca,'FontSize',12)`) |
| **Grid** | `grid on` |
| **Shading** | `shading interp` |
| **View angle** | Explicitly set with `view([az, el])` to show landscape clearly |

The **profit plot** additionally requires:
- Optimal point marked with a distinct marker (e.g., black star `'k*'`)
- $T_{opt}$ and $t_{opt}$ annotated on the plot
- Contour labels if using `contourf`

**Figure captions** must stand alone. A reader should understand the figure without reading the surrounding text. Include: what is plotted, the key finding, and the optimal conditions (profit plot).

---

## What to Report

### Part 1: Arrhenius Analysis (in Excel)
- Table of k₁(T) and k₂(T) at five representative temperatures
- Arrhenius plot (ln k vs. 1000/T) with linear trendlines and R² values
- Discussion: which pathway is more temperature-sensitive, and why?
- Selectivity at 300 K and 420 K for your parameter set

### Part 2: Kinetic Profiles
- Concentration vs. time at three temperatures (low, mid, high) — same axes
- Explanation: why is selectivity constant with time?

### Part 3: Optimization (MATLAB surface plots)
- All three required plots with full visual requirements met
- Identification of optimal (T_opt, t_opt) with profit value
- Discussion of the profit landscape structure

### Part 4: Process Design Recommendation

Include this table in your report:

| Condition | T (K) | t (min) | Conversion | Selectivity | Revenue ($) | Cost ($) | Profit ($) |
|-----------|-------|---------|------------|-------------|-------------|----------|------------|
| Low T (300 K) | 300 | [your t_opt] | | | | | |
| Max safe T (420 K) | 420 | [your t_opt] | | | | | |
| Your optimum | [T_opt] | [t_opt] | | | | | |

Use the optimal batch time for each temperature (not arbitrary values).

**Sensitivity analysis:** How does profit per batch change if temperature shifts ±10 K from your optimum? What does this imply about how precisely the plant must control reactor temperature?

**Safety note:** Identify the conditions in your dataset where conversion is high AND temperature exceeds 420 K. What operating limits would you recommend, and why?

---

## Common Mistakes

### Unit Error (Most Common)
```excel
WRONG:  k = A × EXP(-45 / (8.314 × T))      ← Ea in kJ/mol — will give a huge wrong number
RIGHT:  k = A × EXP(-45000 / (8.314 × T))    ← Ea must be in J/mol
```

### Temperature in Celsius
```excel
WRONG:  k = A × EXP(-Ea / (8.314 × 25))      ← Celsius — always use Kelvin
RIGHT:  k = A × EXP(-Ea / (8.314 × 298))
```

### Mass Balance Check
Always verify at every (T, t): [Toluene](t) + [ortho](t) + [para](t) = 2.0 M (within 0.01%).
The exponential in your formula must use **k_total**, not k₁' or k₂' alone.

### Absolute References in Excel
When dragging formulas across a grid, use `$` to lock cells for rate constants and parameters. Missing `$` signs cause silent errors that only appear in the mass balance check.

### MATLAB Column Name Mismatch
`readtable` imports column names exactly as written in the CSV header. If your column is `Profit_batch` but your MATLAB code references `T.Profit`, you will get an error.

---

Questions? Read this README and the Implementation Guide first, then bring specific questions to class or office hours.
