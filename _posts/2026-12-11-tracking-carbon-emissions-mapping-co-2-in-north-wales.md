---
layout: post
title: "Tracking Carbon Emissions: Mapping CO 2 in North Wales"
date: 2026-12-11 08:30:00 +0900
topic: "탄소저감"
topic_key: "carbon-reduction"
one_liner: "Wrexham 34개 커뮤니티의 CO2 농도를 매핑해 북동부 hotspot을 찾은 연구다."
authors: "Adekunle Toyin Oladiji, Phoey Lee Teh, Colin Sokol Kuka"
venue: "Journal of Social Computing"
published: "2026-06-01"
doi: "https://doi.org/10.23919/jsc.2026.0007"
paper_url: "https://doi.org/10.23919/jsc.2026.0007"
pdf_url: "https://ieeexplore.ieee.org/ielx8/8964404/11595091/11595152.pdf?arnumber=11595152"
source: "openalex"
basis: "full_text"
keywords:
  - "CO2 concentration"
  - "hotspot mapping"
  - "choropleth map"
  - "CAMS"
  - "community-scale monitoring"
  - "geospatial analysis"
---

## 한 줄 요약

**Wrexham 34개 커뮤니티의 CO2 농도를 매핑해 북동부 hotspot을 찾은 연구다.**

## 초록 요약

영국 북웨일스 Wrexham County Borough의 34개 행정 커뮤니티를 대상으로 CO2 농도의 공간 패턴을 분석했다. CO2 농도 자료와 공식 경계 자료를 Python 기반 geospatial 라이브러리와 online GIS로 결합해 interactive 시각화를 만들었다. 북동부 커뮤니티, 특히 Rossett과 Holt에서 CO2 농도가 지속적으로 높게 나타났다. 저자들은 이 결과물이 환경계획, 주민 참여, 지역 정책 수립에 쓰일 수 있다고 제시한다.

## 주요 차별성

- 고해상도 CO2 연구에서 거의 다뤄지지 않은 semi-urban 지역을 커뮤니티 단위로 분석했다.
- 인접한 Flintshire에 같은 분석 framework를 적용해 행정 경계를 넘는 hotspot 연속성을 확인했다.
- 평균·최솟값·최댓값과 월별 순위를 함께 써서 지속적 hotspot과 일시적 peak를 구분했다.

## 주요 기여점

- Open-Meteo Air Quality API, ONS 인구 자료, Geoapify 경계 자료를 Python으로 결합하는 재현 가능한 workflow를 제시했다.
- Folium marker map과 Datawrapper choropleth map으로 지역 정책 담당자와 주민이 볼 수 있는 시각화 결과물을 만들었다.
- 인구와 평균 CO2 농도의 상관이 약함(r = 0.284)을 보여 비인구학적 요인을 검토해야 함을 제시했다.
- LANDMAP 토지이용 자료로 hotspot의 가능한 배경 요인으로 집약 농업과 개발 압력을 제시했다.

## 연구의 배경

net-zero 목표가 강화되면서 지역 단위 CO2 농도 파악의 중요성이 커지고 있다. 2023년 추정치에서 Wales의 1인당 배출량은 8.1 tCO2e로 UK 평균 5.0 tCO2e보다 높았다. 그러나 정부 모니터링 체계는 집계 통계에 의존해 지역 내부 차이를 보여주지 못한다.

## 필요성

Wrexham에는 커뮤니티 단위의 CO2 공간 자료가 없다. 세분화된 시각 자료가 없으면 계획가가 hotspot을 찾거나 개입 효과를 평가하기 어렵다. 혼합 토지이용과 분산 정주 패턴을 가진 semi-urban 지역은 기존 고해상도 CO2 연구에서 거의 다뤄지지 않았다.

## 목적

