---
layout: post
title: "Research on Quantitative Evaluation Technology of Ecosystem Service Function in Urban Landscape Space under Urban Renewal Context"
date: 2026-12-10 08:30:00 +0900
topic: "환경계획"
topic_key: "env-planning"
one_liner: "도시재생 시나리오별 탄소·냉각·우수 ecosystem service를 다중 모델로 비교했다."
authors: "Zhou Yulu"
venue: "Applied and Computational Engineering"
published: "2026-12-01"
doi: "https://doi.org/10.54254/2755-2721/2026.39635"
paper_url: "https://doi.org/10.54254/2755-2721/2026.39635"
pdf_url: "https://ace.ewaoa.com/article/view/39635.pdf"
source: "openalex"
basis: "full_text"
keywords:
  - "ecosystem services"
  - "urban renewal"
  - "InVEST"
  - "ENVI-met"
  - "SWMM"
  - "blue-green infrastructure"
paper_keywords:
  - "urban renewal"
  - "spatial justice"
  - "multi-dimensional evaluation model"
  - "GIS spatial analysis"
  - "machine learning"
---

## 한 줄 요약

**도시재생 시나리오별 탄소·냉각·우수 ecosystem service를 다중 모델로 비교했다.**

## 초록 요약

도시재생 지역의 생태 성능을 정량 비교하기 어려운 문제를 다룬다. 상하이 Yangpu Riverside 남측 구간을 대상으로 InVEST Carbon, Landsat land surface temperature 산출, ENVI-met, SWMM을 결합한 평가 절차를 구축했다. 재생 이전 산업 수변, 현재 공공 수변 재생, 생태 최적화 재생의 세 시나리오를 비교했다. Comprehensive Ecosystem Service Index는 생태 최적화 시나리오 0.78, 현재 재생 0.61, 재생 이전 0.43으로 나타났다.

## 주요 차별성

- carbon sequestration, 냉각, 우수 유출 저감을 단일 과정이 아닌 복합 ecosystem service로 함께 평가했다.
- InVEST, ENVI-met, SWMM의 출력을 10 m 해상도의 통일된 land-cover 단위로 묶어 시나리오 간 비교가 가능하게 했다.
- 재생 이전·현재·생태 최적화의 세 시나리오를 동일 지표 체계로 비교했다.

## 주요 기여점

- Sentinel-2, Landsat 8/9, OpenStreetMap, NASA POWER 등 공개 데이터 기반의 다중 모델 결합 평가 절차를 제시했다.
- 탄소 저장량, 냉각 강도, 유출 저감률을 정규화해 Comprehensive Ecosystem Service Index를 구성했다.
- 연속 수목 회랑, 수변 녹지대, rain garden, 저류형 녹지, permeable pavement 조합의 효과를 수치로 제시했다.
- 조경 설계 요소를 계산 가능한 지표로 바꿔 blue-green infrastructure 계획의 대안 비교에 활용할 근거를 제공했다.

## 연구의 배경

도시재생은 공간 확장에서 기성 시가지 최적화로 전환되고 있다. 수변 산업지, 노후 주거지, 저이용 공공공간이 생태 복원과 회복력 향상의 주요 대상이 되었다. 조경 공간은 녹화를 넘어 carbon sequestration, 열 완화, 우수 저감 같은 복합 ecosystem service를 제공하는 공간으로 인식된다.

## 필요성

기존 평가는 녹지 패턴, urban heat island 완화, sponge city 성능 등 단일 생태 과정에 집중하는 경우가 많다. 이 때문에 재생 사업의 공간 재구성이 여러 ecosystem service에 미치는 영향을 함께 설명하기 어렵다. 녹지율이나 landscape pattern 지수에만 의존하면 설계 개입의 생태적 기여가 잘 드러나지 않는다.

## 목적

다중 출처 공간 데이터와 다중 모델 결합으로 도시재생 지역 조경 공간의 ecosystem service를 정량 평가하는 절차를 개발한다. 이를 통해 재생 시나리오별 생태 성능을 비교한다.

## 방법론

연구 지역은 상하이 Yangpu Bridge와 Qinhuangdao Road Wharf 사이의 Yangpu Riverside 남측 공공공간으로, 면적은 약 2–3 km²다. 2020–2025년 Sentinel-2 MSI로 NDVI·녹지·수체·시가지를 추출하고, 같은 기간 Landsat 8/9 TIRS로 여름철 land surface temperature를 산출했으며, OpenStreetMap과 NASA POWER 기상 자료를 함께 썼다. 모든 자료는 WGS 1984 UTM Zone 51N, 10 m 해상도로 통일하고 6개 land-cover 유형으로 재분류했다. 탄소 저장량은 InVEST Carbon module, 냉각 효과는 Landsat LST와 ENVI-met 시뮬레이션, 우수 유출은 60분 설계 강우 조건의 SWMM으로 산정했다. 세 지표를 정규화하고 가중 합산해 Comprehensive Ecosystem Service Index를 구성했으나, 본문에 가중치 값은 제시되지 않았다.

## 결과

총 탄소 저장량은 재생 이전 6,420 t, 현재 재생 7,530 t, 생태 최적화 8,760 t으로, 최적화 시나리오에서 약 36.4% 증가했다. 여름철 대표일 평균 냉각 강도는 재생 이전 대비 현재 재생 0.7 ℃, 생태 최적화 1.4 ℃였다. 60분 설계 강우의 유출 저감률은 12.6%, 21.8%, 34.5% 순으로 높아졌다. 첨두 유량 저감률은 8.9%, 17.4%, 29.6%였다. Comprehensive Ecosystem Service Index는 0.43, 0.61, 0.78로 생태 최적화 시나리오가 다섯 지표 모두에서 가장 높았다.

## 논의

저자는 단순한 오픈스페이스 면적 증가보다 수관 연속성, 수변 녹지대 연결성, permeable pavement 비율, 우수 저류 시설이 종합 지수에 더 직접적으로 영향을 준다고 해석한다. 조경 재생 계획이 형태 개선에서 과정 시뮬레이션과 기능 검증으로 옮겨가야 한다고 제안한다. 결과는 공개 데이터와 설계 강우에 기반한 시나리오 추정치이며, 원격탐사 해상도, carbon density 계수, 기상 경계조건, 설계 강우 가정의 영향을 받는다. 후속 연구로 실측 온습도, 지표 유출 모니터링, UAV 영상을 활용한 보정과 사례 규모 확대를 제시한다.

## 왜 읽을 만한가

InVEST, ENVI-met, SWMM을 하나의 공간 단위로 결합해 재생 대안을 비교하는 절차가 구체적으로 제시되어, 환경계획·탄소중립 연구에서 시나리오 평가 틀을 설계할 때 참고할 수 있다. 다만 현장 실측 보정이 없고 가중치가 공개되지 않아 수치는 상대 비교용으로 읽어야 한다.

## 원문 키워드

`urban renewal`, `spatial justice`, `multi-dimensional evaluation model`, `GIS spatial analysis`, `machine learning`

## 원문 링크

- 원문: [https://doi.org/10.54254/2755-2721/2026.39635](https://doi.org/10.54254/2755-2721/2026.39635)
- PDF: [https://ace.ewaoa.com/article/view/39635.pdf](https://ace.ewaoa.com/article/view/39635.pdf)
- DOI: [https://doi.org/10.54254/2755-2721/2026.39635](https://doi.org/10.54254/2755-2721/2026.39635)
