# KBO Summer Heat Physics (2023–2026): Why Pitchers Throw Faster in August While Home Runs Surge +23%

[Portfolio](../README.md) · [한국어](kbo-summer-heat-physics-2023-2026.ko.md)

**Project type:** Aerodynamic & causal natural-experiment study · KU-SDA Magazine editorial feature<br>
**Status:** Completed December 2026 (`2023–2026` KBO regular seasons: 2,866 games, 882,837 3D-tracked pitches, 226,819 deduplicated PAs)<br>
**Explore:** [Repository](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026) · [Magazine Feature (KR)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026/blob/main/magazine/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EC%9B%90%EA%B3%A0_KBO%EC%97%AC%EB%A6%84%ED%8F%AD%EC%97%BC%EB%AC%BC%EB%A6%AC%ED%95%99.md) · [Printable Report (PDF)](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026/blob/main/reports/KU_SDA_KBO%EC%97%AC%EB%A6%84%ED%8F%AD%EC%97%BC%EB%AC%BC%EB%A6%AC%ED%95%99_%EB%A6%AC%ED%8F%AC%ED%8A%B8.pdf) · [70 Pitchers Panel CSV](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026/blob/main/outputs/data/kbo_summer_70_pitchers_panel.csv)

## The Question

Every August, KBO broadcasts explain summer offense with the same intuition: *"Heat exhausts pitchers, velocity and command drop, and hitters feast."*

When we join 2,866 games of game-time weather with 882,837 3D-tracked pitches, does summer fatigue actually explain the +23% home run surge—or is a hidden aerodynamic shift rewriting pitch movement and ball flight?

## Outcomes

- **Debunking Summer Fatigue & Command Collapse:** From April (`18.5°C`) to August (`30.1°C`), 4-seam 50ft physical velocity (`v50`) actually **rises `+0.93 km/h`** (`143.53 → 144.46 km/h`, FE OLS `t = +7.81, p = 8.4×10⁻¹⁵`) and walk rate **falls** (`9.67% → 8.72%`), yet HR/G climbs **`+23.0%`** (`1.53 → 1.88`) and Runs/G rises `+0.84` (`9.46 → 10.30`). Even in **Innings 1–3**, HR/100PA is already **`+20.4%`** higher in `28°C+` heat (`1.96 → 2.36`).
- **6% Thinner Air & Direct Magnus Collapse:** Outdoor moist air density drops **`-6.1%`** (`1.223 → 1.149 kg/m³`) from `<18°C` to `29°C+`. In-flight normalized drag (`ay/v²`) drops (`t = -2.75, p = 0.006`), **4-seam vertical break (`iVB`) falls `-6.1%`** (`10.01" → 9.40"`, `t = -9.35`), and **breaking-ball horizontal break (`HB`) falls `-16.0%`** (`3.88" → 3.26"`, `t = -5.86`). Tracking the exact same **70 qualified pitchers**, **`68.6%` (48/70)** were **simultaneously faster and flatter** in heat.
- **Gocheok Sky Dome Natural Experiment:** In Year+Stadium Fixed-Effects OLS, outdoor parks (`N = 2,578`) gain `+0.0181 HR/G per +1°C` (`p = 0.0003`) and `+0.0653 Runs/G` (`p = 0.0002`), whereas air-conditioned **Gocheok Dome (`N = 288`)** shows **zero response** to outside temperature (`+0.0020 HR/G/°C, p = 0.873`; Runs `p = 0.614`).
- **Humidity Myth & Stadium Paradox:** Reversed the "humid air is heavy" myth (`H₂O` molar mass `18 < 29` dry air; `75%+ RH` summer games jump to `2.16 HR/G (+21.4%)` & `11.26 Runs/G`, FE OLS `p = 0.019`) and showed why **Jamsil (`+39.4%`)**—not hitter-friendly Daegu (`+4.1%`)—sees the league's sharpest spring-to-summer HR explosion.

![Gocheok Dome Natural Experiment and Humidity Myth Reversal](https://raw.githubusercontent.com/jameshui0228/kbo-summer-heat-physics-2023-2026/main/magazine/charts/fig3_dome_control_and_humidity_myth.png)

## Key Analytical Checks

1. **Strict PA Deduplication:** Pitch-level parquet records repeat plate-appearance outcomes across every pitch of an at-bat; deduplicating strictly on terminal pitch per `(game_pk, at_bat_number)` prevents ~3.4× event inflation (`226,819` exact PAs, `4,919` exact HRs).
2. **Causal Isolation:** Paired Year+Stadium Fixed-Effects regressions with the air-conditioned Gocheok Dome placebo control and a matched within-pitcher (`N = 70`) panel to rule out seasonal fatigue, ball-coefficient changes, and pitcher-selection bias.
3. **Full Publishing Package:** Delivered a CMS-ready Korean magazine feature, responsive HTML preview, 6-page printable PDF report, 4 Retina PNG/SVG charts, CC0 hero photo, 4 Excel-compatible CSVs, structured JSON, and a zero-dependency verification script (`scripts/portfolio_demo.py`).

**Tools:** Python, Pandas, NumPy, SciPy, Fixed-Effects OLS, Aerodynamic Modeling (Tetens/Magnus), SVG/HTML Editorial Visualization, PyMuPDF, KBO 3D Tracking & Weather Data.
