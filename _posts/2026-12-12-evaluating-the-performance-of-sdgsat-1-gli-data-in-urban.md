---
layout: post
title: "Evaluating the Performance of SDGSAT-1 GLI Data in Urban Built-Up Area Extraction From the Perspective of Urban Morphology and City Scale: A Case Study of 15 Cities in China"
date: 2026-12-12 08:30:00 +0900
topic: "도시계획"
topic_key: "urban-planning"
one_liner: "SDGSAT-1 GLI 야간광의 시가지 추출 성능은 도시 형태·규모에 따라 달라진다."
authors: "Min Joon Huang, Shun Zhong, Yong Ge, Hui Lin, Lishu Chang, Daoye Zhu, Li Zhang, Changjiang Xiao, Orhan Altan"
venue: "IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing"
published: "2025-01-01"
doi: "https://doi.org/10.1109/jstars.2025.3584449"
paper_url: "https://doi.org/10.1109/jstars.2025.3584449"
pdf_url: "https://ieeexplore.ieee.org/ielx8/4609443/10766875/11059823.pdf?arnumber=11059823"
source: "openalex"
basis: "full_text"
keywords:
  - "SDGSAT-1"
  - "nighttime light"
  - "urban built-up area extraction"
  - "urban morphology"
  - "NPP-VIIRS"
  - "Random Forest"
paper_keywords:
  - "City scale"
  - "nighttime light remote sensing"
  - "SDGSA T-1"
  - "urban built-up area extraction"
---

## 한 줄 요약

**SDGSAT-1 GLI 야간광의 시가지 추출 성능은 도시 형태·규모에 따라 달라진다.**

## 초록 요약

중국 SDGSAT-1 위성의 Glimmer Imager(GLI)는 기존 nighttime light(NTL) 자료보다 공간해상도가 높다. 그러나 해상도가 높다고 urban built-up area(UBA) 추출 정확도가 반드시 높아지지는 않는다. 저자들은 중국 15개 도시에서 SDGSAT-1 GLI의 UBA 추출 성능을 NPP-VIIRS와 비교 평가하고, urban morphology와 city scale의 영향을 분석했다. SDGSAT-1이 NPP-VIIRS보다 항상 우수하지는 않으며, 도시 특성과 추출 방법에 맞춘 자료·방법 선택이 필요하다고 결론지었다.

## 주요 차별성

- SDGSAT-1 GLI 자료의 UBA 추출 성능을 urban morphology와 city scale 관점에서 처음으로 체계적으로 평가했다.
- 기존 SDGSAT-1 연구가 대도시에 집중된 것과 달리 3개 형태 유형과 5개 규모 등급을 포괄하는 15개 도시를 비교했다.
- Otsu thresholding과 Random Forest 두 방법을 같은 조건에서 적용해 자료와 방법의 궁합을 함께 비교했다.
- Esri, AIEC, Google Dynamic World 세 LULC 제품이 일치하는 영역만 검증 자료로 쓰고 불일치 영역은 평가에서 제외했다.

## 주요 기여점

- SDGSAT-1 기반 UBA 추출 성능의 형태별 순위(striped > clustered > agglomerate)와 규모별 순위(megacities > super > medium > small > large)를 제시했다.
- SDGSAT-1은 Otsu에서, NPP-VIIRS는 Random Forest에서 상대적으로 우수하다는 자료-방법 상호작용을 밝혔다.
- GLI 영상의 R/G/B 단색 이상 픽셀 제거와 DN 값 집중화 등 Otsu 적용을 위한 전처리 절차를 제시했다.
- Sentinel-2와 결합하면 recall이 크게 오르고 F1 score가 대체로 개선됨을 보여 주간 광학자료와의 상보성을 확인했다.

## 연구의 배경

UBA 확장은 도시화 수준을 보여주는 핵심 지표다. NTL 원격탐사는 도시 지역 식별에 널리 쓰였지만 DMSP-OLS와 NPP-VIIRS는 해상도 한계, light blooming, saturation 때문에 세밀한 UBA 추출에 부족하다. 2021년 11월 5일 발사된 SDGSAT-1의 GLI는 40 m 컬러(R/G/B)와 10 m panchromatic 야간광 영상을 제공한다.

## 필요성

