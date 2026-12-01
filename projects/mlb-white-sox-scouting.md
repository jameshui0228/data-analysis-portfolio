# MLB Macro Trends & Chicago White Sox Target Scouting

[Portfolio](../README.md) · [한국어](mlb-white-sox-scouting.ko.md)

**Project type:** Analytical scouting pipeline & editorial deliverable (KU-SDA & NON-PRO LOG)<br>
**Status:** Completed November–December 2026; public-data quantitative screening, not official club advice<br>
**Explore:** [Repository](https://github.com/jameshui0228/mlb-white-sox-scouting) · [Integrated Strategy Report (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_2027_acquisition_strategy_integrated_report.pdf) · [15-Min Presentation (PPTX)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/presentation_and_magazine/%EC%8B%9C%EC%B9%B4%EA%B3%A0_%ED%99%94%EC%9D%B4%ED%8A%B8%EC%82%AD%EC%8A%A4_2027_%EC%8A%A4%EC%B9%B4%EC%9A%B0%ED%8C%85_15%EB%B6%84%EB%B0%9C%ED%91%9C.pptx) · [5-Page Executive Brief (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/executive_scouting_brief_5p.pdf)

## The Question

How can a mid-payroll MLB club identify undervalued external talent that directly solves structural roster bottlenecks rather than chasing expensive surface-level stats?

Starting from **~2.77M Statcast pitches (2023–2026)**, this project links league-wide pitching and hitting shifts to a 360-degree audit of the **Chicago White Sox (CWS)** and narrows **1,213 MLB + Triple-A pitchers** down to one primary acquisition target with an actionable Pitching Lab remodel plan and front-office `20–80` scouting evaluation.

## Outcomes

- **MLB Macro Study (2.77M pitches, 2,084 pitcher-seasons):** Quantified standalone horizontal breaker decay (`Slider -58.1%`, `Sweeper -48.3%` in `RV/100`) vs. vertical-plane separation (`Sinker +0.359`, `Splitter +0.230`; pairing sweepers with vertical tunneling shifted `RV/100` from `-0.238` to `+0.429`).
- **CWS Structural Deficit Audit:** Diagnosed MLB-worst starter workload (`674.2 SP IP`, 30th) driving MLB-highest bullpen fatigue (`766.0 RP IP`), near-absent splitters (`0.71%`), `-23 BAA` catcher blocking risk, and `+12 OAA` infield defense strength at Rate Field (`HR PF 104`).
- **4-Stage Domain-Adapted Screening (`1,213 → 156 → 3 → 1`):** Combined Empirical Bayes stabilization, dual supervised ML (`Model A` physics `Stuff+` `R² = 71.4%`; `Model B` out-of-time `t → t+1` run-prevention regression), unsupervised `GMM` archetype clustering, `TOPSIS`, and `0-1 ILP` role optimization to isolate **RHP Wilber Dotel (PIT, age 24)** as the primary buy-low target (`4.46` surface ERA vs. `3.22 MLB FIP` / `3.81 xERA`, `98.3 mph` FF, `111.5 Stuff+` SSW slider, `$0.80M`, 6 control years, 2 minor-league options).
- **Front-Office Standard & Outreach:** Built a 1-page blank scouting form (`A1–D` 10-point Role Probability + compact `PRES/FUT` `20–80` scale) refined after coffee-chat feedback from an active MLB (Arizona Diamondbacks) scout, alongside an integrated PDF report, 15-minute presentation deck, and `ku-sda.com` magazine feature.

![Wilber Dotel 3-to-1 Selection Matrix & 20-80 Scouting Card](https://raw.githubusercontent.com/jameshui0228/mlb-white-sox-scouting/main/outputs/charts/cws_final1_chart1_funnel_to_one_and_20_80_card.png)

## Key Methodological Decisions

1. **Symmetric MLB + AAA Feature Space & Zero Hardcoded Magic Weights:** Excluded MLB-only external features from the unified screening pool so Triple-A pitchers were not structurally penalized by default imputations, and derived feature importance weights directly from out-of-time (`t → t+1`) `SHAP` values rather than researcher guesses.
2. **Temporal Separation Against Tautology:** Separated season-`t` tracking inputs from season-`t+1` run prevention to prevent same-year result leakage (`Barrel% / Whiff% → same-year xERA`).
3. **Provisional Data Grades vs. Live Scout Verification:** Clearly framed `20–80` grades as empirically calibrated public-data estimates (`50 = 2026 MLB mean`, `±10 = ±1 SD`) paired with a 5-point video and medical checklist (including Dotel's `-5.4°` splitter arm-slot drop and June 2026 right lat strain check).

## Deliverables & Reproducibility

- [Integrated CWS Acquisition Strategy Report (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_2027_acquisition_strategy_integrated_report.pdf)
- [Wilber Dotel 20–80 Pitcher Dossier (MD)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_pitcher_wilber_dotel_dossier.md) · [Tyrone Taylor Outfield Report (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_outfielder_tyrone_taylor_scouting.pdf)
- [15-Min Presentation Deck (PPTX)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/presentation_and_magazine/%EC%8B%9C%EC%B9%B4%EA%B3%A0_%ED%99%94%EC%9D%B4%ED%8A%B8%EC%82%AD%EC%8A%A4_2027_%EC%8A%A4%EC%B9%B4%EC%9A%B0%ED%8C%85_15%EB%B6%84%EB%B0%9C%ED%91%9C.pptx) · [KU-SDA Magazine Feature](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/presentation_and_magazine/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EC%9B%90%EA%B3%A0_%EC%8B%9C%EC%B9%B4%EA%B3%A0%ED%99%94%EC%9D%B4%ED%8A%B8%EC%82%AD%EC%8A%A4_%EC%8A%A4%EC%B9%B4%EC%9A%B0%ED%8C%85.md)
- [1-Page Front-Office Blank Form (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/templates/front_office_1p_scouting_form_blank.pdf) · [Offline verification demo](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/scripts/portfolio_demo.py)

Large raw pitch-by-pitch Statcast CSVs are excluded from Git; aggregated metric tables, charts, reports, and pipeline scripts are publicly inspectable.

**Tools:** Python, Pandas, LightGBM, scikit-learn, SHAP, GMM, TOPSIS/ILP, Baseball Savant / FanGraphs / MiLB Statcast, Matplotlib, HTML/PDF/PPTX reporting.
