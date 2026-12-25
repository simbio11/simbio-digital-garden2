---
title: 예측구간(Prediction Interval)
created: 2026-12-24
updated: 2026-12-24
aliases:
  - Prediction Interval
  - 95% PI
  - 예측구간
  - 95% 예측구간
tags:
  - 이론
  - 개념사전
  - 평가도구
  - 연구방법론
  - 메타분석
type: 의학개념
category: 평가도구
출처: "PMID: 43159712"
---

# 예측구간 (Prediction Interval, 95% PI)

> **핵심 요약**:
> 📊 정의·목적: 랜덤효과 메타분석에서 평균 효과의 정밀도만 보여주는 신뢰구간(95% CI)을 넘어, **향후 새로 수행될 개별 연구나 실제 진료실 환자군에서 관찰될 것으로 예상되는 실제 효과크기의 분포 범위**를 제시하는 지표다.
> 🎯 해석 핵심: 95% CI가 통계적으로 유의(0 배제)하더라도 [[이질성(I²)]]이 크면 95% PI가 0(무효과선)을 크게 걸쳐, 일부 임상 현장에서는 효과가 없거나 반대 방향일 수 있음을 경고한다.
> 🩺 임상 위치: 메타분석 논문을 진료실 처방 근거로 옮길 때 "내 환자에게도 일관된 효과가 재현될 것인가"를 가르는 핵심 필터이며, [[GRADE 근거수준]]의 비일관성(inconsistency) 평가와 직결된다.
> ⚠️ 주의사항: 포함 연구 수가 매우 적을 때(예: k < 5)는 연구 간 분산(τ²) 추정 자체가 불안정해 예측구간이 과도하게 넓어질 수 있으므로 Hartung–Knapp(HKSJ) 보정 및 Nagashima 방법 적용 여부와 함께 읽어야 한다.

## 1. 목적·구성 — 95% CI vs 95% PI 비교

| 구분 | 95% 신뢰구간 (Confidence Interval, CI) | 95% 예측구간 (Prediction Interval, PI) |
| :--- | :--- | :--- |
| **답하는 질문** | 여러 연구의 **평균(요약) 효과**는 어디에 있는가? | **다음 새 연구 / 내 진료실 환자군**에서 기대되는 효과 범위는? |
| **반영하는 오차** | 표본오차(SE) 중심 | 표본오차(SE) + **연구 간 분산(τ², 실제 이질성)** |
| **[[이질성(I²)]]이 0%일 때** | 95% CI와 95% PI가 거의 동일 | 95% CI와 유사하게 좁게 수렴 |
| **이질성이 클 때** | 연구 수가 많으면 좁아져 유의(P<.05)하게 보일 수 있음 | **크게 넓어져 0을 포함**할 수 있음(임상 적용 주의 신호) |

- **통계적 보정**: 소수 연구·이질성 환경에서는 일반 DerSimonian–Laird 추정보다 **Hartung–Knapp–Sidik–Jonkman(HKSJ)** 랜덤효과 모형과 **Nagashima 예측구간**이 제1종 오류를 줄이고 보수적·현실적인 범위를 제공한다.

## 2. 채점·해석 기준