선행연구에서 고해상도 NTL 자료의 UBA 추출 성능은 도시마다 다르게 나타났다. 그러나 SDGSAT-1 기반 연구는 주로 대도시에 집중되어 다양한 도시 특성에서의 성능은 확인되지 않았다. 형태와 규모를 아우르는 체계적 평가가 있어야 자료의 실제 활용 범위를 판단할 수 있다.

## 목적

형태와 규모가 다른 도시에서 SDGSAT-1 GLI의 UBA 추출 성능을 평가하고 NPP-VIIRS와 비교한다. 아울러 urban morphology와 city scale이 성능에 미치는 영향을 분석한다.

## 방법론

연구 지역은 중국 15개 도시이며 agglomerate·striped·clustered 3개 형태와 megacity부터 small city까지 5개 규모로 분류했다. 2022년 SDGSAT-1 GLI, NPP-VIIRS, 그리고 10 m 해상도의 Esri·AIEC·Google Dynamic World LULC 자료를 사용했다. GLI 영상은 단색 이상 픽셀을 제거해 잡음을 줄이고 R/G/B 평균으로 단일 밴드를 만든 뒤 DN 값 범위를 집중화했다. UBA 추출에는 Otsu thresholding과 Random Forest를 적용했고, Random Forest 학습에는 육안 판독 표본(UBA 2699개, non-UBA 12469개)을 썼다. 세 LULC 제품이 일치하는 영역을 기준으로 precision rate(PR), recall rate(RR), F1 score를 계산했다.

## 결과

전체 평균으로 Otsu는 PR 0.8672, RR 0.3705, F1 0.5100을, Random Forest는 PR 0.7209, RR 0.4616, F1 0.5583을 기록했다. 두 방법 모두 SDGSAT-1의 F1 순위는 형태별로 striped > clustered > agglomerate, 규모별로 megacities > super cities > medium cities > small cities > large cities였다. Otsu에서 agglomerate city의 RR은 0.2745에 그쳤고, agglomerate 도시의 RR은 Beijing 0.5508에서 Zhumadian 0.0829까지 규모가 작을수록 낮아졌다. Otsu에서는 SDGSAT-1이 대체로 NPP-VIIRS보다 높은 F1을 보였으나, Random Forest에서는 NPP-VIIRS가 대부분의 경우 더 높았다. Sentinel-2를 결합하면 RR이 agglomerate city에서 +0.5676 늘었고, PR은 medium city에서 -0.4039 줄었지만 F1 score는 대체로 높아졌다.

## 논의

SDGSAT-1은 16-bit 양자화와 높은 해상도 덕분에 도심 내 수역·식생을 구분하고 도로망과 도시 경계를 세밀하게 표현했다. 반면 빛을 내지 않는 교외·농촌 시가지를 놓쳐 RR이 낮았고, 규모의 영향은 주로 RR에서 나타났다. 저자들은 고해상도 NTL이 곧 고정확도 UBA 추출을 뜻하지 않으므로 도시 특성에 맞춰 자료와 방법을 골라야 한다고 본다. 후속 연구로 10 m와 40 m GLI 자료 융합, deep learning 적용, POI·휴대전화 신호·LiDAR·street view 등 geospatial big data 결합, 전 세계 도시 형태 분류로의 확장을 제시했다.

## 왜 읽을 만한가

SDGSAT-1 야간광 자료로 시가지 경계를 추출할 때 도시 형태·규모와 추출 방법에 따라 결과가 어떻게 달라지는지 정량적으로 보여준다. 국내 도시에 고해상도 NTL 자료를 적용할 때 자료·방법 선택의 참고 기준이 된다.

## 원문 키워드

`City scale`, `nighttime light remote sensing`, `SDGSA T-1`, `urban built-up area extraction`

## 원문 링크

- 원문: [https://doi.org/10.1109/jstars.2025.3584449](https://doi.org/10.1109/jstars.2025.3584449)
- PDF: [https://ieeexplore.ieee.org/ielx8/4609443/10766875/11059823.pdf?arnumber=11059823](https://ieeexplore.ieee.org/ielx8/4609443/10766875/11059823.pdf?arnumber=11059823)
- DOI: [https://doi.org/10.1109/jstars.2025.3584449](https://doi.org/10.1109/jstars.2025.3584449)
