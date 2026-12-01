# KBO Winning Formula (2023–2026): Domestic Depth vs. Foreign Recruits

[Portfolio](../README.md) · [한국어](kbo-winning-formula-2023-2026.ko.md)

**Project type:** League-wide empirical baseball study & KU-SDA Magazine editorial feature<br>
**Status:** Completed November 2026 (`2023–2026` KBO regular seasons: 40 team-seasons, 2,866 games, 882,837 tracked pitches)<br>
**Explore:** [Repository](https://github.com/jameshui0228/kbo-winning-formula-2023-2026) · [Magazine Feature (KR)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/magazine/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EC%9B%90%EA%B3%A0_KBO%EC%8A%B9%EB%A6%AC%EB%B0%A9%EC%A0%95%EC%8B%9D.md) · [KBO 2023–2026 Master Report (PDF)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/reports/KBO_2023_2026_%ED%94%84%EB%A1%9C%EC%95%BC%EA%B5%AC_%ED%8A%B8%EB%A0%8C%EB%93%9C_%EB%A7%88%EC%8A%A4%ED%84%B0%EB%A6%AC%ED%8F%AC%ED%8A%B8.pdf) · [40 Team-Seasons CSV](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/outputs/data/kbo_40_team_seasons_winning_formula.csv)

## The Question

Every KBO offseason repeats the same maxim: *"Foreign player recruiting decides half the season."* With the 2026 introduction of the Asia Quarter (AQ), clubs can now roster up to four imported players simultaneously.

Does foreign/AQ performance truly drive the KBO standings—or does the shared ceiling of imported players push the decisive margin into domestic roster depth?

## Outcomes

- **5× Impact Gap (`R² = 81.0%` vs. `28.2%`):** Across all 40 KBO team-seasons (2023–2026), Domestic WAR alone explained **81.0%** of team win variance (`r = +0.900`) versus **28.2%** (`r = +0.531`) for Foreign + AQ WAR. In joint OLS (`R² = 0.832`), standardized influence was **5× larger** for domestic rosters (`β = 0.826` vs. `0.167`). Every regular-season #1 club (`2023 LG`, `2024 KIA`, `2025 LG`, `2026 KT`) ranked **#1 in Domestic WAR**.
- **Domestic Bullpen & 6th+ Batter Depth Drive the Standings:** In a 5-pillar OLS decomposition (`R² = 0.853`), **Domestic Bullpen WAR** ranked #1 (`β = 0.473`, `r = +0.789`) while Foreign Pitcher WAR ranked last (`β = 0.068`). On offense, domestic batters ranked **6th and below** (`r = +0.715`, Playoff `+3.72` vs. Non-Playoff `+0.01`) outweighed each team's top-5 regulars (`r = +0.470`).
- **Structural Mechanism:** Foreign/AQ starters absorb **41.5%** of rotation innings (**44.9%** in 2026), compressing starter ERA spread (`SD = 0.53`), whereas **98.6%** of bullpen innings (**94.3%** in 2026) belong strictly to domestic arms (`RP ERA SD = 0.73`, `r = -0.640`).
- **3 Myths Debunked & Editorial Package Shipped:** Disproved 1-run win% persistence (`YoY r = -0.113`, `p = 0.55`), RISP clutch DNA (`r = -0.009` / `+0.020`), and the stolen-base percentage paradox (`r = -0.420`). Shipped a publication-ready `ku-sda.com` magazine feature, HTML preview, 4 Retina PNG/SVG charts, CC-licensed hero photography, a full KBO macro trend PDF report (with custom ML `Stuff+`/`Location+`), and reproducible scripts.

![Domestic WAR vs Foreign/AQ WAR across 40 KBO Team-Seasons](https://raw.githubusercontent.com/jameshui0228/kbo-winning-formula-2023-2026/main/magazine/charts/fig1_domestic_vs_foreign_scatter.png)

## Key Analytical Checks

1. **Variance Explains Dominance, Not Unimportance:** Foreign/AQ WAR clusters tightly across teams (`SD = 3.31`), whereas Domestic WAR spans a 50-WAR cliff (`SD = 10.03`). Standings are decided by the variable with wider cross-team dispersion.
2. **Data Hygiene:** Converted baseball-notation innings (`.1 = 1/3`, `.2 = 2/3`) to decimal innings, enforced an exhaustive 2023–2026 foreign + AQ player whitelist with zero double-counting, and computed 1-run game records directly from all 2,866 completed regular-season box scores (`leagueType=10100, state=3`).
3. **Signal vs. Noise Discipline:** Contrasted repeatable physical/process metrics (`v50 +0.920`, `Location+ +0.722`) against non-repeatable narrative stats (`1-run win%`, `RISP clutch`).

## Deliverables & Reproducibility

- [40 Team-Seasons Winning Formula Table (CSV)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/outputs/data/kbo_40_team_seasons_winning_formula.csv) · [ML Stuff+/Location+ CSV](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/outputs/data/kbo_stuff_location_pitching_plus_2023_2026.csv)
- [4 Editorial Charts (PNG & SVG)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/tree/main/magazine/charts) · [5 Macro Trend Atlases](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/tree/main/outputs/atlas_charts)
- [Offline verification demo (`portfolio_demo.py`)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/scripts/portfolio_demo.py) · [Winning formula computation script](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/scripts/compute_kbo_winning_formula.py)

Bulk raw pitch-by-pitch and Statiz table dumps are excluded from Git; aggregated verification tables, JSON statistics, charts, and reproducible code are publicly available.

**Tools:** Python, Pandas, NumPy, SciPy, LightGBM, SVG/HTML editorial visualization, PyMuPDF, KBO 3D tracking & Statiz datasets.
