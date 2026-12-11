# How an Attacking Zealot Built the EPL's #2 Defense: Roberto De Zerbi's Tottenham 2.0

[한국어 사례](epl-tottenham-de-zerbi-2026.ko.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026)

## Project Overview

- **Core Question:** How did ultra-attacking tactician Roberto De Zerbi build the Premier League's #2 defense (`14.87 xGA`) paired with its #15 attack (`18.50 xG`), and how much of Tottenham's flip from winless GW1–6 (`3 pts`, `0.50 PPG`) to surging GW7–14 (`17 pts`, `2.12 PPG`, `4` clean sheets) reflects true structural evolution versus schedule/red-card noise?
- **Data Scope:** `115` De Zerbi career matches at Brighton & Marseille (`xgmind`), all `67` Tottenham 2025/26–2026/27 raw ESPN match JSONs (`52` EPL + `15` cup/UCL, including **`370` exact `(x, y)` 2D shot coordinates**), `565` Official Premier League FPL Opta player-match logs & `380` fixtures (`r = 0.9984 / 0.9996` cross-validated), and 2026 primary interviews.
- **Role:** Solo Author (`Changmin Heo / KU-SDA`) — qualitative dissection of De Zerbi's tactical philosophy & hybrid coaching staff, 136-match career benchmark, 3-layer red-card/SOS-adjusted shift audit, 370-shot 2D spatial pitch maps, 15-min interval Opta `xGA` telescoping, lineup gravity/On-Off analysis, 10,000x Poisson Monte Carlo Top-4 & Dec 5-match gauntlet simulations, 8 Matplotlib figures, and 12-page print PDF.

## Key Results

- **Breaking a 115-Match `xGA` Floor (`1.37–1.49 → 0.78–0.79`):** Across four seasons at Brighton (`1.41`, `1.49`) and Marseille (`1.37`, `1.40`), De Zerbi never posted an `xGA` below `1.37`. Retaining set-piece specialist Andreas Georgson and GK coach Fabian Otte, adding Brighton assistant Andrew Crofts, rebuilding a `£330M` spine (`Kinský–Van Hecke–Van de Ven–Tonali–Mateus Fernandes–Robertson`), and flexing from `79.4%` possession (Palace) to `38.9%` (`1.52 vs 0.92 xG` vs #1 Arsenal) drove `xGA` down to `0.78` (25/26 rescue) and `0.79` (GW7–14; `0.85` across all 13 matches post-GW1).
- **3-Layer Shift Audit & 370 Real 2D Shot Coordinates:** Excluding Opening Day Brentford (`3.87 xGA`), GW2–6 already produced `+0.27 xGD` under a bottom-`6.18%` Monte Carlo luck curse (`3 pts` vs `7.85 xPts`). Stripping out both early-red wins (`13'`, `12'`) and both `4-3-3` experiments (`-0.79 xGD`), Spurs' pure 11v11 `4-2-3-1` matches (Chelsea, Ipswich, Arsenal) posted **`SOS-Adj xGD +1.06`** (`1.64 xG / 0.62 xGA`), while 2D coordinates confirm shots inside the box rose `53.6% → 61.6%` and opponent shots dropped `14.5 → 9.2/G` (`-37%`).
- **Solanke Gravity, 15-of-18 Squad Surge & `73.6%` UCL Equation:** With Solanke starting (`8G`), team `xG` hits `1.72` (`+0.96 xGD`; `+1.28` with Kudus), versus `0.83 xG` (`-0.15 xGD`) in 5 games with Marmoush forced as lone #9—explaining why **15 of 18 players improved YoY Opta `BPS/90`** (every defender & GK rose) while Marmoush alone fell (`-7.2`). With Maddison (`33.6 BPS/90`, #1) and 18yo Luca Williams-Barnett (`30.1`, #2; `0.56 xGI/90`, #1) unlocking open-play box goals, 10,000x simulations lift Spurs' Top-4 (UCL) odds from `14.0%` (season avg) to `42.7%` (GW7–14 form) and **`73.6%` (`67.3 pts`, `#3`)** with a January clinical #9 upgrade.

## Public Deliverables

- [Public GitHub Repository](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026)
- [Magazine Feature (Korean Markdown)](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026/blob/main/ku_sda_tottenham_de_zerbi_2026.md) · [Print PDF (12p)](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026/blob/main/ku_sda_tottenham_de_zerbi_2026.pdf)
