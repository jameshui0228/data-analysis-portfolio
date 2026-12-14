# 허창민 | 데이터 분석 · AI 프로덕트 · 스포츠 데이터 학회 운영

**한국어** | [English](README.md)

고려대학교 산업경영공학부에서 공부하며 스포츠 데이터 분석 학회 **SDA를 공동 창립해 1~3기 회장으로 운영**하고 있습니다.
관심 있는 문제를 직접 분석하고 검증하며, 실제로 동작하는 서비스와 팀이 다시 활용할 수 있는 도구·문서로 남기는 일을 해왔습니다.

[GitHub 프로필](https://github.com/jameshui0228) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA 공식 홈페이지](https://ku-sda.com) · [이메일](mailto:jameshui0228@gmail.com)

**바로가기:** [1. AI 프로덕트·플랫폼](#1-ai-프로덕트--플랫폼--도구-3건) · [2. 야구 분석(KBO·MLB)](#2-야구-데이터-분석--모델링--스카우팅-kbo--mlb-10건) · [3. 축구 분석(EPL·K리그)](#3-축구-전술--시뮬레이션-분석-epl--k리그-3건) · [4. 산업·경진대회 ML](#4-산업--경진대회-ml-및-탐색적-분석-4건) · [역량과 근거](#역량과-근거)

---

## 1. AI 프로덕트 · 플랫폼 · 도구 (3건)

| 프로젝트 | 해결한 문제와 결과 | 확인할 수 있는 역량 | 공개 범위 |
|---|---|---|---|
| **[데일리 프렌즈 — AI 페르소나 iOS·웹 서비스](projects/daily-friends.ko.md)** | 3인 팀 창업 프로젝트(공동 창립자 & CTO): 경량 Vertex AI Gemini Flash, 승인 사실 기반 근거 검증, 한국어 구어체 화법 엔진을 적용해 SwiftUI iOS(TestFlight)·Vercel 웹·Supabase Realtime·APNs·Fail-Closed RLS까지 구축(자동화 테스트 206건). | LLM 근거 검증, SwiftUI, TypeScript, Supabase(PostgreSQL·Realtime·RLS·Edge Functions), Vercel | [라이브 서비스](https://daily-friends-web.vercel.app) · 사례 요약 |
| **[고려대학교 스포츠 데이터 분석 학회 SDA 창립·운영](projects/sda-leadership.ko.md)** | 3개 기수 커리큘럼·매주 정규 세션 21회차와 2026 BDAI SUMMIT 발표를 리딩. 기수별 자료와 결과물을 아카이빙하기 위해 공식 웹사이트 `ku-sda.com`과 내부 대회 CSV 자동 채점 시스템을 단독 구축(40개 SQL·Playwright E2E 71건)하고 인수인계 문서 정리. | 조직 운영, 커리큘럼 설계, Next.js, TypeScript, Supabase, Playwright E2E | [ku-sda.com](https://ku-sda.com) · 사례 요약 |
| **[근거 정리용 AI 리서치 CLI 도구](projects/startup-intelligence.ko.md)** | LLM 리서치에서 추측이 사실처럼 섞이는 문제를 막기 위해 원문 출처·확인된 사실·가정·반대 근거와 다음 행동을 SQLite에 분리 기록하는 워크플로 구축(Python 테스트 586건 검증). | Python, SQLite, CLI 도구 설계, 근거 분리 검증, 자동화 테스트 | [공개 저장소](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace) · 사례 요약 |

---

## 2. 야구 데이터 분석 · 모델링 · 스카우팅 (KBO · MLB, 10건)

### 핵심 프로젝트 (6건)

| 프로젝트 | 해결한 문제와 결과 | 확인할 수 있는 역량 | 공개 범위 |
|---|---|---|---|
| **[스탯티즈 KBO 실시간 승부예측 — 최종 2위 (2026)](projects/statiz-kbo-prediction.ko.md)** | 경기 전 API 스냅샷 전용 파이프라인으로 V2→V10 CatBoost 앙상블 고도화(`155경기 49.0% → 62.6%`); 실전 홈팀 편향·확률 과신을 로짓 축소 `0.65`와 `42.5–57.5%` 상한으로 보정해 V11 232경기 라이브 예측(`정확도 55.6%`, `AUC 0.591`, `Brier 0.246`) 최종 2위. | 경기 전 파이프라인, CatBoost 앙상블, 확률 보정, 실전 라이브 운영 | 사례 요약 · 라이브 감사 |
| **[두산 곽빈 154km/h 포심·3D 터널링 & 포수 교란 해부 (2026)](projects/doosan-kwak-bin-pitch-sequencing-2026.ko.md)** | 2026 KBO 221,606구 실측 RV + 곽빈 2,664구 3D 해부: '신예 윤준호 효과'의 시기 교란 통제(`p = 0.956/0.758`), 1위 `커터 → 체인지업` 터널(`23.1 cm → 49.3 cm, 2.13배, RV -4.98`) vs 19위 `커터 → 포심` 함정(`RV +2.82, p = 0.0057`, 56,661구 교차검증) 및 2027 경험적 베이즈 처방전(`-2.94 / -6.05실점`). | 3D 터널링 물리, 마르코프 전이 RV/100, 교란 통제 OLS, 순열검정, 경험적 베이즈 | [공개 저장소](https://github.com/jameshui0228/doosan-kwak-bin-pitch-sequencing-2026) · 매거진 · 차트 |
| **[MLB 트렌드 & 시카고 화이트삭스 타겟 스카우팅](projects/mlb-white-sox-scouting.ko.md)** | MLB 277만 구 트렌드·화이트삭스 360도 진단·MLB+AAA 1,213명 도메인 적응 스크리닝(`→ 최종 1인 Wilber Dotel`)과 `Tyrone Taylor` 평가, 현직 애리조나 다이아몬드백스 스카우트 피드백 반영 1페이지 스카우팅 표준 양식·`20–80` 도씨에·15분 PPTX·통합 PDF 제작. | LightGBM/SHAP, GMM, TOPSIS/ILP, 도메인 적응, 프런트 스카우팅 리포팅 | [공개 저장소](https://github.com/jameshui0228/mlb-white-sox-scouting) · 도씨에 · PPTX · PDF |
| **[삼성 라이온즈 FA 가치평가 & 2027 시뮬레이션](projects/samsung-lions-fa-valuation-2026-2027.ko.md)** | 88만 구 3D 기대성적(`xERA 5-Fold CV R² 0.582`)·EB-`xwOBA`로 원태인·구자욱 거울상 오판 해부, 8D/10D 스킬 PCA(`72.1%`/`69.9%`), ABS 존 급변 검정(`p = 0.00003`) 및 1만 회 2027 몬테카를로(`72.3 → 78.7승`). | xStats 가치평가, PCA/kNN 임베딩, 인과 회귀·DiD, 몬테카를로, Matplotlib | [공개 저장소](https://github.com/jameshui0228/samsung-lions-fa-valuation-2026-2027) · 매거진 · PDF |
| **[KBO 승리 방정식 (2023–2026)](projects/kbo-winning-formula-2023-2026.ko.md)** | 40개 팀-시즌(88만 구 트래킹) 토종 vs 외국인·아시아쿼터 WAR 분해(`R² 81.0% vs 28.2%`), 토종 불펜(`r = +0.789`)·6번째 이후 야수 뎁스(`r = +0.715`) 구조 규명, 3대 야구 통념 검증 및 KU-SDA 매거진 수록. | OLS 분해, 자체 ML `Stuff+`/`Location+`, 시그널·노이즈 검증, 에디토리얼 시각화 | [공개 저장소](https://github.com/jameshui0228/kbo-winning-formula-2023-2026) · 매거진 · PDF |
| **[고우석 MLB 실패 & 5일 뒤 KBO 복귀 3D 해부 (2023–2026)](projects/kbo-mlb-go-woosuk-forensics-2023-2026.ko.md)** | KBO 1,114구·AAA 1,456구·MLB 호크아이 86구 A–B–A 자연실험: 같은 `152 km/h`가 KBO 상위 1.7%에서 MLB 하위 0.7%(`Stuff+ 82.0`)로 추락한 물리학, 2.5cm 미만 커터(`102.2 mph` 피타구)·좌타 OPS `1.616` 및 5일 만의 KBO `ERA 1.57` 반등 규명. | 한·미 3D 좌표 정렬, 호크아이 해부, FanGraphs `Stuff+`, 자연실험 | [공개 저장소](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026) · 매거진 · PDF |

### 확장 야구 연구 (4건)

| 프로젝트 | 해결한 문제와 결과 | 확인할 수 있는 역량 | 공개 범위 |
|---|---|---|---|
| **[2027 KBO 미계약 FA 적정 몸값 & 최적 매칭](projects/kbo-2027-fa-optimal-fit-matching.ko.md)** | 미계약 FA 14인 대상 88만 구 3D·`Pitching+` 정밀 진단, A·B·C 등급 보상 부담·헝가리안 최적 배정·1만 회 2027 시뮬레이션(LG·롯데 5강 +31%p, 삼성 우승 21.7%). | 3D 가치평가, NPV·FA 보상 모델링, 헝가리안 배정, 몬테카를로 | [공개 저장소](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching) · 매거진 · PDF |
| **[KBO 카운트 게임이론 · 흡수 마르코프 체인 (2023–2026)](projects/kbo-count-game-theory-2023-2026.ko.md)** | 88만 구 12상태 흡수 마르코프 체인(`(I-Q)⁻¹R`), 2D 커널 기대 wOBA 곡면, 투수 고정효과 0–2 `0–5 cm` 섀도우 우위(`-35.6p, p = 0.000001`), 0–0·3–0 타자 게임이론 및 시즌 `9.8실점` 절감. | 흡수 마르코프 체인, 2D 커널 추정, 고정효과 회귀 | [공개 저장소](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026) · 매거진 · PDF |
| **[KBO 여름 폭염 물리학 (2023–2026)](projects/kbo-summer-heat-physics-2023-2026.ko.md)** | 2,866경기 기상·88만 구 3D 공기역학 분석: 8월 구속 `+0.93 km/h` 상승 속 홈런 `+23%` 폭증 원인, 고척돔 자연실험(`p = 0.87`), 고습 찜통 반전 및 잠실 `+39.4%` 실증. | 공기역학 모델링, 자연실험 통제, 패널 데이터 분석 | [공개 저장소](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026) · 매거진 · PDF |
| **[외국인 선수 영입 의사결정 제안서 (SSG · 23p)](projects/kbo-foreign-player-recruitment.ko.md)** | 다출처 1,745명 선수 데이터를 통합해 후보를 비교하고, 선수 단위 검증 한계(`AUC 0.833 → 0.650`)를 확인한 뒤 계약·시장 조건을 함께 반영한 23쪽 최종 제안서 작성. | 다출처 데이터 통합, 그룹 검증, 비교 분석, 의사결정 보고서 | [공개 저장소](https://github.com/jameshui0228/kbo-foreign-player-recruitment) · 23p PDF · 데모 |

---

## 3. 축구 전술 · 시뮬레이션 분석 (EPL · K리그, 3건)

| 프로젝트 | 해결한 문제와 결과 | 확인할 수 있는 역량 | 공개 범위 |
|---|---|---|---|
| **[토트넘 데 제르비 2.0 철학 & 초반 vs 최근 실무 해부 (2026)](projects/epl-tottenham-de-zerbi-2026.ko.md)** | 브라이튼·마르세유 115G + 토트넘 67G 원문·370개 2D 슈팅·150개 키패스·공식 Opta 565행: `xGA 1.37–1.49 → 0.79`·롱볼 반토막(`Opp xG/Sh -41%`), 교란 제거 순수 11v11 검증(`p = 0.109`, `4-2-3-1 +1.06` vs `4-3-3 -0.70`), 스루패스 사막(`3/150`)·공중볼 경고(`24.6%`), 연말 5연전 대응표·1만 회 챔스(`14.0% → 73.6%`) 및 13p PDF 제작. | 2D 공간 슈팅, 순수 11v11·SOS 교란 통제, 키패스·역할 지도, 포아송 몬테카를로, 실무 대응 스카우팅 | [공개 저장소](https://github.com/jameshui0228/epl-tottenham-de-zerbi-2026) · 13p PDF · 차트 |
| **맨유 26/27 위기 해부 시리즈** ([1편: 추락 원인](projects/epl-manutd-carrick-pochettino-2026.ko.md) · [2편: 포체티노 경질 판정](projects/epl-manutd-pochettino-verdict-2026.ko.md)) | **1편(12/08 · 57G)**: 캐릭 25/26 3위가 상위 `0.52%` 초과 성과였음을 1만 회 시뮬레이션으로 입증, 코치진 12명 교체 충돌·루크 쇼 유무(`xGA 1.50 vs 3.39`)·교체 부트스트랩(`p = 0.013`)으로 강등 `33.7%` 경고 → **2편(12/14 · 59G · 478개 2D 슈팅)**: 20위 팰리스전 패배·윌콕스 경질 직후 1만 회 반사실 검증으로 **즉시 경질 시 강등 3배(`11.7% → 34.1%`) vs 유임+1월 수비 보강(`2.4%`)** 최종 판정. | 반사실 몬테카를로, 2D 공간 슈팅, 순수 11v11 On/Off, 부트스트랩 검증, 정성·정량 결합 | [1편 저장소](https://github.com/jameshui0228/epl-manutd-carrick-pochettino-2026) · [2편 저장소](https://github.com/jameshui0228/epl-manutd-pochettino-verdict-2026) · 13p/11p PDF · 차트 |
| **[K리그 경기 기록 분류](projects/k-league-prediction.ko.md)** | 여러 분류 모델을 비교하며 경기 후 피처 누수 차단과 예측 시점 검증의 중요성을 정리한 학습 기록. | 분류 모델 비교, 피처 시점 검증 | 학습 기록(사전 예측 성과로 제시하지 않음) |

---

## 4. 산업 · 경진대회 ML 및 탐색적 분석 (4건)

| 프로젝트 | 읽을 포인트 | 공개 범위 |
|---|---|---|
| **[스마트 창고 출고 지연 예측](projects/smart-warehouse-delay.ko.md)** | 학습 25만 건·300개 창고 배치에서 시나리오·미관측 배치별 `GroupKFold`를 분리 검증하고, 내부 CV 상승과 리더보드 하락이 갈리는 실패 패턴을 기록. | 사례 요약 · 검증 회고 |
| **[DACON BARAM 2026 풍력발전량 예측](projects/baram-2026-wind-power-forecast.ko.md)** | 기상 예보 발행 시각과 실제 발전 시각을 정렬한 시간 순서 검증(`2022→2023→2024`)과 공식 정산 지표 직접 구현(기록된 최고 Public 총점 `0.6564`). | 사례 요약 · [실험 기록](docs/baram-experiment-notes.md) |
| **[DACON 3D 궤적 예측 — 최종 56위](projects/dacon-mosquito-trajectory.ko.md)** | 40ms 간격 3D 좌표 입력에서 등속 물리 기준선(`0.6006`) 위에 잔차 학습과 KNN 유사 궤적 보정을 더해 `R-Hit@1cm 0.6974`(최종 56위) 달성. | 사례 요약 · 실험 요약 |
| **[MLB 월별 상태 군집화](projects/mlb-dec-lineup-strategy.ko.md)** | 비지도학습 군집 결과를 해석 가능한 선수 상태와 조건부 운용 가설로 연결한 경험. | 사례 요약 · SDA 아카이브 |

**짧게 보려면:** 각 사례의 `핵심 결과`와 `내 역할`을 먼저 읽고, 증빙 링크에서 코드·보고서·실제 서비스를 확인할 수 있습니다.

---

## 역량과 근거

| 역량 | 사용한 기술·방법 | 근거 |
|---|---|---|
| LLM·AI 서비스 구축 | Vertex AI Gemini, OpenAI API, JSON Schema 근거 검증, 한국어 구어체 화법 분석 | [Daily Friends 사례](projects/daily-friends.ko.md), [라이브 서비스](https://daily-friends-web.vercel.app) |
| 앱·웹·운영 시스템 | SwiftUI iOS(TestFlight·APNs), Next.js, TypeScript, Supabase(PostgreSQL·Auth·Realtime·RLS·Edge Functions), Vercel | [Daily Friends](projects/daily-friends.ko.md), [SDA 운영 사례](projects/sda-leadership.ko.md), [ku-sda.com](https://ku-sda.com) |
| 리서치·자동화 도구 | Python, SQLite, CLI, 근거·가정 분리, 자동화 검증(CLI 586건 · Daily Friends 206건 · Playwright E2E 71건) | [AI 조사 도구](projects/startup-intelligence.ko.md), [Daily Friends](projects/daily-friends.ko.md), [SDA](projects/sda-leadership.ko.md) |
| 스포츠·통계 모델링 | Python, Pandas, PyTorch, CatBoost, LightGBM, 3D 투구 물리, 흡수 마르코프 체인, 헝가리안 최적 배정, 포아송 몬테카를로·부트스트랩, 2D 공간 슈팅·SOS 통제, 확률 보정 | [스탯티즈 2위](projects/statiz-kbo-prediction.ko.md), [두산 곽빈 3D](projects/doosan-kwak-bin-pitch-sequencing-2026.ko.md), [화이트삭스 스카우팅](projects/mlb-white-sox-scouting.ko.md), [토트넘 데 제르비](projects/epl-tottenham-de-zerbi-2026.ko.md), [맨유 체제 변화](projects/epl-manutd-carrick-pochettino-2026.ko.md), [맨유 경질 판정](projects/epl-manutd-pochettino-verdict-2026.ko.md), [삼성 FA](projects/samsung-lions-fa-valuation-2026-2027.ko.md), [KBO 승리 방정식](projects/kbo-winning-formula-2023-2026.ko.md), [고우석 3D](projects/kbo-mlb-go-woosuk-forensics-2023-2026.ko.md), [2027 FA 매칭](projects/kbo-2027-fa-optimal-fit-matching.ko.md), [카운트 게임이론](projects/kbo-count-game-theory-2023-2026.ko.md), [여름 폭염](projects/kbo-summer-heat-physics-2023-2026.ko.md), [SSG 영입](projects/kbo-foreign-player-recruitment.ko.md) |
| 산업 ML·검증 설계 | 시나리오·배치별 `GroupKFold`, 시계열 예보 시점 정렬, 물리 기준선 기반 잔차 학습, 실험 로그 감사 | [스마트 창고](projects/smart-warehouse-delay.ko.md), [BARAM 2026](projects/baram-2026-wind-power-forecast.ko.md), [3D 궤적 56위](projects/dacon-mosquito-trajectory.ko.md) |
| 협업·문서화 | GitHub, 분석 보고서, 세션 자료, 운영·인수인계 문서 | [SDA](projects/sda-leadership.ko.md), [SSG 최종 인수인계](https://github.com/jameshui0228/kbo-foreign-player-recruitment/blob/main/docs/final_project_handoff_2026_06_25.md) |

Excel과 SQL도 학습·활용해왔지만, 위 표는 현재 공개 자료로 확인하기 쉬운 역량을 중심으로 구성했습니다.

---

## 일하는 방식

1. 문제와 의사결정·사용자 경험에 필요한 기준을 먼저 정의합니다.
2. 데이터의 출처·수집 시점·보안 및 사용 제한을 기록합니다.
3. 기준 모델·비교군과 대조하고, 검증 단위를 바꿔도 결론과 동작이 유지되는지 살펴봅니다.
4. 결과와 한계를 함께 정리하고, 팀이 다시 확인하거나 이어서 발전시킬 수 있는 형태로 남깁니다.

이 작업 방식을 데이터 기반 제품 개발, 분석, 리서치 업무 전반으로 확장하고 있습니다. 위 사례는 학술·학회·초기 팀 프로젝트 기준이며, 검증되지 않은 대규모 상용 성과나 투자 집행 실무 경력을 의미하지 않습니다.

## 공개·기여 원칙

- 공동 프로젝트의 결과와 개인 기여를 구분합니다. 커밋 기록만으로 기여율을 계산하지 않습니다.
- AI 보조 도구를 활용하며, 생성된 내용 자체보다 문제 정의·검토·검증 과정과 산출물을 보여줍니다.
- 회원 개인정보, 인증정보, 재배포 조건을 확인하지 않은 원자료, 미공개 초안과 비공개 제출 이력은 공개하지 않습니다.
- 대회 점수와 테스트 수치는 평가 방식과 기록 시점을 함께 설명하고, 미확인 최종 순위나 실무 효과는 주장하지 않습니다.

세부 기준: [근거와 공개 범위](docs/evidence-and-scope.ko.md)

최근 소개 정리: **2026-12-14**. 각 프로젝트의 데이터·성과 기준일은 개별 문서를 따릅니다.