1. **95% CI와 95% PI가 모두 0을 배제(같은 방향)**: 다양한 직군·환경·프로토콜 전반에서 **임상적 재현성이 높음**을 뜻한다. 진료실 표준 프로토콜로 도입하기에 신뢰도가 높다.
2. **95% CI는 0을 배제하지만 95% PI가 0을 포함**: 평균적으로는 유익하나, 환자 특성·중재 용량·시술 숙련도에 따라 **효과가 없거나 반대일 수 있는 하위군이 존재**한다 → 하위군 분석·[[메타회귀분석]]으로 효과 조절인자를 찾아야 한다.
3. **95% CI와 95% PI가 모두 0을 포함**: 점추정치(예: [[SMD(표준화 평균차)]] 또는 Hedges' g)가 커 보여도 근거가 **불확정적**이며 단독 치료 근거로 확정할 수 없다.

## 3. 임상 사용·실제 논문 대비 사례

2026년 JMIR 근로자 [[바이오피드백]] 메타분석(21편 RCT, n=1,212, [PMID 43159712](https://pubmed.ncbi.nlm.nih.gov/43159712/))은 95% PI가 임상 의사결정을 어떻게 가르는지 교과서적으로 보여준다.

| 결과 영역 | 효과크기 (Hedges' g) | 95% CI | 95% PI | [[이질성(I²)]] | [[GRADE 근거수준]] 및 임상 판정 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **지각 스트레스** | −0.39 | −0.54 to −0.24 | **−0.70 to −0.08** | 0% | 중등도 — 95% PI 0 배제, **일관된 임상 도입 근거** |
| **우울 증상** | −0.43 | −0.62 to −0.23 | **−0.83 to −0.05** | 0% | 중등도 — 95% PI 0 배제, **일관된 효과** |
| **불안 증상** | −0.19 | −0.29 to −0.09 | **−0.29 to −0.09** | 0% | 중등도 — 좁고 일관된 감소 |
| **통증 장애** | −0.73 | −1.59 to 0.13 | **−2.48 to 0.97** | 73.3% | 매우 낮음 — 점추정치는 크나 CI·PI 모두 0 포함(**불확정**) |
| **통증 강도** | −1.07 | −2.35 to 0.21 | **−4.07 to 1.92** | 88.9% | 매우 낮음 — 단독 통증 치료로 미확정, [[침]]·[[추나]]·운동 병행 필수 |

## 4. 논문 연결

- Effects of Biofeedback Interventions on Psychological, Physiological, and Pain-Related Outcomes in Employees: Systematic Review and Meta-Analysis of Randomized Controlled Trials. *J Med Internet Res*. 2026;28:e92098. [PMID 43159712](https://pubmed.ncbi.nlm.nih.gov/43159712/) | [DOI: 10.2196/92098](https://doi.org/10.2196/92098)
  - [연구 요약] HKSJ 랜덤효과 모형과 Nagashima 95% 예측구간을 적용해 근로자 바이오피드백의 스트레스·우울·불안 개선은 일관되게 재현되나(PI 모두 0 배제), 통증·HRV·코르티솔은 넓은 PI로 불확정적임을 구분해 냈다.

## 5. 함께 보기

- [[이질성(I²)]] · [[SMD(표준화 평균차)]] · [[GRADE 근거수준]] · [[메타회귀분석]] · [[발표편향]] · [[네트워크 메타분석]] · [[MCID]] · [[NNT]] · [[ITT 분석]] · [[바이오피드백]] · [[심박변이도]] · [[코르티솔]] · [[만성 통증]] · [[침]] · [[추나]]
- [[2026-12-24_통합의학약리학_심층리뷰]] · [[2026-12-24_통합의학약리학_개념학습]]

## 6. 출처 및 참고문헌
- Higgins JP, Thompson SG, Spiegelhalter DJ (2009). A re-evaluation of random-effects meta-analysis. *J R Stat Soc Ser A Stat Soc*. 172(1):137-159. [PMID 19381330](https://pubmed.ncbi.nlm.nih.gov/19381330/)
  - 대응 근거: 랜덤효과 메타분석에서 예측구간의 정의와 해석(향후 연구에서 기대되는 효과의 분포)을 제시.
- IntHout J, Ioannidis JP, Borm GF (2014). The Hartung-Knapp-Sidik-Jonkman method for random effects meta-analysis is straightforward and considerably outperforms the standard DerSimonian-Laird method. *BMC Med Res Methodol*. 14:25. [PMID 24548571](https://pubmed.ncbi.nlm.nih.gov/24548571/)
  - 대응 근거: HKSJ 방법이 제1종 오류를 줄이고 소수 연구에서 DL 방법보다 우수함을 시뮬레이션으로 입증.
- Nagashima K, Noma H, Furukawa TA (2019). Prediction intervals for random-effects meta-analysis: A confidence distribution approach. *Stat Methods Med Res*. 28(6):1689-1702. [PMID 29745296](https://pubmed.ncbi.nlm.nih.gov/29745296/)
  - 대응 근거: 연구 수가 적을 때 부트스트랩·신뢰분포 기반 예측구간 방법을 제안.
- Ye X, Liang R, Liu R (2026). Effects of Biofeedback Interventions on Psychological, Physiological, and Pain-Related Outcomes in Employees: Systematic Review and Meta-Analysis of Randomized Controlled Trials. *J Med Internet Res*. 28:e92098. [PMID 43159712](https://pubmed.ncbi.nlm.nih.gov/43159712/) | [DOI: 10.2196/92098](https://doi.org/10.2196/92098)
  - 대응 근거: HKSJ 조정 95% CI와 Nagashima 95% PI를 적용한 사례로, 스트레스·우울·불안은 PI가 0을 배제하고 통증·HRV·코르티솔은 불확정.
