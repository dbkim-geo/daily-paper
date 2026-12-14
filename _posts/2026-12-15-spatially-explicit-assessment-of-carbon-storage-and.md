---
layout: post
title: "Spatially explicit assessment of carbon storage and sequestration in forest ecosystems"
date: 2026-12-15 08:30:00 +0900
topic: "탄소저감"
topic_key: "carbon-reduction"
one_liner: "포르투갈 산림 탄소 저장·흡수를 SVM·InVEST로 지자체 단위 분석했다."
authors: "Bruna Almeida, Luís Monteiro, Rafaela Tiengo, Artur Gil, Pedro Cabral"
venue: "Remote Sensing Applications Society and Environment"
published: "2025-04-01"
doi: "https://doi.org/10.1016/j.rsase.2025.101544"
paper_url: "https://doi.org/10.1016/j.rsase.2025.101544"
pdf_url: ""
source: "openalex"
basis: "full_text"
keywords:
  - "carbon storage and sequestration"
  - "InVEST"
  - "Support Vector Machines"
  - "Sentinel-2"
  - "hot spot analysis"
  - "SDG 15.2.1"
---

## 한 줄 요약

**포르투갈 산림 탄소 저장·흡수를 SVM·InVEST로 지자체 단위 분석했다.**

## 초록 요약

이 연구는 포르투갈 본토 산림 aboveground biomass(AGB)의 carbon storage and sequestration(CSS) 시공간 패턴을 2018년과 2022년에 걸쳐 분석한다. Sentinel-2 영상과 Support Vector Machines(SVM)로 산림/비산림 binary classification과 7개 산림 유형 multiclass classification을 수행했다. InVEST CSS model로 탄소를 추정하고 Global·Local Moran's I와 Getis-Ord Gi로 278개 지자체의 군집·이상치·hot/cold spot을 탐지했다. 북부·중부에서 탄소 흡수 hot spot, 남부에서 cold spot이 통계적으로 유의하게 나타났다.

## 주요 차별성

- Google Earth Engine 기반 위성영상 처리, InVEST CSS model, Exploratory Spatial Data Analysis(ESDA)를 하나의 워크플로로 통합했다.
- binary classification으로 산림 마스크를 먼저 만든 뒤 산림 픽셀만 대상으로 7개 산림 유형을 분류하는 two-step 방식을 적용했다.
- 국가·NUTS III(23개)·지자체(278개) 세 공간 단위에서 산림 유형과 탄소의 관계 및 hot/cold spot 변화를 함께 분석했다.
- SDG 15.2.1 지표 중 산림 면적 순변화율과 AGB stock 두 가지를 국가 단위로 산정했다.

## 주요 기여점

- 2018년과 2022년 포르투갈 본토의 10 m 해상도 산림 유형 지도와 탄소 저장 지도를 제작했다.
- 산림 면적 131,945 ha 순감소와 연 26,389 ha 손실률을 정량화해 SDG 15.2.1 모니터링 근거를 제시했다.
- 지자체 단위 탄소 hot/cold spot과 그 변화를 산림 유형 면적 변화와 연결해 해석했다.
- 이진·다중 분류용 GEE 스크립트를 공개해 재현 가능성을 확보했다.

## 연구의 배경

산림 탄소 저장고는 산림의 타 용도 전환으로 점점 위협받고 있다. AGB는 산림 탄소의 약 50 %를 차지하는 가장 중요한 탄소 저장고다. 원격탐사와 Google Earth Engine 같은 클라우드 플랫폼은 넓은 범위의 식생 지표를 시간·비용 효율적으로 산출할 수 있게 한다.

## 필요성

탄소 흡수원·배출원 지도화, 토지이용 전환 기회 파악, 탄소 동태 영향요인 이해에 대한 수요가 커지고 있다. 포르투갈은 산림의 90 % 이상이 사유림이고 고령화와 산림 관리 부실, 대형 산불 문제를 안고 있다. 기존 도구는 관리자가 쓰기에 공간 단위가 너무 거친 경우가 많아 하위 행정단위 분석이 필요하다.

## 목적

산림/비산림 및 산림 유형을 분류하고 2018~2022년 AGB의 CSS를 추정하는 것이 목적이다. 또한 산림 유형과 탄소 흡수의 관계를 분석하고 NUTS III와 지자체 단위에서 hot/cold spot을 식별한다.

## 방법론

연구 지역은 약 90,000 km2의 포르투갈 본토로, 23개 NUTS III와 278개 지자체로 구성된다. 운량 10 % 미만 Sentinel-2 영상의 median composite에 NDVI·EVI·SAVI와 ALOS World 3D 기반 slope·elevation을 더해 입력 자료를 구성했다. COS 2018 토지피복도에서 stratified random sampling으로 98,000개 참조점을 생성하고, GEE의 SVM으로 binary·multiclass 분류를 수행했다. kernel·gamma(0.1~10)·cost(1~100)를 hyperparameter tuning했고 accuracy·precision·recall·F1 score로 평가했다. 분류 결과와 제6차 국가산림조사(2015)의 산림 유형별 AGB 밀도를 InVEST CSS model(3.14.2)에 넣고, ArcGIS Pro에서 Global Moran's I, Anselin's Local Moran's I, Getis-Ord Gi를 적용했다.

## 결과

두 분류 작업 모두 RBF kernel이 선택됐고 gamma는 0.5·1.8, cost는 10·60이었다. 산림/비산림 분류의 overall accuracy는 2018년 92.2 %, 2022년 91 %였고, 산림 유형 중 Other Broadleaves가 90.3 %→89 %로 가장 높고 Other Coniferous가 84.1 %→83.6 %로 가장 낮았다. 산림 면적은 2,711,427 ha에서 2,579,482 ha로 줄어 연 순변화율 -1.22 %를 보였고, Maritime Pine이 -3.54 %(-63,423 ha)로 가장 크게 감소했으며 탄소 흡수는 국가 단위에서 0.22 tonnes/ha 감소했다. Global Moran's I는 0.67(2018)과 0.68(2022)로 유의했고, high-high 군집은 북부 48개→56개, low-low 군집은 남부 44개→48개 지자체였다. Getis-Ord Gi 분석에서 hot spot은 북부 59개→60개, cold spot은 남부 50개 지자체로 두 해 모두 같았다.

## 논의

통합 방법론은 산림 유형 분포가 탄소의 규모와 공간 분포에 직접 영향을 준다는 점을 국가·NUTS III·지자체 단위에서 보여준다. 참조자료(COS 2018), 산림조사(2015), 영상(2018·2022) 사이의 시점 불일치와 두 해만 비교한 점은 한계로 제시된다. FRA 대비 산림 면적이 18.13 % 적고 GFC 대비 산림 손실이 23.3 % 많게 추정되는 등 데이터셋 간 차이도 확인됐다. 후속 연구로 cross-validation 기반 hyperparameter 최적화, 기후 자료 통합, MODIS LAI·FPAR와 Sentinel-2의 data fusion이 제안된다.

## 왜 읽을 만한가

공개 위성자료와 오픈소스 InVEST로 지자체 단위 산림 탄소 hot/cold spot을 도출하는 재현 가능한 워크플로를 제공한다. 국내 시군구 단위 산림 탄소흡수원 평가나 탄소중립 공간계획에 적용 구조를 참고하기 좋다.

## 원문 링크

- 원문: [https://doi.org/10.1016/j.rsase.2025.101544](https://doi.org/10.1016/j.rsase.2025.101544)
- DOI: [https://doi.org/10.1016/j.rsase.2025.101544](https://doi.org/10.1016/j.rsase.2025.101544)
