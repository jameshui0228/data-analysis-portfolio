# 2027 KBO Free Agent Valuation & 10-Team Optimal Fit Matching (Dec 2026)

[한국어 사례 요약](kbo-2027-fa-optimal-fit-matching.ko.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)

## Overview

- **Question:** Immediately after Koo Ja-wook's 8-yr/30.8B KRW move to SSG and Won Tae-in's 4-yr/19.5B KRW Samsung extension (Dec 6, 2026), which of the remaining unsigned KBO free agents are genuinely undervalued, what are their fair prices after A/B/C grade compensation taxes, and which team-player matches maximize 2027 playoff and championship odds?
- **Data Scope:** `882,837` 3D tracked KBO pitches (`2023–2026`), ML `Stuff+`/`Location+`/`Pitching+`, Statiz 4-season records, and official Dec 2026 KBO FA grades & signed deals.
- **Role:** Solo author (`Changmin Heo / KU-SDA`) — 3D process diagnostics, multi-year NPV valuation, A/B/C grade compensation economics, Hungarian optimal linear assignment, 10,000-run 2027 Monte Carlo simulation, Matplotlib R&D charts, and 4-page print magazine PDF.

## Key Outcomes

- **3D Mispricing Discovery:** Ranked Park Dong-won (`C, B`, `86.9B KRW` fair value, `3.81` proj WAR) above Grade-A Hong Chang-ki (`82.3B` fair value / `55.3B` external ceiling due to `-5.7%p` `Zone Contact%` drop + `27.0B` A-grade tax). Uncovered Kwon Hee-dong (`+2.35 WAR` mispricing), Park Chi-guk (`29`, `Pitching+ 105.4`), and Kim Min-soo (`Pitching+ 110.8`) as bargains while flagging Han Seung-hyuk (`Pitching+ 90.6`) and KT's Grade-A outfielders as value traps.
- **Global Market Equilibrium (`linear_sum_assignment`):** Solved 80 team-player pairs under positional constraints — 5 optimal re-signings (LG Park/Hong, Hanwha Park Sang-won, NC Kwon, Doosan Jung) and 3 optimal transfers (Lotte Kim Ho-ryeong C, NC Kim Min-soo B, Kiwoom/NC Park Chi-guk B).
- **10,000-Run 2027 Monte Carlo:** LG retaining Park+Hong lifts Top-5 odds `42.5% → 73.2% (+30.8%p)`; Samsung replacing Koo Ja-wook with Park B + Kim Ho-ryeong C restores Championship odds `14.2% → 21.7% (+7.5%p)`; Lotte jumps `+31.6%p`, NC `+22.6%p`, Hanwha `+19.9%p`.

## Public Deliverables

- [Public Repository](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)
- [Korean Magazine Feature](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching/blob/main/ku_sda_2027_kbo_fa_optimal_fit.md) · [Print PDF (4p)](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching/blob/main/ku_sda_2027_kbo_fa_optimal_fit.pdf)
