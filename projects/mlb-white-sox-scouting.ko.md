# MLB 거시 트렌드 & 시카고 화이트삭스 영입 스카우팅 파이프라인

**한국어** | [English](mlb-white-sox-scouting.md)

**형태:** 스포츠 데이터 분석 파이프라인 · 프런트 규격 도씨에 · 발표/매거진 패키지 (`KU-SDA` & `비선출 로그`)<br>
**상태:** 2026년 11–12월 완료 / 공개 트래킹 데이터 기반 정량 스크리닝 결과이며 실제 구단 자문이 아님<br>
**바로 보기:** [원본 저장소](https://github.com/jameshui0228/mlb-white-sox-scouting) · [통합 전략 보고서 PDF](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_2027_acquisition_strategy_integrated_report.pdf) · [15분 발표 PPTX](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/presentation_and_magazine/%EC%8B%9C%EC%B9%B4%EA%B3%A0_%ED%99%94%EC%9D%B4%ED%8A%B8%EC%82%AD%EC%8A%A4_2027_%EC%8A%A4%EC%B9%B4%EC%9A%B0%ED%8C%85_15%EB%B6%84%EB%B0%9C%ED%91%9C.pptx) · [5p 요약 브리프 PDF](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/executive_scouting_brief_5p.pdf)

## 문제

중하위 페이롤 구단이 비싼 표면 성적 대신 **팀의 구조적 병목을 정확히 메우는 저평가 외부 전력**을 어떻게 객관적으로 발굴하고 현장 스카우팅 언어로 연결할 것인가?

2023–2026년 **Statcast 약 277만 구** 거시 트렌드에서 출발해 **시카고 화이트삭스(CWS)** 마운드·외야의 구조적 결손을 360도 진단하고, **MLB+AAA 통합 1,213명**의 투수 풀을 단 1명의 최종 타겟과 피칭랩 개조 처방·`20–80` 스카우팅 도씨에까지 일관된 파이프라인으로 연결했습니다.

## 핵심 결과

- **MLB 277만 구 거시 트렌드:** 단독 횡변화구 가치 하락(`슬라이더 -58.1%`, `스위퍼 -48.3%`) 대비 싱커(`+0.359`)·스플리터(`+0.230`)와 수직 터널링 조합(`스위퍼 RV/100 -0.238 → +0.429`)의 구조적 우위를 정량화했습니다.
- **화이트삭스 마운드 360도 진단:** 선발 이닝 리그 최하위(`674.2 IP`, 30위)와 불펜 최다 과부하(`766.0 IP`), 스플리터 부재(`0.71%`), 포수 블로킹 열세(`-23 BAA`), 그리고 `Rate Field`(`HR PF 104`) 내야 수비 강점(`+12 OAA`)을 동시 도출했습니다.
- **4단계 도메인 적응 스크리닝 (`1,213 → 156 → 3 → 1`):** 경험적 베이즈(`EB`) 안정화, 이중 지도학습(`Model A` 물리 구위 `R²=71.4%` + `Model B` 시점 분리 차기 시즌 실점억제), 비지도 `GMM` 군집화, `TOPSIS`·`0-1 ILP`를 거쳐 피츠버그 우완 **Wilber Dotel(만 24세)**을 최종 1인으로 확정했습니다(`표면 ERA 4.46` vs `MLB FIP 3.22 / xERA 3.81`, `98.3 mph` 포심, `Stuff+ 111.5` SSW 슬라이더, 연봉 `$0.80M`·6년 보류·마이너 옵션 2년).
- **현직 스카우트 피드백 반영 & 산출물 확장:** MLB(애리조나 다이아몬드백스) 현직 스카우트 커피챗 피드백을 반영해 `A1–D` 10점 Role 확률 배분 + `PRES/FUT` `20–80` 1페이지 표준 양식을 정립하고, 통합 보고서 PDF·15분 발표 PPTX·`ku-sda.com` 매거진 패키지까지 완결했습니다.

![Wilber Dotel 3-to-1 압축 평가 및 20-80 스카우팅 카드](https://raw.githubusercontent.com/jameshui0228/mlb-white-sox-scouting/main/outputs/charts/cws_final1_chart1_funnel_to_one_and_20_80_card.png)

## 중요한 방법론적 판단

1. **MLB·AAA 대칭 피처 공간 & 임의 가중치 전면 배제:** AAA 선수에게 빅리그 전용 지표를 평균 이하 상수로 채워 감점시키던 왜곡을 제거하고, 모든 피처 가중치를 임의 상수가 아닌 시점 분리 회귀(`t → t+1`)의 `|SHAP|` 중요도에서 자동 도출했습니다.
2. **순환논리 차단:** 동일 연도 결과 지표로 동일 연도 `xERA`를 역산하는 누수를 차단하고, 당해 투구 물리·대칭 피처로 다음 시즌 실점억제력을 예측하도록 시점을 엄격히 분리했습니다.
3. **정량 등급과 현장 검증의 경계 명시:** `20–80` 등급을 2026 MLB 실측 분포(`50 = 평균`, `±10 = ±1 SD`) 기반 잠정치로 명확히 밝히고, 스플리터 팔각도 저하(`-5.4°` 노출 리스크)·2026년 6월 광배근 염좌 이력 등 5대 영상·메디컬 현장 검증 체크리스트를 병기했습니다.

## 산출물과 재현 범위

- [시카고 화이트삭스 2027 영입전략 통합보고서 (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_2027_acquisition_strategy_integrated_report.pdf)
- [Wilber Dotel 최종 투수 도씨에 (MD)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_pitcher_wilber_dotel_dossier.md) · [Tyrone Taylor 외야 리포트 (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/reports/cws_outfielder_tyrone_taylor_scouting.pdf)
- [15분 발표 슬라이드 (PPTX)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/presentation_and_magazine/%EC%8B%9C%EC%B9%B4%EA%B3%A0_%ED%99%94%EC%9D%B4%ED%8A%B8%EC%82%AD%EC%8A%A4_2027_%EC%8A%A4%EC%B9%B4%EC%9A%B0%ED%8C%85_15%EB%B6%84%EB%B0%9C%ED%91%9C.pptx) · [KU-SDA 매거진 원고](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/presentation_and_magazine/KU_SDA_%EB%A7%A4%EA%B1%B0%EC%A7%84_%EC%9B%90%EA%B3%A0_%EC%8B%9C%EC%B9%B4%EA%B3%A0%ED%99%94%EC%9D%B4%ED%8A%B8%EC%82%AD%EC%8A%A4_%EC%8A%A4%EC%B9%B4%EC%9A%B0%ED%8C%85.md)
- [프런트 규격 1p 빈 양식 (PDF)](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/templates/front_office_1p_scouting_form_blank.pdf) · [오프라인 검증 스크립트](https://github.com/jameshui0228/mlb-white-sox-scouting/blob/main/scripts/portfolio_demo.py)

대용량 투구 단위 Statcast 원자료는 `.gitignore`로 제외하고, 집계 요약표·차트·보고서·재현 파이프라인 코드를 공개했습니다.

**기술:** Python, Pandas, LightGBM, scikit-learn, SHAP, GMM, TOPSIS/ILP, Baseball Savant / FanGraphs / MiLB Statcast, Matplotlib, HTML/PDF/PPTX 리포팅

[전체 포트폴리오로 돌아가기](../README.ko.md)
