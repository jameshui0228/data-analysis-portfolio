# KBO Count Game Theory, Absorbing Markov Chain & 2D Optimal Pitch Surface (2023–2026)

**English** | [한국어](kbo-count-game-theory-2023-2026.ko.md) · [Back to Portfolio](../README.md)

## Overview

A quantitative game-theory and stochastic-modeling study analyzing **882,837 3D tracked KBO pitches** (`223,645` plate appearances; `55,832` `0-2` pitches) across 2023–2026 to evaluate pitch-location optimality and batter count strategy.

- **Public Repository**: [jameshui0228/kbo-count-game-theory-2023-2026](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)
- **Outputs**: KU-SDA magazine feature (Markdown + standalone HTML), 4-page print PDF report, 4 Matplotlib R&D figures (240-DPI PNG + SVG), verified JSON & 4 summary CSVs, and reproducible Python scripts.

## Core Analytical Findings

1. **12-State Absorbing Markov Chain (`(I - Q)^(-1) R`)**: Matches empirical KBO terminal `wOBA` across all 12 ball-strike states within `.0021` max error (`0-0 .330`, `0-2 .212`, `3-0 .567`, `3-2 .391`), quantifying single-pitch leverage from `94p` (`0-0`) to `690p` (`3-2`).
2. **0-2 Count U-Shaped Optimization & Fixed-Effects Proof**: KBO pitchers throw `54.4%` of `0-2` pitches `>10 cm` off the zone (`23.4%` `>30 cm`, where batters swing only `9.1%`, `wOBA = .2244`, `BB = 4.32%`). Optimal pitch location is the **`0–5 cm` tight shadow zone (`.1858 wOBA`)**. Controlling for **within-pitcher, pitch-type, and year fixed effects**, `0–5 cm` tight shadow outperforms `>30 cm` extreme waste by **`-0.0356 wOBA` (`t = -5.00, p = 0.000001`)**, and the Shadow-vs-Waste edge widened from `-8p` (2023 human) to `-21p` (2024–2026 ABS).
3. **Pitch-Type Stratification & Batter Game Theory**: The `0-2` waste penalty concentrates in **Fastballs (`+31p, p = 0.00001`)**, whereas **Breaking Balls** show near-zero penalty (`p = 0.68`). For batters, `0-0` and `2-0` Heart ambush yields **`+69.4p wOBA`**, while `3-0` creates a severe `+81p` (Heart) vs. **`-305p` (Ball)** asymmetry explaining why automatic take is a rational Nash equilibrium for average hitters.
4. **Repeatability & Counterfactual Value**: `0-2` Waste% is a repeatable habit (`YoY r = 0.480, p < 0.0001`), whereas single-season `0-2 wOBA` is sample noise (`r = 0.003`). Converting a team's `326` annual `>30 cm` waste pitches into tight shadow yields a theoretical ceiling of **`9.8 runs (~1.0 win/team-season)`**.

## Methods & Caveats
- **Methods**: Absorbing Markov Chains, Nadaraya-Watson 2D spatial kernel smoothing, Frisch-Waugh-Lovell fixed-effects regression, pitch-type stratification, Matplotlib R&D visualization.
- **Caveat**: Tracking coordinates alone cannot perfectly separate intentional waste pitches from command misses, so the `9.8-run` counterfactual is framed explicitly as an execution ceiling.
