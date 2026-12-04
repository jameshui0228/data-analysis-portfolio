# Samsung Lions FA Valuation & 2027 Monte Carlo Simulation (2023–2026 KBO)

**English** | [한국어](samsung-lions-fa-valuation-2026-2027.ko.md) · [Back to Portfolio](../README.md)

## Overview

A front-office R&D and editorial data-journalism case study evaluating Samsung Lions' twin free-agency dilemma (**Won Tae-in** and **Gu Ja-wook**) using **882,837 3D tracked pitches**, **226,819 plate appearances**, and **574 team game logs** across the 2023–2026 KBO regular seasons.

- **Public Repository**: [jameshui0228/samsung-lions-fa-valuation-2026-2027](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027)
- **Outputs**: KU-SDA magazine feature (Markdown + responsive HTML), 5-page print PDF report, 4 publication-grade SVG/PNG charts, verified JSON & 4 UTF-8-SIG summary CSVs, and reproducible Python scripts.

## Core Analytical Findings

1. **Mirror-Image Market Mispricing (`xERA` / Empirical-Bayes `xwOBA`)**:
   - **Won Tae-in** posted a surface `ERA 4.52 / WAR 3.36` in 2026 due to a `#4/41` unlucky `.347 BABIP`, even though **7 underlying 3D/process metrics hit 4-year highs** (`FF v50 144.93 km/h`, `iVB 10.71"`, `Edge% 36.5%`, `Whiff% 21.0%`, `CH Whiff% 32.5%`, `K% 18.5%`, `HR% 0.95%`). Process `xERA 3.56` (`OLS R² = 0.620`) and `FIP 3.46` lifted him to `2026 xWAR 4.31` and `2027 projected xWAR 4.61`.
   - **Gu Ja-wook** achieved genuine plate-discipline improvement (`Chase% 33.2% → 26.3%`, `BB% 13.3%`) alongside a league-high **`.415 BABIP` (#1/95, `+65p` overheat)**. Stripping BABIP inflation yields `xwOBA .412`, `2026 xWAR 4.33`, and `2027 projected xWAR 4.58` — virtually identical to Won Tae-in.
2. **10D / 14D PCA Vector Embeddings & Clone Search**:
   - **Gu Ja-wook** ranks **#18/125 (Top 14.4% uniqueness)** in 10D batter space (`3-NN = 2.41` vs. median `1.70`) with park neutrality (`LaPak .422 vs. Away .421`) and clones consisting exclusively of foreign/star rivals (`Song Sung-mun`, `Rojas`, `Diaz`, `Austin`).
   - **Won Tae-in** has **5 foreign starters among his 7 nearest clones** in 14D starter space (`Hernandez`, `Wilkerson`, `Elias`, `Cuevas`, `Reyes`), plus `3.47 cm` release tunneling (`#4 KBO`) and LaPak immunity (`.302 < .320`).
3. **Hidden Externalities & Caveated Causal Checks**:
   - **ABS Elevator**: Samsung leads KBO at **`6.76%`** consecutive `|Δsz_top| ≥ 12 cm` jumps (4.3× #2 SSG `1.59%`). Following `Kim Ji-chan`/`Kim Seong-yun`, `Gu`/`Diaz` BB% rose `7.1% (2023 human) → 12.6% (2024–2026 ABS, p = 0.089)`.
   - **Controlled Absence OLS (`N = 430G`)**: Controlling for year FE, home/away, and opponent season win%, Gu's presence associates with `+1.53 RS/G (p = 0.0035)` and `+18.5%p Win% (p = 0.0118)`, with teammate wOBA dropping `-16p` in 54 absent games (`Kim Young-woong -76p`, `Kim Seong-yun -44p`, `Diaz -36p`) — carefully separated from direct `xWAR` to avoid slump confounding.
4. **10,000-Run 2027 Monte Carlo Decision Blueprint (`R² = 0.832, RMSE = 4.22W`)**:
   - Both retained: **79.9W (`90.6%` Top-5)** | Both depart (no replacement): **72.3W (`39.6%` Top-5)** | Both depart + Moneyball aggregate rebuild (`+7.8 WAR`: internal growth + LaPak-immune SP + road-OBP OF + Diaz 3rd-spot ABS Elevator inheritance): **78.7W (`85.8%` Top-5, `28.7%` Top-2)**.

## Methods & Validation Scope
- **Tools**: Python, Pandas, NumPy, SciPy, scikit-learn (PCA/kNN), statsmodels (OLS), Chrome Headless + PyMuPDF editorial chart/PDF rendering.
- **Limitations**: Raw proprietary pitch-tracking records are excluded from public redistribution; observational absence regressions are explicitly separated from individual WAR projections.
