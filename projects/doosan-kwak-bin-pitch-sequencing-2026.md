# Bin Kwak (2026) Pitch Sequencing, 150ms 3D Tunneling & Catcher Confounding Forensics

[한국어 사례](doosan-kwak-bin-pitch-sequencing-2026.ko.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026)

## Project Overview

- **Core Question:** Why did Doosan Bears ace Bin Kwak's identical `154 km/h` 4-seam fastball generate a `34.7%` whiff rate after curveballs yet collapse to `13.4%` whiff and `46.4%` BIP hit rate after cutters — and was his `.235` wOBA with rookie catcher Jun-ho Yun a genuine "catcher effect" or time confounding?
- **Data Scope:** Full 2026 KBO regular-season 3D pitch tracking (`221,606` pitches / `56,730` PA), Bin Kwak's 27 starts (`161.0 IP`, `2,664` pitches, `647` PA, `2,015` sequential transitions), KBO-wide sequential 4-seam benchmark (`56,661` pitches), and Statiz starting catcher lineup logs.
- **Role:** Solo Author (`Chang Min James Hui / KU-SDA`) — empirical count-state Run Value (`RV/100`) estimation, confounding-controlled OLS & Fisher/Welch tests, 3D kinematics at the `150ms` decision point (`y = 23.8 ft`), 19-sequence Markov transition audit, 10,000-run permutation test, Empirical-Bayes counterfactual simulation, 4 PNG/SVG charts, web preview HTML, and 6-page print PDF.

## Key Results

- **Catcher Illusion Debunked (`p = 0.758`):** Naive splits suggested rookie Jun-ho Yun (`18 GS, .235 wOBA`) vastly outperformed veteran Eui-ji Yang (`5 GS, .283 wOBA`). Controlling for chronological confounding (Yun caught 13 consecutive second-half starts) erased the gap completely in the shared first half (`Yang .283 vs. Yun .286`, Welch `p = 0.9555`; controlled OLS Yun coef `+0.019, p = 0.758`). The real inflection occurred within the Yun–Kwak battery from 1H to 2H (`BB% 12.2% → 4.2%`, Fisher `p = 0.0042`; Shannon entropy `1.974 → 2.110 bits`).
- **3D Tunneling & Markov Run Value Extremes:** Across all 19 major 2-pitch sequences (`n ≥ 35`), **`Cutter → Changeup`** ranked **#1 (`RV/100 -4.98`, vs. LHB `-5.20 · 46.4%` Whiff · `43.2%` CSW)** by pairing the tightest `150ms` tunnel (`23.1 cm`) with opposite-direction plate split (`49.3 cm`, **`2.13x`** separation ratio #1). Against RHB, **`Slider → 4-Seam`** ranked **#2 (`-4.54`, vs. RHB `-5.38 · 17.9%` BIP Hit · `0 HR`)**.
- **Universal Timing-Priming Trap (`p = 0.0057`) & 2027 Counterfactual:** **`Cutter → 4-Seam` (`n = 122`)** ranked dead last (`#19/19`, **`RV/100 +2.82`**, 10k-permutation `p = 0.0057`; `13.4%` Whiff vs. `Curve → FF 34.7%`, `p = 0.0036`; `46.4%` BIP Hit vs. rest `25.2%`, `p = 0.0370`), and the same timing-priming penalty appeared across all `56,661` KBO sequential fastballs (`p = 0.0493`). Reallocating 80% (`98 pitches`) projects **`2.94` runs saved (`ERA -0.16 → 2.08`)** under conservative Empirical-Bayes shrinkage (`N_0 = 100`) and **`6.05` runs saved (`ERA -0.34 → 1.90`)** under observed 2026 Run Values.

## Public Deliverables

- [Public GitHub Repository](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026)
- [Magazine Feature (Korean Markdown)](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026/blob/main/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EC%9B%90%EA%B3%A0_%EA%B3%BD%EB%B9%88%EB%B3%BC%EB%B0%B0%ED%95%A9%EC%8B%9C%ED%80%80%EC%8B%B1.md) · [Print PDF (6p)](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026/blob/main/%EC%B2%A8%EB%B6%80%EC%9E%90%EB%A3%8C_CMS/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EA%B3%BD%EB%B9%88%EB%B3%BC%EB%B0%B0%ED%95%A9%EC%8B%9C%ED%80%80%EC%8B%B1.pdf)
