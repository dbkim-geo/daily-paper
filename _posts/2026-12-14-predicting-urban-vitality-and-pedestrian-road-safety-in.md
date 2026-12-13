---
layout: post
title: "Predicting urban vitality and pedestrian road safety in urban areas based on machine learning"
date: 2026-12-14 08:30:00 +0900
topic: "도시계획"
topic_key: "urban-planning"
one_liner: "Pix2pixHD로 도시 지도에서 urban vitality와 보행 안전 heatmap을 동시에 예측한다"
authors: "Weijie Qiao, Hao Ran Zheng"
venue: "Cities"
published: "2025-07-03"
doi: "https://doi.org/10.1016/j.cities.2025.106193"
paper_url: "https://doi.org/10.1016/j.cities.2025.106193"
pdf_url: ""
source: "openalex"
basis: "full_text"
keywords:
  - "urban vitality"
  - "pedestrian road safety"
  - "Generative Adversarial Networks"
  - "Pix2pixHD"
  - "image-to-image translation"
  - "scenario simulation"
---

## 한 줄 요약

**Pix2pixHD로 도시 지도에서 urban vitality와 보행 안전 heatmap을 동시에 예측한다**

## 초록 요약

이 연구는 Generative Adversarial Networks(GANs)로 도시 기본도에서 urban vitality(UV)와 pedestrian road safety(PRS) heatmap을 생성하는 예측 모델을 개발했다. San Francisco를 사례로 보행자 사고 데이터, census 인구 데이터, 건조환경 데이터를 결합해 천 쌍 이상의 이미지로 모델을 학습했다. 최적 모델을 선정한 뒤 건물·도로·토지이용을 바꾸는 시나리오 실험으로 설계 전후의 UV·PRS 변화를 평가했다. 저자들은 이 접근이 높은 예측 정확도를 보이며 설계 수정 효과를 빠르게 비교하는 도구가 될 수 있다고 보고한다.

## 주요 차별성

- 따로 연구되던 urban vitality와 pedestrian road safety를 하나의 image-to-image translation 프레임워크에서 동시에 예측한다.
- 과거 데이터가 없는 신규 개발지나 설계안도 지도 이미지만 입력하면 UV·PRS 분포를 생성할 수 있다.
- 건물 높이·footprint, 도로 폭·길이, 토지이용을 단계적으로 바꾸는 시나리오 실험으로 설계 전후 변화를 실시간에 가깝게 시각화한다.
- FID·KID·SSIM·LPIPS에 더해 mean grey value(MGV) 차이를 epoch 선정 기준으로 활용한다.

## 주요 기여점

- 건물 높이·토지이용·도로망을 11개 색상으로 부호화한 입력 지도와 인구·사고 heatmap을 짝지은 학습 데이터 구축 절차를 제시했다.
- Pix2pixHD 기반 UV·PRS 예측 모델을 학습하고 정성·정량 평가로 최적 epoch를 선정하는 절차를 정리했다.
- 용도지역별로 건물 밀도·도로 폭·토지이용 변화가 UV와 PRS에 비선형적이고 상반된 영향을 줄 수 있음을 시나리오로 보여줬다.
- 도시설계 초기 단계에서 활력과 안전의 trade-off를 검토하는 대화형 도구의 가능성을 제시했다.

## 연구의 배경

Urban vitality와 pedestrian road safety는 도시 삶의 질을 나타내는 핵심 지표이며 둘 다 건조환경의 영향을 크게 받는다. 밀도와 land use mix는 활력을 높이지만 보행자 노출을 늘려 사고 위험을 키울 수 있다. 기존 연구는 OLS, negative binomial, GWR, MGWR, Random Forest, XGBoost 등으로 두 주제를 각각 분석해 왔다.

## 필요성

두 지표를 동시에 다룬 통합 연구는 드물다. 통계·공간 회귀 모델은 변수와 공간 단위 선택에 민감하고 아주 세밀한 스케일이나 설계 단계의 대화형 피드백에 약하다. 기존 machine learning 접근도 과거 데이터에 의존해 데이터가 없는 신규 개발지에는 적용하기 어렵다.

## 목적

도시 기본도를 입력으로 UV와 PRS heatmap을 생성하는 GAN 모델을 개발하는 것이 목적이다. 이를 통해 설계안 수정에 따른 두 지표의 변화를 즉시 확인하는 도구를 제시하고자 한다.

## 방법론

연구 지역은 San Francisco이며 입력 지도는 Google Maps 도로망과 DataSF의 building footprint·land use 데이터로 만들었다. 건물은 높이 기준 low(<7 m), medium(7–12 m), high(>12 m)로 나누고 토지이용·도로와 함께 11개 색상으로 부호화했다. 출력 heatmap은 SafeTREC(SWITRS 기반)의 2015–2022년 보행자 사고 데이터와 census tract 인구 데이터(UV proxy, Natural Breaks 5등급)로 만들었다. 10,144×9776 pixel 이미지를 512×512 patch(약 790 m×790 m)로 잘라 UV 992쌍, PRS 848쌍을 확보하고 8:2로 학습·테스트 세트를 나눴다. Pix2pixHD를 200 epoch 학습하고 FID, KID, SSIM, LPIPS, MGV로 최적 모델을 고른 뒤 건물·도로·토지이용 단일 시나리오와 Manhattan 재생 지역 복합 시나리오를 실험했다.

## 결과

정량 평가 결과 UV는 epoch 200, PRS는 epoch 130 모델이 최적으로 선정됐다. 상업지역에서 건물 높이를 낮추면 10% 변경마다 사고 MGV가 평균 약 0.7% 줄고 UV는 0.6% 늘었다. 복합용도지역에서 고층 건물을 모두 저층으로 바꾸면 사고 MGV가 11.3% 줄었지만 UV는 약 29% 감소했다. 상업지역 도로 확폭은 사고 MGV를 3.2%, UV를 4.9% 낮췄고 주거지역에서는 사고 MGV가 1.8% 늘었으며 도로 길이 변경은 뚜렷한 영향이 없었다. 복합 시나리오에서 전체 지역의 사고 MGV는 0.25% 줄고 UV는 0.62% 늘었다.

## 논의

결과는 건물 규모와 도로 설계를 용도지역에 따라 달리 접근해야 하며 one-size-fits-all 설계를 피해야 함을 시사한다. 인구 데이터는 거주 인구 집계여서 실제 가로 활동을 반영하지 못하고, 사고 데이터는 경찰 신고 건만 포함한다는 한계가 있다. 입력 지도에서 건물 높이 표현이 우선돼 토지이용 정보가 가려졌고, 교통량·제한속도·사회경제 변수와 hyperparameter 최적화·cross-validation은 다루지 않았다. 저자들은 GPS 기반 mobility 데이터, 사회경제 변수, fine-tuning 전략, multi-scale hybrid 모델을 후속 과제로 제시한다.

## 왜 읽을 만한가

건조환경 지도를 그대로 넣어 활력과 보행 안전을 함께 예측하는 GAN 파이프라인이 구체적으로 공개돼 있어 GeoAI 기반 설계 지원 도구를 구상할 때 참고하기 좋다. 데이터 proxy와 평가 방식의 한계도 명시돼 있어 유사 연구 설계 시 점검표로 쓸 수 있다.

## 원문 링크

- 원문: [https://doi.org/10.1016/j.cities.2025.106193](https://doi.org/10.1016/j.cities.2025.106193)
- DOI: [https://doi.org/10.1016/j.cities.2025.106193](https://doi.org/10.1016/j.cities.2025.106193)
