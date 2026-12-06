# 2027 KBO 미계약 FA 적정가치 & 10개 구단 최적 매칭 (2026.12)

[English Case Study](kbo-2027-fa-optimal-fit-matching.md) · [포트폴리오로 돌아가기](../README.ko.md) · [공개 저장소](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)

## 프로젝트 개요

- **핵심 질문:** 구자욱(SSG 8년 308억)과 원태인(삼성 4년 195억) 계약 직후(2026년 12월 6일) 시장에 남은 미계약 FA 14인 중 누가 진짜 저평가이고 누가 오버페이 함정인지, A·B·C 등급별 FA 보상 부담을 반영한 적정 몸값과 어느 팀으로 가야 2027년 5강·우승 확률이 극대화되는지 정량화했습니다.
- **데이터 범위:** 2023–2026 KBO 3D 투구 트래킹 `882,837구`, 자체 ML `Stuff+`/`Location+`/`Pitching+`, Statiz 4개 시즌, 2026년 12월 공식 FA 등급·체결 현황.
- **역할:** 단독 저자(`허창민 / KU-SDA`) — 3D 과정 진단, 다년 NPV 적정 몸값·FA 보상 부담 모델링, 10개 구단 포지션 공백 분석, 헝가리안 최적 배정, 10,000회 2027 몬테카를로 시뮬레이션, Matplotlib 차트 4종, 4p 인쇄용 PDF 제작.

## 핵심 결과

- **3D 저평가·오버페이 분리:** 박동원(C·B, 3년 86.9억, 2027 예상 `3.81 WAR`)이 실질 1순위, 홍창기(OF·A)는 선구안(`O-Swing% 14.7%`)은 1위지만 존 컨택률(`Z-Contact% 86.8%`) 하락 + A등급 보상 부담(`27.0억`)으로 타구단 영입 상한선 55.3억. 권희동(`+2.35 WAR` 저평가)·박치국(만 29세·`Pitching+ 105.4`)·김민수(`Pitching+ 110.8`)·김호령(C등급 보상선수 0)을 저평가 알짜 FA로, 한승혁(`Pitching+ 90.6`)·KT A등급 외야 2인을 오버페이 주의 매물로 분류.
- **헝가리안 최적 배정:** 80개 조합 동시 최적화 결과 5명 잔류(LG 박동원·홍창기, 한화 박상원, NC 권희동, 두산 정수빈) + 3명 이적(롯데 김호령, NC 김민수, 키움/NC·한화 박치국).
- **10,000회 2027 시뮬레이션:** LG 동시 잔류 시 5강 `42.5% → 73.2% (+30.8%p)` · 삼성 박동원+김호령 영입 시 우승 `14.2% → 21.7% (+7.5%p)` · 롯데 `+31.6%p`, NC `+22.6%p`, 한화 불펜 재건 `+19.9%p`.

## 공개 산출물

- [공개 GitHub 저장소](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching)
- [매거진 전문 (Markdown)](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching/blob/main/ku_sda_2027_kbo_fa_optimal_fit.md) · [인쇄용 PDF (4p)](https://github.com/jameshui0228/kbo-2027-fa-optimal-fit-matching/blob/main/ku_sda_2027_kbo_fa_optimal_fit.pdf)
