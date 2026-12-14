# 33.7% Relegation Risk (61.4% With Injuries): How Manchester United Became Real Relegation Candidates

[한국어 사례](epl-manutd-carrick-pochettino-2026.ko.md) · [Series Part 2 (Dec 14 Sack Verdict)](epl-manutd-pochettino-verdict-2026.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026)

## Project Overview

- **Core Question:** How did Manchester United collapse from a 17-match, 12-win (`39 pts`) run to 3rd place in May 2026 into 19th in the Premier League (`11 pts`, `2W-5D-7L`) by GW14 in December 2026—and what separates regression, squad holes, and the 12-coach Carrick-to-Pochettino transition?
- **Data Scope:** All `57` Manchester United 2025/26–2026/27 match logs (`38` 25/26 EPL + `14` 26/27 EPL + `5` 26/27 UCL via ESPN Public Soccer API), Official Premier League FPL Opta player-match logs (`476` rows) & `380` fixtures, Football-Data.co.uk (`xG` cross-validated at `r = 0.9999`), `xgmind`, primary interviews across all `12` departed/incoming coaches, and Transfermarkt Nov 2026 valuations.
- **Role:** Solo Author (`Changmin Heo / KU-SDA`) — qualitative comparison of all 12 coaching staff (Carrick–Holland vs. Pochettino–Pérez), interval Opta `xGA` decomposition across 57 matches, 10,000x Poisson Monte Carlo audit & 240-fixture full-league relegation simulation, On/Off `xGA/90` lineup evaluation, 10,000x scoreline-controlled substitution bootstrap, 8 Matplotlib figures, and 13-page print PDF.

## Key Results

- **Top-`0.52%` 25/26 Bubble vs. Bottom-`8.57%` 26/27 Slump:** Across 10,000 Poisson simulations, Carrick's 25/26 run (`39 pts`) exceeded expected points (`26.20 xPts`, 90% CI `[18, 34]`) by `+12.80 pts` (`+9.63` goals — a 1-in-192 outlier). Conversely, 26/27's `11 pts` sit in the bottom `8.57%` vs. `17.63 xPts`: attack ranks 5th (`24.70 xG`), finishing ranks 18th (`-6.70 G−xG`), defense ranks 19th (`27.80 xGA`), and all 7 steepest YoY Opta `BPS/90` drops are defenders.
- **Left-Back Hole, 12-Coach Rule Clash & Substitution Timing Trap:** With Luke Shaw starting at LB (`7G`), Man Utd posts `xGA 1.50 · xGD +0.46` (`On -0.66 xGA/90`), whereas improvised LB starts by Dalot (`xGA 2.36`) and Martínez (`xGA 3.39`) collapse the defense; only `Santos + Tielemans` (`xGA 1.10 · xGD +0.93`) balanced midfield. Switching from Holland's mid-block offside line to Pochettino's "follow the runners" rule (confirmed by Luke Shaw on Sky Sports) spiked fast-break/through-ball concessions from `0% → 36.4%`, while a 52-match (`146` non-injury subs) bootstrap proved Carrick 26/27's trailing subs worked (`ΔNet +1.50, p = 0.013`)—the failure was late timing (`69.8'`) and defensive tied/leading subs (`ΔNet -0.92`).
- **Remaining 24-Match Relegation Odds (`33.7% → 3.0%`):** Simulating all `240` remaining 2026/27 EPL fixtures 10,000 times yields a `33.69%` relegation risk under status quo (`61.36%` if injuries worsen), `13.13%` under Pochettino 11v11 stabilization, and **`3.04%` (`51.5` expected pts, `47.8%` Top-10)** with a January specialist LB + pressing DM fix (`xGA 1.42`).

## Public Deliverables

- [Public GitHub Repository](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026)
- [Magazine Feature (Korean Markdown)](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026/blob/main/ku_sda_manutd_carrick_pochettino_2026.md) · [Print PDF (13p)](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026/blob/main/ku_sda_manutd_carrick_pochettino_2026.pdf)
