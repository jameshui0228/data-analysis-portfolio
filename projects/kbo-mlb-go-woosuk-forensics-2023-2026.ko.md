# 고우석 MLB 실패 원인 & 5일 뒤 KBO 복귀 폭격 3D 해부 (2023–2026)

[English Case Study](kbo-mlb-go-woosuk-forensics-2023-2026.md) · [포트폴리오로 돌아가기](../README.ko.md) · [공개 저장소](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)

## 프로젝트 개요

- **핵심 질문:** 2026년 7월 미네소타 빅리그 데뷔(ERA 9.00)와 세인트폴 징계 후 붕괴(ERA 12.54) 끝에 8월 28일 DFA된 고우석이, 불과 5일 뒤인 9월 4일 LG로 복귀하자마자 23이닝 ERA 1.57(CSW% 36.0%, 리그 상위 0.7%)로 KBO를 평정한 원인을 KBO 3D 트래킹과 MLB 공식 호크아이 데이터로 규명했습니다.
- **데이터 범위:** 2023·2026 KBO 3D 투구 트래킹(고우석 `1,114구` · 리그 `882,837구`), 2024–2026 미국 AAA 스탯캐스트 `1,456구`, 2026 MLB 공식 호크아이 `86구` · AAA 털리도/세인트폴 `648구`, FanGraphs 2026 MLB 불펜 `Stuff+`(n=293).
- **역할:** 단독 저자(`허창민 / KU-SDA`) — A–B–A 자연실험 설계, KBO 2023/2026 공통 릴리스 평면(`y = 54.3 ft`) 3D 좌표 정렬, MLB·KBO 불펜 백분위 비교, 7월 25일 이물질 징계 전후 회전수·제구 검증, Matplotlib 차트 4종 및 3p 인쇄용 PDF 제작.

## 핵심 결과

- **리그 구위 절벽:** MLB 포심 구속(`94.5 mph / 152.0 km/h`)은 2023 KBO(`151.2 km/h`)보다 빨랐지만 구속(`48.0%ile`)·익스텐션(`6.28 ft`, `36.7%ile`)·iVB(`14.9 in`, `41.0%ile`)·회전수(`2,233 rpm`) 모두 MLB 평균 아래에 걸리며 **MLB 불펜 293명 중 전체 `Stuff+ 82.0`(하위 0.7%)**으로 추락(`Location+ 93.9`, 하위 33.8%).
- **구종 물리학·볼배합 역설:** 고속 커터/슬라이더(`90.5 mph`)는 수평 변화 `-0.97인치`(2.5cm 미만)에 그쳐 `MLB SL Stuff+ 80.9`(하위 1.5%) · 피타구속도 `102.2 mph`로 난타당함. 허용 장타 5개(`103.1–105.0 mph`)는 **100% 좌타자(`vs 좌타 OPS 1.616`)**. 통하던 커브(`Stuff+ 95.0 · 헛스윙 50%`)와 스플리터(`Pitching+ 106.6 · 피타구속도 77.2 mph`) 비중은 26.7%에 머물고 `포심+슬라이더`에 73.3% 의존.
- **이물질 징계 통념 반박 & 5일 만의 KBO 업그레이드:** 7월 25일 징계 전후(털리도 vs 세인트폴 648구) **회전수는 1rpm도 감소하지 않았으며**(`포심 2,183 → 2,181 rpm`, `커브 2,520 → 2,580 rpm`), 실제 붕괴 원인은 존 비율 급락(`39.5% → 34.9%`)과 슬라이더 헛스윙률 증발(`0.0%`). 귀국 후에는 12.5cm 낮아진 릴리스(`5.45 → 5.04 ft`, VAA `-4.14° → -3.58°`), 포크볼 장착, 볼넷률 반토막(`11.5% → 6.7%`)으로 KBO 최상위권(`Pitching+ 111.8 · CSW% 36.0%`)으로 복귀.

## 공개 산출물

- [공개 GitHub 저장소](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026)
- [매거진 전문 (Markdown)](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/blob/main/ku_sda_go_woosuk_mlb_forensics.md) · [인쇄용 PDF (3p)](https://github.com/jameshui0228/kbo-mlb-go-woosuk-forensics-2023-2026/blob/main/ku_sda_go_woosuk_mlb_forensics.pdf)
