---
layout: post
title: "Testing the drought and heat risk assessment framework for ecosystem Services of Urban Green Infrastructure"
date: 2026-12-13 08:30:00 +0900
topic: "환경계획"
topic_key: "env-planning"
one_liner: "독일 도시공원에서 가뭄·폭염 multi-risk 평가 프레임워크를 실증했다."
authors: "Raghid Shehayeb"
venue: "City and Environment Interactions"
published: "2026-08-01"
doi: "https://doi.org/10.1016/j.cacint.2026.100448"
paper_url: "https://doi.org/10.1016/j.cacint.2026.100448"
pdf_url: "https://www.sciencedirect.com/science/article/pii/S2590252026001558/pdf"
source: "openalex"
basis: "full_text"
keywords:
  - "urban green infrastructure"
  - "ecosystem services"
  - "multi-risk assessment"
  - "TOPSIS"
  - "ENVI-met"
  - "stakeholder participation"
paper_keywords:
  - "Multi-risk"
  - "Drought"
  - "Heat"
  - "Ecosystem Services"
  - "Indicators"
  - "Decision-making"
figure: "/assets/figures/2026-12-13-testing-the-drought-and-heat-risk-assessment-framework-for.png"
---

## 한 줄 요약

**독일 도시공원에서 가뭄·폭염 multi-risk 평가 프레임워크를 실증했다.**

![원문 대표 그림]({{ '/assets/figures/2026-12-13-testing-the-drought-and-heat-risk-assessment-framework-for.png' | relative_url }})

