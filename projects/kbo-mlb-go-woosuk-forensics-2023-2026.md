# Woo-Suk Go MLB Failure & 5-Day KBO Rebound 3D Forensics (2023–2026)

[한국어 사례](kbo-mlb-go-woosuk-forensics-2023-2026.ko.md) · [Back to Portfolio](../README.md) · [Public Repository](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)

## Project Overview

- **Core Question:** Why did Woo-Suk Go get DFA'd by Minnesota in August 2026 (`9.00` MLB ERA, `12.54` post-suspension St. Paul AAA ERA) and then immediately dominate KBO five days later (`23.0 IP, 1.57 ERA, 36.0% CSW% — 99.3rd percentile`)?
- **Data Scope:** 2023 & Sept 2026 KBO 3D tracking (`1,114` Go pitches vs. `882,837` league pitches), 2024–2026 AAA Statcast (`1,456` pitches), 2026 official MLB Hawk-Eye (`86` pitches) + AAA Toledo/St. Paul (`648` pitches), and FanGraphs 2026 MLB reliever `Stuff+` (`n=293`).
- **Role:** Solo Author (`Changmin Heo / KU-SDA`) — A–B–A natural experiment design, common release-plane (`y = 54.3 ft`) 3D alignment across KBO 2023/2026, cross-league percentile decomposition, pre/post sticky-stuff suspension spin test, 4 Matplotlib figures, and 3-page print PDF.

## Key Results

- **League Stuff Cliff (`98.3%ile → 0.7%ile`):** MLB 4-seam velocity (`94.5 mph / 152.0 km/h`) exceeded his 2023 KBO median (`151.2 km/h`), yet velocity (`48.0%ile`), extension (`6.28 ft`, `36.7%ile`), iVB (`14.9 in`, `41.0%ile`), and spin (`2,233 rpm`) all fell below MLB medians — grading **`MLB Stuff+ 82.0` (`0.7%ile` of 293 RPs)** while `Location+` (`93.9`, `33.8%ile`) stayed playable.
- **Pitch-Shape Trap & LHB Massacre:** His `90.5 mph` cutter/slider had `<1 in` horizontal break (`-0.97 in`, `MLB SL Stuff+ 80.9`, `1.5%ile`) and was hammered at `102.2 mph` avg EV. All 5 MLB extra-base hits (`103.1–105.0 mph`) came from lefties (`vs LHB OPS 1.616`), while his effective Curve (`Stuff+ 95.0, 50% whiff`) and Splitter (`Pitching+ 106.6, 77.2 mph EV`) totaled just `26.7%` usage.
- **Spin-Drop Myth Busted & KBO Upgrade:** Comparing Toledo (`2.60 ERA`) vs. post-July 25 suspension St. Paul (`12.54 ERA`) proved **zero spin loss** (`FF 2,183 → 2,181 rpm`, `CU 2,520 → 2,580 rpm`); command (`Zone% 39.5% → 34.9%`) and slider confidence (`0.0%` whiff) collapsed instead. Returning to LG, a `12.5 cm` lower release (`5.45 → 5.04 ft`, VAA `-4.14° → -3.58°`), new forkball (`FO`), and halved walk rate (`11.5% → 6.7%`) propelled him to `KBO Pitching+ 111.8` and `99.3%ile CSW%`.

## Public Deliverables

- [Public GitHub Repository](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)
- [Magazine Feature (Korean Markdown)](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/blob/main/ku_sda_go_woosuk_mlb_forensics.md) · [Print PDF (3p)](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/blob/main/ku_sda_go_woosuk_mlb_forensics.pdf)
