# Implementation Guide — Module 6 Kinetics

## Workflow Overview

| Stage | Tool | What you do |
|-------|------|-------------|
| 1 | Excel | All kinetic and economic calculations |
| 2 | Excel → CSV | Export your full dataset in long format |
| 3 | MATLAB | Import CSV, create three surface plots |

MATLAB does **no calculations** — it only imports your data and produces plots.   However, if you are loving MatLab, feel free to do all of the grid calculations using arrays and vector ops (submit your code with your report).

---

## Part 1: Excel Calculations

### Layout Overview

Use the following block structure. Each calculation grid covers **21 temperatures × 19 time points** (rows = temperatures 300–500 K; columns = times 0–180 min).

| Block | Content |
|-------|---------|
| A | Rate constants vs. T — one row per temperature (21 rows) |
| B–E | Concentration/conversion grids — [Toluene], [ortho], [para], Conversion |
| F–H | Economic grids — Cost per batch, Revenue per batch, Profit per batch |

**Tip:** Put your Arrhenius parameters (A₁, A₂, Ea₁, Ea₂) in dedicated cells at the top of the sheet and reference them with absolute addresses (`$B$1`, etc.) throughout. This makes it easy to change parameters without hunting through formulas.

---

### Block A: Rate Constants vs. Temperature

One row per temperature. Enter T = 300 to 500 in steps of 10 K in column A, then fill these columns:

| Column | Header | Formula (row 2 shown) |
|--------|--------|----------------------|
| B | k₁ (L/mol/min) | `= [A1_cell] * EXP(-[Ea1_cell] / (8.314 * A2))` |
| C | k₂ (L/mol/min) | `= [A2_cell] * EXP(-[Ea2_cell] / (8.314 * A2))` |
| D | k₁' (min⁻¹) | `= B2 * 10` |
| E | k₂' (min⁻¹) | `= C2 * 10` |
| F | k_total (min⁻¹) | `= D2 + E2` |
| G | Selectivity | `= B2 / C2` |

Replace `[A1_cell]`, `[Ea1_cell]`, etc. with your absolute parameter cell references.

Fill down all 21 rows (T = 300 to 500 K).

**Sanity check on Block A:**
- k₁ should increase with temperature
- k₂ should increase faster than k₁ (because Ea₂ > Ea₁)
- Selectivity should **decrease** with increasing temperature

---

### Blocks B–E: Concentration and Conversion Grids

**Grid structure:** Row 1 = header (blank cell, then time values 0, 10, 20, …, 180). Column A = temperature values 300, 310, …, 500. Interior cells = calculated values.

For a cell at **row i** (temperature T) and **column j** (time t in minutes):

```excel
[Toluene](T,t) = 2.0 * EXP( -k_total(T) * t )
[ortho](T,t)   = 2.0 * (k1'(T) / k_total(T)) * (1 - EXP( -k_total(T) * t ))
[para](T,t)    = 2.0 * (k2'(T) / k_total(T)) * (1 - EXP( -k_total(T) * t ))
Conversion     = (2.0 - [Toluene](T,t)) / 2.0
```

**Using absolute/relative references to fill the grid efficiently:**

The formula for `[ortho]` in one cell looks like this (assuming k_total for row i is in column F of Block A, and the time header is in row 1):

```excel
= 2.0 * ($D_i / $F_i) * (1 - EXP(-$F_i * B$1))
```

- `$D_i` and `$F_i` — absolute row, relative column: stays on the correct temperature row as you drag across columns
- `B$1` — relative column, absolute row: stays on the time header row as you drag down

With this reference style, you can fill the entire 21×19 grid by dragging right once and down once from a single formula.

**Mass balance verification (do this before continuing):**