Wrexham County Borough의 CO2 hotspot을 찾고 공간 변이의 가능한 요인을 제시하는 것이 목적이다. 정책 수립과 이해관계자 참여에 쓸 수 있는 재현 가능한 커뮤니티 단위 시각화를 만드는 것도 목표로 삼는다.

## 방법론

연구 지역은 Wrexham County Borough의 34개 커뮤니티이며, 비교 지역으로 Flintshire County를 분석했다. CO2 자료는 Copernicus Atmosphere Monitoring Service(CAMS) 예보 기반 Open-Meteo Air Quality API에서 2025년 1월 1일~6월 30일의 시간별, ~10 km 해상도 값을 받았다. 인구는 ONS의 Census 2021과 2022 mid-year estimates를, 경계는 Geoapify Boundaries API의 GeoJSON을 썼고, 커뮤니티 좌표는 GeoPy와 Nominatim API로 geocoding했다. 분석은 기술통계(Min, Max, Mean, SD), 인구-CO2 상관분석, 평균 CO2 상위 10개 커뮤니티 hotspot 선정, 월별 추세 분석, Flintshire와의 지역 비교로 구성했다. 시각화에는 Folium과 Datawrapper choropleth map을 사용했고 토지이용 해석에는 Wrexham LANDMAP 자료를 활용했다.

## 결과

34개 커뮤니티의 평균 CO2 농도는 4.4360×10⁻⁴~4.4610×10⁻⁴ 범위였다(Mean = 4.4521×10⁻⁴, SD = 5.90×10⁻⁷). Holt와 Rossett이 평균 4.4610×10⁻⁴로 가장 높았고 최댓값도 5.10×10⁻⁴를 넘었으며, Ceiriog Ucha가 평균 4.4360×10⁻⁴로 가장 낮았다. 인구와 평균 CO2 농도의 상관은 r = 0.284로 약했다. 월별로는 3월에 최고치 4.4956×10⁻⁴를 보인 뒤 감소했고, Holt와 Rossett은 5월을 제외한 모든 달에 상위 10위 안에 들었다. Flintshire의 범위는 4.4424×10⁻⁴~4.4777×10⁻⁴였고, 남동부 corridor(Saltney 4.4777×10⁻⁴ 등)와 Wrexham 북동부가 경계를 넘어 하나의 고농도 구역을 이뤘다.

## 논의

저자들은 Holt와 Rossett이 Dee Terraces의 Grade 1 농경지에 있어 집약 농업과 개발 압력에 따른 식생 감소가 고농도의 배경일 수 있다고 해석한다. Wales의 산업(2.7 tCO2e/인)과 농업(1.6 tCO2e/인) 부문 배출 통계도 이 해석의 근거로 제시한다. 한계로는 6개월 자료만 썼다는 점, CO2 값이 실측이 아닌 CAMS 모델 예보 추정치라는 점, 기상·교통·식생 자료가 없어 관계가 상관 수준에 머문다는 점을 든다. 후속 연구로 연중·다년 자료 확장, 지상 센서와 drone 관측 결합, machine learning 적용, 분석 지역 확대를 제안한다.

## 왜 읽을 만한가

공개 API와 Python 라이브러리만으로 지역 단위 CO2 지도를 만드는 절차를 구체적으로 보여준다. 다만 저자들도 모델 격자와 커뮤니티 면적 사이의 scale mismatch를 한계로 인정하며, 실제로 여러 커뮤니티가 동일한 CO2 값을 공유한다는 점을 감안해 읽어야 한다.

## 원문 링크

- 원문: [https://doi.org/10.23919/jsc.2026.0007](https://doi.org/10.23919/jsc.2026.0007)
- PDF: [https://ieeexplore.ieee.org/ielx8/8964404/11595091/11595152.pdf?arnumber=11595152](https://ieeexplore.ieee.org/ielx8/8964404/11595091/11595152.pdf?arnumber=11595152)
- DOI: [https://doi.org/10.23919/jsc.2026.0007](https://doi.org/10.23919/jsc.2026.0007)
