# KBO 10-Day Minor-League "Reset" Demotion: Causal Inference & Regression to the Mean (2023–2026)

[한국어 사례 요약](kbo-demotion-causal-inference-2023-2026.ko.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026)

## Overview

- **Question:** Does optioning a slumping KBO hitter or struggling pitcher to the Futures League (2군) for a 10–25 day "reset" actually cause performance recovery, or is the observed rebound merely **Regression to the Mean**?
- **Data Scope:** `723,027` daily 1군/2군 roster rows (`633,491` regular-season rows), daily player game logs, and `882,837` 3D pitch-tracking records across 2023–2026.
- **Role:** Solo author (`Changmin Heo / KU-SDA`) — causal design, data engineering, 3D tracking integration, statistical validation, Matplotlib R&D figures, and publication magazine PDF.

## Methodology & Identification

1. **Institutional Validation:** Parsed `3,516` in-season demotion-and-return spells; verified a **26.4× institutional bunching spike** at KBO's mandatory 10-day re-registration rule (`Day 9: 15` → `Day 10: 396`), isolating `1,754` short-term reset spells (`10–25 days`: `918` pitchers, `836` hitters).
2. **Leakage-Free Leave-Out Matching:** Excluded `[demotion -21d, recall +21d]` when computing each player's baseline talent (`lo_w`, `lo_e`) so post-recall outcomes never contaminate matching covariates.
3. **1:3 Mahalanobis Nearest-Neighbor Matching + Event-Study (`t-2 → t+2`):** Matched slumping hitters (`wOBA < .280`, `N=119`) and struggling pitchers (`ERA >= 5.0`, `N=135`) to continuously active 1군 controls (`2,879` hitter / `904` pitcher candidates). All 5 hitter covariates reached `|SMD| <= 0.054`.
4. **Robustness & Process Verification:** Ran 13 subgroup, window (`14d/21d/30d`), and placebo (`1군 vs 1군`) checks plus month-adjusted 3D pitch-tracking DiD (`FF v50`, `Release Z`, `iVB`, `Zone%`, `CSW%`, `Chase%`, `Whiff%`, `Zone Contact%`).

## Key Results

- **Slumping Hitters (`N=119`):** Treated rebounded `.215 → .310` (`+0.095`), matched 1군 controls rebounded `.217 → .310` (`+0.093`). Net causal **`DiD = +0.002 wOBA` (`95% CI [-0.016, +0.020]`, `p = 0.827`)** — **97.9% Regression to the Mean**.
- **Struggling Pitchers (`N=135`):** Treated dropped `ERA 8.42 → 5.03` (`-3.40`), matched 1군 controls dropped `8.20 → 4.75` (`-3.45`). Net causal **`DiD = +0.06 ERA` (`95% CI [-0.59, +0.70]`, `p = 0.863`)** — **100.0% Regression to the Mean**.
- **3D Process Verification:** Both hitter cohorts rebounded via identical `BABIP` mean reversion (`+0.087 vs +0.097`) with null DiD on `Chase%`, `Whiff%`, and `Zone Contact%`. Even among fatigued pitchers (`FF v50` drop `>= 0.8 km/h`, `N=57`), matched velocity DiD was `+0.128 km/h` (`p = 0.426`).
- **Hidden Opportunity Cost:** Across `1,830` Futures League hitter call-ups (`21,762 PA`), first-10-day production averaged `.3065 wOBA` vs `.3181 wOBA` expected from retaining a slumping regular — costing **`-11.6p wOBA` (~`-0.36 runs`) per 10-day demotion**.

## Public Deliverables

- [Public Repository](https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026) (code, 7 verified CSV tables, JSON summary, 4 PNG+SVG R&D charts, Markdown, HTML, 5-page print PDF)
- [Korean Magazine Feature](https://github.com/jameshui0228/kbo-demotion-causal-inference-2023-2026/blob/main/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_2%EA%B5%B0%EC%9E%AC%EC%A0%95%EB%B9%84%EC%9D%B8%EA%B3%BC%EA%B2%80%EC%A6%95.md)