*원문에서 발췌 — Raghid Shehayeb 외, City and Environment Interactions, 2026. [CC-BY](https://creativecommons.org/licenses/) 라이선스.*

## 초록 요약

이 연구는 Drought and Heat Risk(DHR) Assessment Framework를 독일 Plauen의 도시공원에 적용했다. hazard, exposure, vulnerability로 risk system을 정의하고, 지역 전문가가 indicator와 평가 기준(weight, threshold)을 정했다. risk indicator는 관측소 자료, remote sensing, microclimate modeling, GIS 분석으로 산출하고 TOPSIS로 provisioning·regulating·cultural 차원별 multi-risk를 집계했다. 결과는 공원 내부 수준의 공간 지도로 제시되어 의사결정자에게 UGI ecosystem services의 시공간적 위험 정보를 제공한다.

## 주요 차별성

- 가뭄·폭염의 개별 영향(impact)이 아니라 ecosystem services 계층(3rd order risk)의 cascading multi-risk를 평가했다.
- lane-based approach로 indicator 간 공통 attribute 기반 interlinkage를 분석해 핵심 indicator를 식별했다.
- risk analysis와 multi-criteria evaluation 두 단계 모두에 지역 이해관계자가 참여해 indicator 선정, threshold, weight를 정했다.
- ENVI-met 모델링과 현장 토양수분 측정을 결합해 0.5 m 해상도의 공원 내부(sub-city) risk 지도를 만들었다.

## 주요 기여점

- 선행연구에서 제안된 DHR Assessment Framework와 indicator-based methodology를 실제 사례지에서 처음 검증했다.
- 자료가 제한된 중소도시에서도 7개 descriptor 중 5개를 indicator로 산출할 수 있음을 보였다.
- indicator attribute를 역추적해 관개, 내건성 수종, 수관 피복 확대 등 위험 저감 대안을 도출하는 절차를 제시했다.
- 코드와 처리 데이터를 Zenodo에 공개해 다른 지역 적용 가능성을 열었다.

## 연구의 배경

도시는 불투수면과 인공열로 인해 가뭄·폭염 영향을 크게 받는다. IPCC(2021)는 많은 도시에서 가뭄과 폭염의 강도·빈도가 증가할 것으로 본다. urban green infrastructure(UGI)는 기후 적응과 ecosystem services 공급에 기여하지만, 가뭄·폭염에 직접 피해를 받는다.

## 필요성

기존 연구는 대부분 가뭄·폭염이 ecosystem services에 미치는 개별 영향을 다루고 risk assessment 관점을 취하지 않았다. risk 관점의 연구도 하천 삼각주 등 넓은 공간 규모에 치우쳐 도시 UGI의 ecosystem services를 다루지 못했다. 저자가 앞서 제안한 DHR Assessment Framework도 실제 사례에서 적용성과 효과가 검증되지 않은 상태였다.

## 목적

DHR Assessment Framework와 방법론을 Plauen의 Hammer Park에 맞게 적용·검증하는 것이 목적이다. 자료 가용성, 시공간 범위, 지역 맥락 반영, 의사결정 지원 가능성을 함께 점검한다.

## 방법론

EGUsphere 프리프린트 본문 기준으로, 연구 지역은 독일 Saxony주 Plauen(인구 63,372명)의 Hammer Park로, 면적 84,962 m²이며 6개 minimum mapping unit(MMU)로 나눴다. 13개 이해관계자를 식별하고 2024년 4월 16일 워크숍에 8개 기관 9명이 참여해 indicator 선정과 budget allocation 방식의 weight 배분을 수행했다. drought hazard는 토양수분 센서의 plant available water(PAW)로, heat hazard는 ENVI-met v5.6 기온 모의로 표현했고, 재현기간은 각각 70개월(36.6%)과 500일(30.8 °C)을 적용했다. ENVI-met은 2015년 7월 3~5일 모의 후 2023년 5월 이동 관측으로 검증했다(MAE 0.58 K, RMSE 0.71 K). indicator는 R과 QGIS로 계산했고, TOPSIS로 현재 상태와 최대 허용 위험 상태의 relative closeness를 비교했다.

## 결과

가뭄 조건(PAW 46.04% 미만)에서 기온과 PM10의 Spearman 상관계수는 0.635(p<0.002)로 강한 상관을 보였다. regulating 차원에서 가장 큰 weight(8/12)를 받은 Leaf net CO2 assimilation(An)은 수목 밀도가 높은 A1·A3에서 탄소 흡수가 가장 낮았다. provisioning 차원은 공원 대부분이 허용 위험을 넘었고, A3·A6가 특히 높았다. regulating 차원은 모든 MMU의 평균 relative closeness가 최소 기준 아래였고, A1·A2가 크게 초과했다. cultural 차원은 UTCI가 38 °C를 넘는 A2·A5와 A6 일부가 허용 기준(0.692) 미만의 고위험 지역으로 나타났다.

## 논의

attribute 수준에서 hazard와 vulnerability를 결합해 어떤 요인이 고위험을 만드는지 추적하고 저감 대안을 제시할 수 있다. 이해관계자들은 공간 지도와 결과는 잘 이해했지만, indicator 척도 차이와 TOPSIS 절차는 충분히 이해하지 못했다. 한계로 Leaf breakdown rates와 Microbial Shannon diversity는 자료 부족으로 산출하지 못했고, 수종 특성을 우점종 Norwegian Maple로 단순화했다. 후속 연구로 대안·기후변화 시나리오 모의, 다른 기후·사회경제 맥락의 사례 확장, ecosystem services 화폐 가치화를 제안했다.

## 왜 읽을 만한가

도시공원 단위에서 가뭄·폭염 위험을 ecosystem services 차원별 고해상도 지도로 만드는 전 과정을 코드·데이터와 함께 보여준다. 기후적응형 녹지 계획이나 참여형 multi-criteria 평가를 설계하는 연구자에게 참고가 된다.

## 원문 키워드

`Multi-risk`, `Drought`, `Heat`, `Ecosystem Services`, `Indicators`, `Decision-making`

## 원문 링크

- 원문: [https://doi.org/10.1016/j.cacint.2026.100448](https://doi.org/10.1016/j.cacint.2026.100448)
- PDF: [https://www.sciencedirect.com/science/article/pii/S2590252026001558/pdf](https://www.sciencedirect.com/science/article/pii/S2590252026001558/pdf)
- DOI: [https://doi.org/10.1016/j.cacint.2026.100448](https://doi.org/10.1016/j.cacint.2026.100448)
