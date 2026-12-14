# HUI CHANG MIN JAMES

**Data Analytics · AI Products · Sports Data Society Leadership**

**English** | [한국어](README.ko.md)

I study Industrial Management Engineering at Korea University and serve as co-founder and president of **SDA** (Sports Data Analytics Society). I turn messy questions into verified analyses, working AI products, and reusable tools and documentation that teams can maintain.

[GitHub Profile](https://github.com/jameshui0228) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [KU-SDA](https://ku-sda.com) · [Email](mailto:jameshui0228@gmail.com)

**Jump to:** [1. AI Products & Platforms](#1-ai-products--platforms-3) · [2. Baseball Analytics](#2-baseball-analytics--scouting-kbo--mlb-10) · [3. Football Analytics](#3-football-tactical--simulation-analytics-epl--k-league-3) · [4. Industrial & General ML](#4-industrial--general-ml-competitions-4) · [Skills With Evidence](#skills-with-evidence)

---

## 1. AI Products & Platforms (3)

| Project | Problem Solved & Outcomes | Skills Demonstrated | Public Scope |
|---|---|---|---|
| **[Daily Friends — AI Persona iOS & Web App](projects/daily-friends.md)** | 3-person startup project (Co-Founder & CTO): SwiftUI iOS TestFlight beta & Vercel Web PWA with Vertex AI Gemini Flash, approved-fact quote grounding, Korean colloquial NLP, Supabase Realtime, APNs push & Fail-Closed RLS (206 automated tests). | LLM grounding, SwiftUI, TypeScript, Supabase (PostgreSQL/Realtime/RLS/Edge Functions), Vercel | [Live Service](https://daily-friends-web.vercel.app) · Case study |
| **[KU-SDA: Sports Data Analytics Society & Official Platform](projects/sda-leadership.md)** | Co-founded the society and led 3 cohorts (21 weekly sessions, 2026 BDAI SUMMIT presentation). Solo-built `ku-sda.com` and an internal CSV auto-scoring platform on Next.js, TypeScript & Supabase (40 SQL migrations, 71 Playwright E2E tests) with non-developer handover docs. | Society leadership, curriculum design, Next.js, TypeScript, Supabase, Playwright E2E | [ku-sda.com](https://ku-sda.com) · Case study |
| **[Evidence-Tracked AI Research CLI](projects/startup-intelligence.md)** | Separates primary sources, confirmed facts, assumptions, counterevidence, and next actions in SQLite so LLM research never mixes guesses with verified evidence (586 automated Python tests). | Python, SQLite, CLI tooling, structured verification, automated testing | [Public Repo](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace) · Case study |

---

## 2. Baseball Analytics & Scouting: KBO · MLB (10)

### Core Studies (6)

| Project | Problem Solved & Outcomes | Skills Demonstrated | Public Scope |
|---|---|---|---|
| **[Statiz KBO Pre-Game Win Prediction — 2nd Place (2026)](projects/statiz-kbo-prediction.md)** | Leakage-free pre-game API snapshot pipeline iterating V2→V10 CatBoost ensembles (`49.0% → 62.6%` on shared 155-game split); applied `0.65` logit shrinkage and `42.5–57.5%` caps across 232 live V11 games (`55.6%` acc, `0.591` AUC, `0.246` Brier) for 2nd place overall. | Pre-game data pipelines, CatBoost ensembling, probability calibration, live operations | Case study · Live audit |
| **[Doosan Bears Bin Kwak: 154 km/h 4-Seam, 3D Tunneling & Catcher Confounding (2026)](projects/doosan-kwak-bin-pitch-sequencing-2026.md)** | 221,606-pitch 2026 KBO empirical RV + 2,664-pitch 3D audit: debunked "rookie catcher effect" via 1H/2H confounding control (`p = 0.956/0.758`), uncovered #1 `Cutter → Changeup` tunnel (`23.1 cm → 49.3 cm, 2.13x, RV -4.98`) vs. #19 `Cutter → 4-Seam` trap (`RV +2.82, p = 0.0057`, 56,661-pitch validation) & Empirical-Bayes 2027 plan (`-2.94 to -6.05` runs). | 3D tunneling kinematics, Markov transition RV/100, confounding-controlled OLS, permutation test, Empirical Bayes | [Public Repo](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026) · Magazine · Charts |
| **[MLB Macro Trends & Chicago White Sox Target Scouting](projects/mlb-white-sox-scouting.md)** | 2.77M-pitch Statcast trend study, White Sox 360° diagnosis, domain-adapted MLB+AAA screening (`1,213 → Wilber Dotel`) + `Tyrone Taylor` evaluation, active MLB scout feedback incorporated into a 1-page scouting standard, `20–80` dossier, 15-min deck & integrated strategy PDF. | LightGBM/SHAP, GMM, TOPSIS/ILP, domain adaptation, front-office scouting reporting | [Public Repo](https://github.com/jameshui0228/mlb-white-sox-scouting) · Dossier · Deck · PDF |
| **[Samsung Lions FA Valuation & 2027 Simulation](projects/samsung-lions-fa-valuation-2026-2027.md)** | 882K-pitch 3D `xERA` (`5-Fold CV R² 0.582`) / EB-`xwOBA` mispricing audit on Tae-In Won & Ja-Wook Koo, 8D/10D skill PCA (`72.1%`/`69.9%`), KBO ABS zone-jump test (`p = 0.00003`) & 10,000-run 2027 Monte Carlo (`72.3 → 78.7` wins). | xStats valuation, PCA/kNN embeddings, causal OLS/DiD, Monte Carlo, Matplotlib | [Public Repo](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027) · Magazine · PDF |
| **[KBO Winning Formula (2023–2026)](projects/kbo-winning-formula-2023-2026.md)** | 40 team-seasons (882K tracked pitches) decomposing Domestic vs. Foreign/AQ WAR (`R² 81.0% vs 28.2%`), isolating domestic bullpen (`r = +0.789`) & 6th+ batter depth (`r = +0.715`), plus 3 baseball myth checks and KU-SDA magazine feature. | OLS decomposition, ML `Stuff+`/`Location+`, signal-vs-noise audit, editorial viz | [Public Repo](https://github.com/jameshui0228/kbo-winning-formula-2023-2026) · Magazine · PDF |
| **[Woo-Suk Go: MLB Failure & 5-Day KBO Rebound (2023–2026)](projects/kbo-mlb-go-woosuk-forensics-2023-2026.md)** | Cross-league A–B–A 3D & Hawk-Eye forensics (`1,114` KBO + `1,456` AAA + `86` MLB pitches): why the same `152 km/h` fell from `98.3%ile` KBO to `0.7%ile` MLB (`Stuff+ 82.0`), `<2.5 cm` HB slider (`102.2 mph` EV), `1.616` LHB OPS & 5-day KBO `1.57 ERA` rebound. | Cross-league 3D alignment, Hawk-Eye forensics, FanGraphs `Stuff+`, natural experiment | [Public Repo](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026) · Magazine · PDF |

### Extended Baseball Research (4)

| Project | Problem Solved & Outcomes | Skills Demonstrated | Public Scope |
|---|---|---|---|
| **[2027 KBO Unsigned FA Valuation & Optimal Fit Matching](projects/kbo-2027-fa-optimal-fit-matching.md)** | Market audit of 14 unsigned KBO FAs (Dec 2026) via 882K 3D tracking & `Pitching+`, A/B/C grade compensation taxes, Hungarian optimal team assignment & 10,000-run 2027 Monte Carlo. | 3D valuation, NPV/compensation modeling, Hungarian assignment, Monte Carlo | [Public Repo](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching) · Magazine · PDF |
| **[KBO Count Game Theory & Absorbing Markov Chain (2023–2026)](projects/kbo-count-game-theory-2023-2026.md)** | 882K-pitch 12-state absorbing Markov chain (`(I-Q)⁻¹R`), 2D kernel expected-wOBA surface, within-pitcher FE proving `0–5 cm` tight shadow beats `>30 cm` waste (`-35.6p, p = 0.000001`), and `9.8` runs/season counterfactual. | Absorbing Markov chains, 2D kernel smoothing, fixed-effects regression | [Public Repo](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026) · Magazine · PDF |
| **[KBO Summer Heat Physics (2023–2026)](projects/kbo-summer-heat-physics-2023-2026.md)** | 2,866-game weather + 882K 3D pitch aerodynamics explaining August `+0.93 km/h` velocity and `+23%` HR surge, Gocheok Dome natural experiment (`p = 0.87`), humidity reversal & Jamsil `+39.4%` surge. | Aerodynamics modeling, natural experiment control, panel data analysis | [Public Repo](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026) · Magazine · PDF |
| **[KBO Foreign Player Recruitment Proposal (SSG · 23p)](projects/kbo-foreign-player-recruitment.md)** | Integrated 1,745 multi-league candidates; exposed entity-level validation drop (`AUC 0.833 → 0.650`) and combined model evidence with contract, team fit, and market feasibility constraints. | Multi-league data integration, grouped validation, decision reporting | [Public Repo](https://github.com/jameshui0228/kbo-foreign-player-recruitment) · 23p PDF · Demo |

---

## 3. Football Tactical & Simulation Analytics: EPL · K League (3)

| Project | Problem Solved & Outcomes | Skills Demonstrated | Public Scope |
|---|---|---|---|
| **[Tottenham Hotspur: Roberto De Zerbi 2.0 Philosophy & Practitioner Audit (2026)](projects/epl-tottenham-de-zerbi-2026.md)** | 115 career De Zerbi matches + 67 Spurs logs, 370 real 2D shots, 150 key-pass chains & 565 Opta rows: broke `1.37–1.49 → 0.79 xGA`, halved long balls (`Opp xG/Sh -41%`), de-confounded Pure 11v11/SOS audit (`p = 0.109`, `4-2-3-1 +1.06` vs `4-3-3 -0.70`), through-ball desert (`3/150`), aerial warning (`24.6%`), 5-match playbook, 10,000x UCL (`14.0% → 73.6%`) & 13p PDF. | 2D spatial shot mapping, Pure 11v11/SOS controls, feeder & role mapping, Poisson Monte Carlo, opposition scouting | [Public Repo](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026) · 13p PDF · Charts |
| **Manchester United 26/27 Crisis Series** ([Part 1: Collapse](projects/epl-manutd-carrick-pochettino-2026.md) · [Part 2: Sack Verdict](projects/epl-manutd-pochettino-verdict-2026.md)) | **Part 1 (Dec 8 · 57G)**: 10,000x Poisson audit proving Carrick's 25/26 3rd place was a top-`0.52%` outlier, 12-coach rule clash, Shaw On/Off (`xGA 1.50 vs 3.39`) & sub bootstrap (`p = 0.013`) warning of `33.7%` relegation → **Part 2 (Dec 14 · 59G · 478 2D shots)**: live GW15 verdict after losing to 20th-place Palace & Wilcox's exit proving **panic-sacking triples relegation (`11.7% → 34.1%`) vs. Keep + Jan defense (`2.4%`)**. | Counterfactual Monte Carlo, 2D spatial shots, Pure 11v11 On/Off, bootstrap inference, qualitative + quantitative synthesis | [Part 1 Repo](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026) · [Part 2 Repo](https://github.com/jameshui0228/epl-manutd-pochettino-verdict-2026) · 13p/11p PDF · Charts |
| **[K League Match-Record Classification](projects/k-league-prediction.md)** | Multi-classifier benchmark illustrating feature-timing integrity and post-match leakage boundaries. | Classifier comparison, leakage diagnostics | Learning record (not pre-match forecasting) |

---

## 4. Industrial & General ML Competitions (4)

| Project | Main Takeaway | Public Scope |
|---|---|---|
| **[Smart Warehouse Dispatch Delay Prediction](projects/smart-warehouse-delay.md)** | 250K train rows & 300 warehouse layouts: separated scenario vs. unseen-layout `GroupKFold` validation and documented local-CV vs. leaderboard divergence failure modes. | Case study · Validation retrospective |
| **[DACON BARAM 2026 Wind Power Forecast](projects/baram-2026-wind-power-forecast.md)** | Hourly KPX wind generation forecasting aligning forecast issue-time schemas, temporal splits (`2022→2023→2024`), and custom settlement metric (`0.6564` best logged Public score). | Case study · [Experiment notes](docs/baram-experiment-notes.md) |
| **[DACON 3D Flight Trajectory Prediction — 56th Place](projects/dacon-mosquito-trajectory.md)** | +80ms 3D coordinate forecasting from 40ms inputs: physics constant-velocity anchor + residual learning + KNN trajectory similarity lifting `R-Hit@1cm` from `0.6006` to `0.6974` (56th overall). | Case study · Experiment summary |
| **[MLB Monthly State Clustering](projects/mlb-dec-lineup-strategy.md)** | Translating unsupervised player-month clusters into interpretable operational states and conditional lineup hypotheses. | Case study · SDA archive |

**A quick tour:** Start with the outcomes and my role in each case study, then follow the evidence links to code, reports, or the live service. Case studies are available in English and Korean; original reports and historical experiment logs are primarily in Korean.

---

## Skills With Evidence

| Area | Tools & Methods | Evidence |
|---|---|---|
| LLM & AI product engineering | Vertex AI (Gemini), OpenAI API, JSON-schema fact/quote grounding, Korean colloquial NLP | [Daily Friends](projects/daily-friends.md), [live web service](https://daily-friends-web.vercel.app) |
| App, web & operational systems | SwiftUI (iOS · TestFlight · APNs), Next.js, TypeScript, Supabase (PostgreSQL, Auth, Realtime, RLS, Edge Functions), Vercel | [Daily Friends](projects/daily-friends.md), [KU-SDA](projects/sda-leadership.md), [ku-sda.com](https://ku-sda.com) |
| Research & automation tooling | Python, SQLite, CLI, evidence tracking, automated verification (586 CLI tests; 206 Daily Friends tests; 71 Playwright E2E) | [AI research CLI](projects/startup-intelligence.md), [Daily Friends](projects/daily-friends.md), [KU-SDA](projects/sda-leadership.md) |
| Sports & statistical modeling | Python, Pandas, PyTorch, CatBoost, LightGBM, 3D kinematics, absorbing Markov chains, Hungarian assignment, Poisson Monte Carlo & bootstrap, 2D spatial shot & SOS controls, probability calibration | [Statiz 2nd](projects/statiz-kbo-prediction.md), [Bin Kwak 3D](projects/doosan-kwak-bin-pitch-sequencing-2026.md), [White Sox scouting](projects/mlb-white-sox-scouting.md), [Tottenham De Zerbi](projects/epl-tottenham-de-zerbi-2026.md), [Man Utd regime](projects/epl-manutd-carrick-pochettino-2026.md), [Man Utd sack verdict](projects/epl-manutd-pochettino-verdict-2026.md), [Samsung FA](projects/samsung-lions-fa-valuation-2026-2027.md), [KBO Winning Formula](projects/kbo-winning-formula-2023-2026.md), [Woo-Suk Go 3D](projects/kbo-mlb-go-woosuk-forensics-2023-2026.md), [2027 FA Fit](projects/kbo-2027-fa-optimal-fit-matching.md), [Count Game Theory](projects/kbo-count-game-theory-2023-2026.md), [Summer Heat](projects/kbo-summer-heat-physics-2023-2026.md), [SSG Recruitment](projects/kbo-foreign-player-recruitment.md) |
| Industrial ML & validation | GroupKFold by entity/layout, temporal forecast alignment, physics-anchored residual modeling, experiment auditing | [Smart Warehouse](projects/smart-warehouse-delay.md), [BARAM 2026](projects/baram-2026-wind-power-forecast.md), [3D Trajectory](projects/dacon-mosquito-trajectory.md) |
| Collaboration & documentation | GitHub, structured decision reports, weekly session materials, operating guides & handover docs | [KU-SDA](projects/sda-leadership.md), [SSG handover (Korean)](https://github.com/jameshui0228/kbo-foreign-player-recruitment/blob/main/docs/final_project_handoff_2026_06_25.md) |

I also use and study Excel and SQL. The table above focuses on skills with readily inspectable public evidence.

---

## How I Work

1. Define the question and the decision or user experience the work should support.
2. Record data sources, collection dates, and usage or privacy constraints.
3. Compare against a baseline and inspect validation, security, and edge cases.
4. Document results, limitations, and the steps needed for others to review or extend them.

All case studies represent academic, society, or early-stage team projects rather than claims of mature commercial scale or formal investment execution experience.

## Evidence & Disclosure

- Team outcomes and individual contributions are described separately; commit counts are not contribution percentages.
- AI-assisted work is presented through artifacts, review, and validation rather than claims of unaided authorship.
- Private member data, credentials, restricted source data, unpublished drafts, and private submission records remain private.
- Metrics retain their evaluation context and date. Unverified rankings or commercial impact are not presented as established outcomes.

[Evidence and disclosure guide](docs/evidence-and-scope.md)

**Portfolio updated:** 2026-12-14. Each case study states its own data and evaluation context.
