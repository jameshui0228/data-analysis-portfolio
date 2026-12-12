# 허창민 | 데이터 분석 · AI 프로덕트 · 커뮤니티 운영

**한국어** | [English](README.md)

고려대학교 산업경영공학부에서 공부하고, 데이터 분석 학회 **SDA를 창립해 회장으로 운영**하고 있습니다.
관심 있는 문제를 직접 분석하고 검증하며, 실제로 동작하는 서비스와 팀이 다시 활용할 수 있는 도구·문서로 남기는 일을 해왔습니다.

[GitHub 프로필](https://github.com/jameshui0228) · [Daily Friends (Live)](https://daily-friends-web.vercel.app) · [SDA 공식 홈페이지](https://ku-sda.com) · [이메일](mailto:jameshui0228@gmail.com)

## 먼저 보실 대표 프로젝트 12개

| 프로젝트 | 해결한 문제와 결과 | 확인할 수 있는 역량 |
|---|---|---|
| **[토트넘 데 제르비 2.0 철학 & 초반 vs 최근 실무 해부](projects/epl-tottenham-de-zerbi-2026.ko.md)** | 브라이튼·마르세유 115G + 토트넘 67G 원문·370개 2D 슈팅·150개 키패스·공식 Opta 565행: `xGA 1.37–1.49 → 0.79`·롱볼 반토막(`Opp xG/Sh -41%`), 교란 제거 순수 11v11 검증(`p=0.109`, `4-2-3-1 +1.06` vs `4-3-3 -0.70`), 스루패스 사막(`3/150`)·공중볼 경고(`24.6%`), 연말 5연전 대응표·1만 회 챔스(`14.0% → 73.6%`) 및 13p PDF 제작 | 2D 공간 슈팅, 순수 11v11·SOS 교란 통제, 키패스·역할 지도, 포아송 몬테카를로, 실무 대응 스카우팅 |
| **[맨유 25/26–26/27 체제 변화 & 추락 원인 분석](projects/epl-manutd-carrick-pochettino-2026.ko.md)** | 57경기 90분 기록·공식 Opta 476행·구·신 코치진 12명 훈련 철학 비교: 캐릭 25/26 3위가 상위 `0.52%` 초과 성과였음을 1만 회 시뮬레이션으로 입증, 루크 쇼 유무(`xGA 1.50 vs 3.39`)·수비 원칙 충돌(`뒷공간 0% → 36.4%`)·교체 부트스트랩(`p = 0.013`)·잔여 240경기 강등 확률(`33.7% → 3.0%`) 분석 및 13p 인쇄용 PDF 제작 | 포아송 몬테카를로, On/Off 수비 지표, 부트스트랩 검증, 정성·정량 결합, Matplotlib |
| **[MLB 트렌드 & 시카고 화이트삭스 스카우팅](projects/mlb-white-sox-scouting.ko.md)** | MLB 277만 구 트렌드·화이트삭스 360도 진단·MLB+AAA 1,213명 도메인 적응 스크리닝(`→ 최종 1인 Wilber Dotel`), `20–80` 도씨에·15분 발표 PPTX·통합 PDF까지 완결 | LightGBM/SHAP, GMM, TOPSIS/ILP, 도메인 적응, 프런트 스카우팅 리포팅 |
| **[두산 곽빈 154km/h 포심·3D 터널링 & 포수 교란 해부 (2026)](projects/doosan-kwak-bin-pitch-sequencing-2026.ko.md)** | 2026 KBO 221,606구 실측 RV + 곽빈 2,664구 3D 해부: '신예 윤준호 효과'의 시기 교란 통제(`p = 0.956/0.758`), 1위 `커터 → 체인지업` 터널(`23.1 cm → 49.3 cm, 2.13배, RV -4.98`) vs 19위 `커터 → 포심` 함정(`RV +2.82, p = 0.0057`, KBO 56,661구 교차검증) 및 2027 경험적 베이즈 처방전(`-2.94 / -6.05실점`) | 3D 터널링 물리, 마르코프 전이 RV/100, 교란 통제 OLS, 순열검정, 경험적 베이즈 시뮬레이션 |
| **[고우석 MLB 실패 & 5일 뒤 KBO 복귀 3D 해부 (2023–2026)](projects/kbo-mlb-go-woosuk-forensics-2023-2026.ko.md)** | KBO 1,114구·AAA 1,456구·MLB 호크아이 86구 A–B–A 자연실험: 같은 152km/h가 KBO 상위 1.7%에서 MLB 하위 0.7% 구위(`Stuff+ 82.0`)로 추락한 물리학, 2.5cm 미만 커터(`102.2 mph` 피타구)·좌타 OPS `1.616`·이물질 징계 후 회전수 불변 검증 및 5일 만의 KBO `ERA 1.57` 업그레이드 | 한·미 3D 좌표 정렬, 호크아이 해부, FanGraphs `Stuff+`, 자연실험, Matplotlib |
| **[2027 KBO 미계약 FA 적정 몸값 & 최적 매칭](projects/kbo-2027-fa-optimal-fit-matching.ko.md)** | 구자욱 308억·원태인 195억 직후(2026.12) 미계약 FA 14인 88만 구 3D·`Pitching+` 정밀 진단, A·B·C 등급 보상 부담·헝가리안 최적 배정·1만 회 2027 시뮬레이션(LG·롯데 5강 +31%p, 삼성 우승 21.7%) | 3D 가치평가, NPV·FA 보상 모델링, 헝가리안 배정, 몬테카를로, Matplotlib |
| **[KBO 2군 재정비 말소 인과 검증 (2023–2026)](projects/kbo-demotion-causal-inference-2023-2026.ko.md)** | 일별 엔트리 72만 행·3D 트래킹 88만 구 결합, Leave-Out 1:3 매칭(`|SMD| <= 0.054`)·Event-Study·DiD로 타자·투수 반등의 98–100%가 평균 회귀(`p = 0.83/0.86`)임을 입증하고 대체 콜업 기회비용(`-11.6p wOBA`) 산출 | 인과추론, 1:3 매칭·DiD, 플라시보 검증, 3D 트래킹, Matplotlib |
| **[삼성 FA 가치평가 & 2027 시뮬레이션](projects/samsung-lions-fa-valuation-2026-2027.ko.md)** | 88만 구 xERA(`5-Fold CV R² 0.582`)·EB-xwOBA 거울상 오판 해부, 8D/10D 스킬 PCA(`72.1%`/`69.9%`), ABS 엘리베이터(`p = 0.00003`) 및 1만 회 2027 몬테카를로(`72.3 → 78.7승`) | xStats 가치평가, PCA/kNN 임베딩, 인과 회귀·DiD, 몬테카를로, Matplotlib |
| **[KBO 승리 방정식 (2023–2026)](projects/kbo-winning-formula-2023-2026.ko.md)** | 40개 팀-시즌(88만 구 트래킹) 토종 vs 외국인·AQ WAR 분해(`R² 81% vs 28%`), 3대 야구 통념 검증, 에디토리얼 PNG/SVG 차트 및 KU-SDA 매거진·PDF 마스터 리포트 제작 | OLS 분해, 자체 ML `Stuff+`/`Location+`, 시그널·노이즈 검증, 에디토리얼 시각화 |
| **[SSG 영입 의사결정 분석](projects/kbo-foreign-player-recruitment.ko.md)** | 여러 리그의 데이터를 연결해 후보를 비교하고, 모델 평가와 계약·시장 접근성을 함께 반영한 최종 제안서 작성 | 데이터 수집·정리, 비교 분석, 검증, 의사결정 보고서 |
| **[SDA 창립·운영 및 웹사이트 구축](projects/sda-leadership.ko.md)** | 데이터 분석 학회를 직접 만들고, 세션·팀 프로젝트·발표 자료를 다음 기수에도 활용할 수 있도록 운영·기록 체계와 공식 홈페이지 구축 | 조직 운영, 협업, 정보 관리, Next.js·Supabase AI 보조 웹 개발 |
| **[데일리 프렌즈 — AI 페르소나 iOS·웹 서비스](projects/daily-friends.ko.md)** | 3인 팀 창업 프로젝트 · 승인 사실 기반 LLM 기억 추출과 한국어 화법 엔진을 적용해 SwiftUI iOS 앱(TestFlight 내부 배포)과 웹(Vercel 프로덕션)·Realtime·APNs·Fail-Closed RLS까지 구축 | LLM 근거 검증, SwiftUI, TypeScript, Supabase(PostgreSQL·Realtime·RLS·Edge Functions), Vercel |

**짧게 보려면:** 각 사례의 `핵심 결과`와 `내 역할`을 먼저 읽고, 증빙 링크에서 코드·보고서·실제 서비스를 확인할 수 있습니다.

## 역량과 근거

| 역량 | 사용한 기술·방법 | 근거 |
|---|---|---|
| LLM·AI 서비스 구축 | Vertex AI Gemini, OpenAI API, JSON Schema 근거 검증, 한국어 구어체 화법 분석 | [Daily Friends 사례](projects/daily-friends.ko.md), [라이브 서비스](https://daily-friends-web.vercel.app) |
| 앱·웹·운영 시스템 | SwiftUI iOS(TestFlight·APNs), Next.js, TypeScript, Supabase(PostgreSQL·Auth·Realtime·RLS·Edge Functions), Vercel | [Daily Friends](projects/daily-friends.ko.md), [SDA 운영 사례](projects/sda-leadership.ko.md), [ku-sda.com](https://ku-sda.com) |
| 리서치·자동화 도구 | Python, SQLite, CLI, 근거·가정 분리, 자동화 검증(플러그인 586개 · Daily Friends Swift 106 / 백엔드 67 / 웹 33개 통과) | [AI 조사 도구](projects/startup-intelligence.ko.md), [Daily Friends 검증](projects/daily-friends.ko.md) |
| 자료 수집·모델링·검증 | Python, Pandas, PyTorch, CatBoost, LightGBM, 인과 매칭·DiD, 헝가리안 최적 배정, 포아송 몬테카를로·부트스트랩, 2D 공간 슈팅·SOS 검증, 확률 보정 | [토트넘 데 제르비 2.0 분석](projects/epl-tottenham-de-zerbi-2026.ko.md), [맨유 25/26–26/27 체제 변화 분석](projects/epl-manutd-carrick-pochettino-2026.ko.md), [MLB 화이트삭스 스카우팅](projects/mlb-white-sox-scouting.ko.md), [두산 곽빈 3D 볼배합 시퀀싱](projects/doosan-kwak-bin-pitch-sequencing-2026.ko.md), [고우석 MLB 3D 해부](projects/kbo-mlb-go-woosuk-forensics-2023-2026.ko.md), [2027 KBO 미계약 FA 최적 매칭](projects/kbo-2027-fa-optimal-fit-matching.ko.md), [KBO 2군 재정비 인과검증](projects/kbo-demotion-causal-inference-2023-2026.ko.md), [KBO 카운트 게임이론](projects/kbo-count-game-theory-2023-2026.ko.md), [삼성 FA 가치평가](projects/samsung-lions-fa-valuation-2026-2027.ko.md), [KBO 승리 방정식](projects/kbo-winning-formula-2023-2026.ko.md), [KBO 여름 폭염 물리학](projects/kbo-summer-heat-physics-2023-2026.ko.md), [SSG 검증](projects/kbo-foreign-player-recruitment.ko.md), [예측 운영](projects/statiz-kbo-prediction.ko.md) |
| 협업·문서화 | GitHub, 분석 보고서, 세션 자료, 운영·인수인계 문서 | [SDA](projects/sda-leadership.ko.md), [SSG 최종 인수인계](https://github.com/jameshui0228/kbo-foreign-player-recruitment/blob/main/docs/final_project_handoff_2026_06_25.md) |

Excel과 SQL도 학습·활용해왔지만, 위 표는 현재 공개 자료로 확인하기 쉬운 역량을 중심으로 구성했습니다.

## 추가 분석 경험

| 프로젝트 | 읽을 포인트 | 공개 범위 |
|---|---|---|
| **[KBO 카운트 게임이론·마르코프 체인 (2023–2026)](projects/kbo-count-game-theory-2023-2026.ko.md)** | 88만 구 12상태 흡수 마르코프 체인(`(I-Q)⁻¹R`), 2D 커널 기대wOBA 곡면, 투수 고정효과 0-2 0–5cm 섀도우 우위(`-35.6p, p=0.000001`), 0-0·3-0 타자 게임이론 및 시즌 9.8실점 절감 | [공개 저장소](https://github.com/jameshui0228/kbo-count-game-theory-2023-2026)·매거진·PDF·CSV |
| **[KBO 여름 폭염 물리학 (2023–2026)](projects/kbo-summer-heat-physics-2023-2026.ko.md)** | 2,866경기 기상·88만 구 3D 트래킹 공기역학 분석: 8월 구속 `+0.93 km/h` 상승 속 홈런 `+23%` 폭증 원인, 고척돔 자연실험(`p = 0.87`), 고습 찜통 반전 및 잠실 `+39.4%` 실증 | [공개 저장소](https://github.com/jameshui0228/kbo-summer-heat-physics-2023-2026)·매거진·PDF·CSV |
| [근거를 관리하는 AI 조사 도구](projects/startup-intelligence.ko.md) | 정보의 출처·가정·반대 근거와 다음 행동을 연결하는 Codex 플러그인 제작 (586개 테스트 검증) | [공개 저장소](https://github.com/jameshui0228/korea-startup-intelligence-team-marketplace)·사례 요약 |
| [Statiz KBO 승부예측](projects/statiz-kbo-prediction.ko.md) | 경기 전 정보만 사용하는 예측 파이프라인, 실전 확률 보정·모델 버전·제출 기록 관리 | 사례 요약 |
| [MLB 월별 상태 군집화](projects/mlb-dec-lineup-strategy.ko.md) | 비지도학습 결과를 해석하고 운용 가설로 연결한 경험 | 사례 요약·공개 아카이브 |
| [K리그 경기 기록 분류](projects/k-league-prediction.ko.md) | 여러 분류 모델을 비교한 학습 기록과 예측 시점 검증의 중요성 | 학습 기록; 사전 예측 성과로 제시하지 않음 |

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

최근 소개 정리: **2026-12-12**. 각 프로젝트의 데이터·성과 기준일은 개별 문서를 따릅니다.
