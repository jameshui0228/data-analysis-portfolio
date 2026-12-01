# KBO 승리 방정식 (2023–2026) | 외국인이 아니라 토종 뎁스가 우승을 가른다

**한국어** | [English](kbo-winning-formula-2023-2026.md)

**형태:** KBO 리그 전수 실증 연구 · `KU-SDA` 매거진 대표 아티클 & 트렌드 마스터 리포트<br>
**상태:** 2026년 11월 완료 (`2023–2026` KBO 정규시즌 40개 팀-시즌 · 2,866경기 · 882,837구 3D 트래킹)<br>
**바로 보기:** [원본 저장소](https://github.com/jameshui0228/kbo-winning-formula-2023-2026) · [매거진 완성 원고 (MD)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/magazine/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EC%9B%90%EA%B3%A0_KBO%EC%8A%B9%EB%A6%AC%EB%B0%A9%EC%A0%95%EC%8B%9D.md) · [KBO 트렌드 마스터 리포트 PDF](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/reports/KBO_2023_2026_%ED%94%84%EB%A1%9C%EC%95%BC%EA%B5%AC_%ED%8A%B8%EB%A0%8C%EB%93%9C_%EB%A7%88%EC%8A%A4%ED%84%B0%EB%A6%AC%ED%8F%AC%ED%8A%B8.pdf) · [40개 팀-시즌 CSV](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/outputs/data/kbo_40_team_seasons_winning_formula.csv)

## 문제

매년 스토브리그마다 **“결국 KBO는 외국인 농사가 반이다”**라는 통념이 반복되고, 2026년 아시아쿼터(AQ) 도입으로 팀당 최대 4명의 해외 자원을 동시에 기용하게 되었습니다.

실제 4년간 전수 데이터에서도 외국인·아시아쿼터 성적이 순위를 가르는가, 아니면 상향 평준화된 외국인 전력 뒤에서 **외국인이 채워 줄 수 없는 토종 영역**이 우승을 결정하는가?

## 핵심 결과

- **토종 vs 외국인·AQ WAR 5배 영향력 격차 (`R² 81.0%` vs `28.2%`):** 40개 팀-시즌 분석 결과 토종 WAR은 단독으로 승수 분산의 **81.0%**(`r = +0.900`)를 설명한 반면, 외국인·AQ WAR은 **28.2%**(`r = +0.531`)에 그쳤습니다. 다중회귀(`R² = 0.832`) 표준화 계수는 **토종 `β = 0.826` 대 외국인 `0.167`로 약 5배 차이**였고, 4년 연속 정규시즌 1위(`2023 LG · 2024 KIA · 2025 LG · 2026 KT`)는 예외 없이 **토종 WAR 1위 구단**이었습니다.
- **스타 5명보다 ‘토종 불펜’과 ‘6번째 이후 야수 뎁스’:** 5개 전력 축 다중회귀(`R² = 0.853`)에서 **토종 불펜 WAR**이 표준화 영향력 1위(`β = 0.473`, `r = +0.789`)였던 반면 외국인 투수는 최하위(`β = 0.068`)였습니다. 타선에서도 주전 상위 5명(`r = +0.470`)보다 **6번째 이하 선수층 합산 WAR**(`r = +0.715`, 가을야구 `+3.72` vs 하위권 `+0.01`)이 순위를 더 강하게 갈랐습니다.
- **선발보다 불펜이 순위를 가르는 구조적 원인:** 선발 이닝의 **41.5%(2026년 44.9%)**는 외국인·AQ가 분담해 팀 간 편차가 압축되지만(`SP ERA SD 0.53`), 불펜 이닝의 **98.6%(2026년 94.3%)**는 순수 토종 영역이라 격차가 크게 벌어집니다(`RP ERA SD 0.73`, `r = -0.640`).
- **3대 통념 검증 & 매거진 패키지 완결:** 1점 차 승률 재현성(`YoY r = -0.113`), 득점권 클러치 DNA(`r = -0.009 / +0.020`), 도루 성공률의 역설(`r = -0.420`)을 실증 반박하고, `ku-sda.com` 발행 원고·HTML 웹 프리뷰·에디토리얼 차트 4종(PNG/SVG)·CC 대표 사진·KBO 거시 트렌드 PDF(자체 ML `Stuff+`/`Location+` 포함)까지 아카이빙했습니다.

![토종 WAR vs 외국인·아시아쿼터 WAR 40개 팀-시즌 산점도](https://raw.githubusercontent.com/jameshui0228/kbo-winning-formula-2023-2026/main/magazine/charts/fig1_domestic_vs_foreign_scatter.png)

## 핵심 검증 및 데이터 처리 기준

1. **중요성이 아니라 ‘팀 간 분산’의 문제:** 외국인·AQ WAR은 구단 간 표준편차가 `3.31`로 좁게 몰려 있는 반면, 토종 WAR은 표준편차가 `10.03`(최상위 `+49.2` 대 최하위 `-1.0`)으로 3배 이상 커 순위 변별력이 토종 뎁스로 집중됩니다.
2. **정밀 전처리:** 스탯티즈 야구식 이닝(`.1 = 1/3`, `.2 = 2/3`)을 10진수 실이닝으로 환산하고, 2023–2026년 외국인·아시아쿼터 전수 화이트리스트로 중복 없이 분리했으며, 1점 차 승률은 정규시즌 완료 2,866경기(`leagueType=10100, state=3`) 스코어에서 직접 집계했습니다.
3. **시그널 대 노이즈 구분:** 연도 간 강하게 재현되는 물리·프로세스 지표(`구속 v50 +0.920`, `Location+ +0.722`)와 재현되지 않는 운·서사 지표(`1점 차 승률`, `득점권 클러치`)를 대조해 의사결정 기준을 분리했습니다.

## 산출물과 재현 범위

- [40개 팀-시즌 승리 방정식 데이터 (CSV)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/outputs/data/kbo_40_team_seasons_winning_formula.csv) · [자체 ML Stuff+/Location+ CSV](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/outputs/data/kbo_stuff_location_pitching_plus_2023_2026.csv)
- [에디토리얼 차트 4종 (PNG & SVG)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/tree/main/magazine/charts) · [KBO 트렌드 아틀라스 5종](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/tree/main/outputs/atlas_charts)
- [오프라인 검증 데모 (`portfolio_demo.py`)](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/scripts/portfolio_demo.py) · [승리 방정식 산출 스크립트](https://github.com/jameshui0228/kbo-winning-formula-2023-2026/blob/main/scripts/compute_kbo_winning_formula.py)

대용량 투구 원자료 및 스탯티즈 원본 테이블은 `.gitignore`로 제외하고, 집계 검증 표·JSON·차트·재현 스크립트를 공개했습니다.

**기술:** Python, Pandas, NumPy, SciPy, LightGBM, SVG/HTML 에디토리얼 시각화, PyMuPDF, KBO 3D 트래킹·스탯티즈 데이터

[전체 포트폴리오로 돌아가기](../README.ko.md)