Add a check column to each grid row:
```excel
= [Toluene cell] + [ortho cell] + [para cell]
```
Every cell in this check column should equal exactly 2.0 (within Excel's floating-point precision). If any cell differs by more than 0.0001, you have a formula error — stop and fix it before building the economic grids.

---

### Blocks F–H: Per-Batch Economic Grids

The facility operates **one batch per day** in a **1,000 L reactor**. All economic calculations are per batch.

---

#### Block F: Cost per Batch

The operating cost to run a batch of duration `t` minutes at temperature `T`:

```
Operating rate ($/hr) = 200 + 50 × max(0, (T − 300) / 10)
Cost per batch ($)    = Operating rate × t / 60
```

In Excel, for row i (temperature T, with T value in column A) and column j (time t, with t value in row 1 header):

```excel
= (200 + 50 * MAX(0, ($A_i - 300) / 10)) * (B$1 / 60)
```

**Cost depends on both T and t.** Unlike selectivity, cost is not constant with time — a longer batch at high temperature costs more.

**Reference examples:**

| T | t | Cost |
|---|---|------|
| 300 K | 60 min | $200 |
| 350 K | 60 min | $450 |
| 400 K | 60 min | $700 |
| 420 K | 30 min | $400 |
| 420 K | 90 min | $1,200 |

---

#### Block G: Revenue per Batch

Compute the mass of each product produced in 1,000 L of reacted mixture:

```
ortho produced (tonne) = [ortho](T,t) × 1,000 L × 137.14 g/mol ÷ 1,000,000
para produced  (tonne) = [para](T,t)  × 1,000 L × 137.14 g/mol ÷ 1,000,000
```

Revenue per batch:
```
Revenue ($) = ortho_tonne × $18,500 + para_tonne × $2,400
```

Combined as a single Excel formula:

```excel
= ( [ortho_cell] * 1000 * 137.14 / 1000000 * 18500 )
+ ( [para_cell]  * 1000 * 137.14 / 1000000 * 2400  )
```

**Note:** The t = 0 column produces a divide-by-nothing issue (zero product at t = 0). Leave those cells blank or wrap in `IF(B$1 = 0, 0, ...formula...)`.

**Revenue sanity check:** Revenue should be zero at t = 0 and approach a plateau at long t for each temperature. The plateau value is higher at lower T (better selectivity → more ortho → higher revenue per mole converted).

---

#### Block H: Profit per Batch

```excel
= [Revenue_cell] - [Cost_cell]
```

**What the profit surface should look like:**

At low T: revenue is small because conversion is low (reaction too slow in 180 min) — profit is low or slightly negative.

At high T and short t: conversion is high but the batch cost is low because the run is short — but selectivity is lower, reducing revenue.

At high T and long t: conversion is complete, but the batch cost is very high for no additional revenue — profit falls.

**The optimum** lies at an intermediate (T, t) where the batch just approaches complete conversion at a cost that still leaves good profit. Within the safety constraint of T ≤ 420 K, your optimum should fall somewhere in the range of 380–420 K and 40–100 min, depending on your parameter set.

---

### Arrhenius Validation (2D plot in Excel)

Add two helper columns to Block A:
- `= 1000 / A2` (1000/T for the x-axis)
- `= LN(B2)` and `= LN(C2)` (ln k₁ and ln k₂)

Create a scatter chart with both ln(k) series plotted vs. 1000/T. Add linear trendlines to each series and display R². Both R² values must exceed 0.99. Include this as Figure 1 in your report.

---

### Pre-Export Quality Checklist

Before exporting, verify all of the following:

- [ ] Mass balance: [Toluene] + [ortho] + [para] = 2.000 M everywhere
- [ ] Selectivity is **constant across all time points** at a given temperature (check one full row)
- [ ] Revenue is zero at t = 0 for all temperatures
- [ ] Cost is zero at t = 0 for all temperatures
- [ ] At T = 300 K and t = 180 min, conversion should be well below 50% (reaction is slow at 300 K)
- [ ] At T = 420 K and t = 60 min, conversion should exceed 90%
- [ ] Profit has a clear maximum somewhere in the 360–440 K, 30–100 min region

If any of these fail, find and fix the error before exporting.

---

## Part 2: CSV Export

MATLAB will import your data in **long (tidy) format**: one row per (Temperature, Time) combination. You will have 21 × 19 = **399 data rows** plus one header row = 400 lines total.

### Required Columns

Create a new sheet named `MATLAB_Export` with these exact column headers in row 1:

```
Temperature_K  |  Time_min  |  Toluene_M  |  Ortho_M  |  Para_M  |  Conversion  |  Selectivity  |  Cost_batch  |  Revenue_batch  |  Profit_batch
```

Use underscores, not spaces. MATLAB will import these as column names exactly.

### Building the Long-Format Table

The easiest approach: create two index columns, then use `INDEX/MATCH` to pull from your grids.

Column A: Temperature_K — list all (T, t) combinations:
- Rows 2–20: T = 300, t = 0, 10, 20, …, 180 (19 rows)
- Rows 21–39: T = 310, t = 0, 10, …, 180
- Continue through T = 500 K

Column B: Time_min — the corresponding time for each row.

Then for each other column, use `INDEX/MATCH` or direct cell references to pull the corresponding value from your calculation grids.

Alternatively, manually copy-paste each grid (transposing if needed) and stack them. The formula approach is less error-prone for a grid this size.

### Save as CSV

**File → Save As → CSV UTF-8 (Comma delimited) (.csv)**

Name the file: `kinetics_data_YourName.csv`

After saving, open the file in a text editor and confirm:
- Header row is present
- No `#DIV/0!` or `#VALUE!` errors visible
- File has exactly 400 lines (1 header + 399 data rows)

---

## Part 3: MATLAB Visualization

### 3.1 Import and Reshape

```matlab
%% =========================================================
%  Module 6: Kinetics Optimization — MATLAB Visualization
%  Replace 'kinetics_data_YourName.csv' with your filename
%% =========================================================

%--- Import the CSV ---
data = readtable('kinetics_data_YourName.csv');

%--- Extract axis values ---
T_vals = unique(data.Temperature_K);   % 21 values: 300, 310, ..., 500
t_vals = unique(data.Time_min);        % 19 values: 0, 10, ..., 180
nT = length(T_vals);   % 21
nt = length(t_vals);   % 19

%--- Sort rows before reshaping ---
% Sorting ensures the reshape fills in the correct (T,t) order.
data = sortrows(data, {'Temperature_K', 'Time_min'});

%--- Reshape each column into a [nT × nt] grid ---
% After sorting: first 19 rows = T=300 for all t, next 19 = T=310, etc.
% reshape(col, nt, nT) gives [nt × nT]; transpose to get [nT × nt].
conv_grid    = reshape(data.Conversion,    nt, nT)';
cost_grid    = reshape(data.Cost_batch,    nt, nT)';
revenue_grid = reshape(data.Revenue_batch, nt, nT)';
profit_grid  = reshape(data.Profit_batch,  nt, nT)';

%--- Coordinate grids for surf/contourf ---
[t_grid, T_grid] = meshgrid(t_vals, T_vals);   % both [nT × nt]
```

> **If your reshape looks wrong** (surface has wrong shape or values), check that:
> - `nT = 21` and `nt = 19` (not swapped)
> - `sortrows` ran before the `reshape` calls
> - Your CSV has exactly 399 data rows

---

### 3.2 Plot 1 — Conversion Surface

```matlab
figure('Position', [100 100 750 520]);

surf(t_grid, T_grid, conv_grid);
shading interp                               % required — smooth color gradient
colormap(parula)

cb = colorbar;
cb.Label.String   = 'Conversion (fraction)';  % required — label with units
cb.Label.FontSize = 12;

xlabel('Time (min)',       'FontSize', 12)    % required
ylabel('Temperature (K)',  'FontSize', 12)    % required
zlabel('Conversion',       'FontSize', 12)    % required for surf

title('Toluene Conversion vs. Temperature and Batch Time', ...
      'FontSize', 14, 'FontWeight', 'bold')   % required — descriptive

view([-40, 28])   % adjust to show your landscape clearly
grid on           % required
set(gca, 'FontSize', 12)   % required — minimum font size

camlight('headlight');
lighting gouraud;

saveas(gcf, 'conversion_surface.png')
```

**What to look for:** Conversion should be high at high T for all t, and high at low T only for long t. The surface increases monotonically in both T and t (conversion cannot decrease).

---

### 3.3 Plot 2 — Cost per Batch Surface

```matlab
figure('Position', [100 100 750 520]);

surf(t_grid, T_grid, cost_grid);
shading interp
colormap(hot)

cb = colorbar;
cb.Label.String   = 'Cost per Batch ($)';
cb.Label.FontSize = 12;

xlabel('Time (min)',            'FontSize', 12)
ylabel('Temperature (K)',       'FontSize', 12)
zlabel('Cost per Batch ($)',    'FontSize', 12)

title('Operating Cost per Batch vs. Temperature and Batch Time', ...
      'FontSize', 14, 'FontWeight', 'bold')

view([-40, 28])
grid on
set(gca, 'FontSize', 12)

saveas(gcf, 'cost_surface.png')
```

**What to look for:** Cost increases with both T (higher rate) and t (longer run). At t = 0 the cost is zero. Unlike the conversion surface, cost keeps rising with t even after conversion plateaus — this is what creates the profit optimum.

---

### 3.4 Plot 3 — Profit per Batch Surface (with Optimal Point)

This is your primary optimization figure. The marked optimal point is **required**.

```matlab
figure('Position', [100 100 750 520]);

surf(t_grid, T_grid, profit_grid);
shading interp
colormap(turbo)

cb = colorbar;
cb.Label.String   = 'Profit per Batch ($)';
cb.Label.FontSize = 12;

xlabel('Time (min)',             'FontSize', 12)
ylabel('Temperature (K)',        'FontSize', 12)
zlabel('Profit per Batch ($)',   'FontSize', 12)

title('Profit per Batch vs. Temperature and Batch Time', ...
      'FontSize', 14, 'FontWeight', 'bold')

view([-40, 28])
grid on
camlight('headlight');
lighting gouraud;
set(gca, 'FontSize', 12)

%--- Find and mark the optimal point ---
% Note: restrict to the safe operating region (T ≤ 420 K) before
% finding the optimum, as higher temperatures carry TNT formation risk.
safe_mask = T_grid <= 420;                         % logical mask [nT × nt]
profit_safe = profit_grid;
profit_safe(~safe_mask) = NaN;                     % exclude unsafe region

[max_profit, idx] = max(profit_safe(:), [], 'omitnan');
[row_opt, col_opt] = ind2sub(size(profit_safe), idx);
T_opt = T_vals(row_opt);
t_opt = t_vals(col_opt);

hold on
plot3(t_opt, T_opt, max_profit + 50, ...          % +50 lifts marker above surface
      'k*', 'MarkerSize', 16, 'LineWidth', 2.5)   % required — mark optimum

text(t_opt + 4, T_opt + 3, max_profit * 1.04, ...
     sprintf('Optimum\nT = %.0f K\nt = %.0f min\nProfit = $%.0f', ...
             T_opt, t_opt, max_profit), ...
     'FontSize', 11, 'FontWeight', 'bold', 'Color', 'k')
hold off

fprintf('Safety-constrained optimum: T = %.0f K, t = %.0f min, Profit = $%.0f\n', ...
        T_opt, t_opt, max_profit)

saveas(gcf, 'profit_surface.png')
```

> **Safety note in the code:** The `safe_mask` above restricts the optimum search to T ≤ 420 K. You should still plot the full T range (300–500 K) so readers can see what the surface looks like beyond the safety limit — but your recommended operating point must be within the safe region.

---

### 3.5 Optional: Contour Plot Version of Profit

A contour map can be easier to read for identifying exact optimal (T, t) values.

```matlab
figure('Position', [100 100 700 520]);

[C, h] = contourf(t_grid, T_grid, profit_grid, 20);
clabel(C, h, 'FontSize', 9)     % required if using contourf
colormap(turbo)

cb = colorbar;
cb.Label.String   = 'Profit per Batch ($)';
cb.Label.FontSize = 12;

xlabel('Time (min)',      'FontSize', 12)
ylabel('Temperature (K)', 'FontSize', 12)
title('Profit per Batch Contour Map', ...
      'FontSize', 14, 'FontWeight', 'bold')

grid on
set(gca, 'FontSize', 12)

% Add safety boundary line at 420 K
hold on
yline(420, 'r--', 'LineWidth', 2, 'Label', 'T = 420 K safety limit', ...
      'LabelHorizontalAlignment', 'left', 'FontSize', 11)

% Mark optimal (safe) point
plot(t_opt, T_opt, 'k*', 'MarkerSize', 16, 'LineWidth', 2.5)
text(t_opt + 3, T_opt + 4, ...
     sprintf('T_{opt} = %.0f K\nt_{opt} = %.0f min', T_opt, t_opt), ...
     'FontSize', 11, 'FontWeight', 'bold')
hold off

saveas(gcf, 'profit_contour.png')
```

---

### 3.6 Common MATLAB Errors

| Error message | Likely cause | Fix |
|---------------|-------------|-----|
| `Unrecognized variable name 'Cost_batch'` | Column name in CSV header doesn't match | Open CSV, check exact header; update MATLAB reference |
| Surface looks flat or all one color | Values are nearly constant | Check Excel formulas — likely a unit error (kJ vs J) |
| `Matrix dimensions must agree` | Reshape dimensions swapped | Confirm `nT=21`, `nt=19`; check sort ran before reshape |
| Marker appears below the surface | Z-offset too small | Increase the `+50` offset in `plot3` |
| Safety limit line doesn't appear | `yline` before `hold on` | Move `hold on` before `yline` |

---

## Visual Elements Checklist

Before submitting, check every plot against this list:

**All three plots:**
- [ ] Descriptive title (≥ 14 pt, bold)
- [ ] X-axis label: "Time (min)", ≥ 12 pt
- [ ] Y-axis label: "Temperature (K)", ≥ 12 pt
- [ ] Z-axis label with units (surface plots), ≥ 12 pt
- [ ] Colorbar with label and units
- [ ] `shading interp` (no blocky patches)
- [ ] `grid on`
- [ ] All tick text ≥ 12 pt (`set(gca,'FontSize',12)`)
- [ ] View angle shows landscape clearly

**Profit plot additionally:**
- [ ] Safety-constrained optimal point marked with star
- [ ] T_opt and t_opt annotated
- [ ] Safety limit line shown (contour version)
- [ ] Contour labels present (if using `contourf`)

**Report:**
- [ ] Every figure has a complete, standalone caption
- [ ] Profit caption explicitly states T_opt, t_opt, and profit value
- [ ] Summary table includes the constrained and unconstrained optimal conditions
