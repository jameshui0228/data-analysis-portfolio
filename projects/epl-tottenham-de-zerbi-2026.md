# How an Attacking Zealot Built the EPL's #2 Defense: Roberto De Zerbi's Tottenham 2.0

[한국어 사례](epl-tottenham-de-zerbi-2026.ko.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026)

## Project Overview

- **Core Question:** How did ultra-attacking tactician Roberto De Zerbi build the Premier League's #2 defense (`14.87 xGA`) paired with its #15 attack (`18.50 xG`), does Tottenham's flip from winless GW1–6 (`3 pts`) to surging GW7–14 (`17 pts`) survive strict Pure 11v11 / SOS controls, and what tactical bottlenecks and match-by-match adjustments matter most for practitioners entering the Dec 14–Jan 3 five-match gauntlet?
- **Data Scope:** `115` De Zerbi career matches at Brighton & Marseille (`xgmind`, Brighton 22/23 `20G` from coverage start), all `67` Tottenham 2025/26–2026/27 raw ESPN match JSONs (52-match EPL build-up fingerprint, **`370` exact `(x, y)` 2D shot coordinates**, **`150` assisted-shot key-pass chains**), `565` Official Premier League FPL Opta player-action logs (`r = 0.9984 / 0.9996` cross-validated), and 2026 primary interviews.
- **Role:** Solo Author (`Changmin Heo / KU-SDA`) — qualitative synthesis of De Zerbi's philosophy & hybrid staff, 52-match build-up & shot-suppression fingerprint, de-confounded Pure 11v11 / Leave-Spurs-Out SOS / 10,000x permutation test (`p = 0.109`), 370-shot 2D spatial pitch mapping, 150-chain feeder audit, Opta 18-player practitioner role matrix, 5-match pre-match opposition playbook, 10,000x Poisson Monte Carlo UCL simulations, 8 Matplotlib figures, and 13-page print PDF.

## Key Results

- **Breaking a 115-Match `xGA` Floor (`1.37–1.49 → 0.78–0.79`) & 52-Match Build-Up Fingerprint:** Across four seasons at Brighton and Marseille, De Zerbi never dipped below `1.37 xGA`. At Spurs, his `xGA` plunged to `0.78–0.79` (`0.85` post-GW1) while halving long-ball share (`Tudor 15.1% → De Zerbi 26/27 7.5%`), cutting crosses per 100 passes (`4.94 → 3.47`), and crushing opponent shot quality (`Opp xG/Sh`) by **`-41%` (`0.139 → 0.082`)** alongside chameleon switches (`79.4%` poss / `5` clearances vs Palace; `38.9%` / `25` clearances vs #1 Arsenal).
- **Honest De-Confounded Audit (`p = 0.109`) & 370-Shot Aerial Warning:** Removing GW1 Brentford (`3.87 xGA`) and both early-red wins (`GW9 13'`, `GW12 12'`) narrows GW2–6 (`+0.16`) vs GW7–14 Pure 11v11 (`+0.22`) to `+0.06` (`p = 0.109`); the true divide is **Pure 11v11 `4-2-3-1` (`SOS-Adj +1.06`) vs `4-3-3` (`-0.70`)**. Meanwhile 370 2D shots show median attack distance shrinking `18.5m → 16.7m` and fast-breaks rising `0 → 3`, **but Pure 11v11 opponent set-piece (`19.4% → 27.7%`) and header share (`11.3% → 24.6%`) more than doubled**.
- **Pure 11v11 Lineups, ‘Through-Ball Desert’ (`3/150`), 5-Match Playbook & `73.6%` UCL Path:** Under Pure 11v11 controls, Solanke+Kudus (`1.67 xG / +0.93`), Solanke (`1.49 / +0.62`, `2.22 CBI/90` = 10× Marmoush), and Udogie (`+0.70`) outstrip Marmoush lone #9 (`0.83 / -0.15`), though Marmoush's `Threat/90` doubled (`14.4 → 27.2`) in GW7–14 once freed. Only `3/150` (`2.0%`) assisted shots were through-balls (with CB Van Hecke `#4` at `12` open-play key passes, Mateus Fernandes leading tackles `3.76/90` + `#3` creativity `31.7`, and 18yo Williams-Barnett `#1` threat `48.8/90`). 10,000x simulations lift Top-4 odds from `14.0% → 42.7% → 73.6%` (`67.3 pts`, `#3`) with a January #9, paired with a match-by-match Dec 14–Jan 3 playbook (`8.16 / 15 xPts`).

## Public Deliverables

- [Public GitHub Repository](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026)
- [Magazine Feature (Korean Markdown)](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026/blob/main/ku_sda_tottenham_de_zerbi_2026.md) · [Print PDF (13p)](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026/blob/main/ku_sda_tottenham_de_zerbi_2026.pdf)
