---
title: SOD
aliases:
  - SOD
  - Superoxide dismutase
  - 초과산화물 불균등화효소
  - 초과산화물 디스무타제
  - 항산화 효소 SOD
tags:
  - 이론
  - 개념사전
  - 효소
  - 산화스트레스
  - 항산화
  - 미토콘드리아
created: 2026-12-03
updated: 2026-12-03
type: 의학개념
category: 분자·세포 기전
출처: "PMID: 42435525; 42583153"
---
# 🔬 SOD (초과산화물 불균등화효소, Superoxide Dismutase)

> **핵심 3줄 요약 (Key Summary)**:
> 📍 정의: 세포 내 활성산소종([[ROS]])의 첫 관문인 초과산화물 음이온($\text{O}_2^{\bullet-}$)을 과산화수소($\text{H}_2\text{O}_2$)와 산소($\text{O}_2$)로 전환하는 일차 항산화 방어 효소다.
> 🧪 기전: 세포질(Cu/Zn-SOD1), 미토콘드리아 기질(Mn-SOD2), 세포외액(EC-SOD3)의 3종 동위효소가 구획별로 분담해 [[지질과산화]](MDA 생성)와 [[미토파지]] 붕괴를 방어한다.
> 🎯 임상·연구 해석: 혈청 SOD 활성 보존은 [[항암치료 유발 말초신경병증]] 등에서 [[산화 스트레스]] 억제 기전을 뒷받침하는 지표지만, 기전 표지 개선과 임상 증상 개선은 반드시 분리해 읽어야 한다.

---

## 📌 목차
1. [정의·구조](#1-정의구조)
2. [반응·기능](#2-반응기능)
3. [임상 의의 및 한의 연계](#3-임상-의의-및-한의-연계)
4. [논문 연결](#4-논문-연결)
5. [함께 보기](#5-함께-보기)

---

## 1. 정의·구조

- **분류**: 금속 보조인자(Cu, Zn, Mn)를 활성 부위에 결합한 산화환원효소(EC 1.15.1.1). 인체에는 위치와 금속 보조인자에 따라 세 가지 동위효소가 존재한다.

| 동위효소 | 유전자 | 금속 보조인자 | 세포 내 위치 | 주요 생리적 역할 |
| :--- | :--- | :--- | :--- | :--- |
| **SOD1** | *SOD1* | Cu / Zn | 세포질·미토콘드리아 막간공간 | 세포질 내 초과산화물 제거, 신경세포 생존 유지 |
| **SOD2** | *SOD2* | Mn | **미토콘드리아 기질** | 전자전달계 누출 $\text{O}_2^{\bullet-}$의 1차 중화, 미토콘드리아 보호 |
| **SOD3** | *SOD3* | Cu / Zn | 세포외기질·혈관내피 표면 | 혈관 내 산화질소(NO) 소실 방지 및 내피 보호 |

---

## 2. 반응·기능

```mermaid
graph LR
    O2["초과산화물 음이온 (O2•-)"] -->|SOD 촉매| H2O2["과산화수소 (H2O2) + O2"]
    H2O2 -->|카탈라아제 · GPx| H2O["물 (H2O) + O2"]
    O2 -->|SOD 결핍 시 축적| LPO["지질과산화 (MDA 상승) & 미토콘드리아 손상"]
```

- **촉매 반응**: $2\text{O}_2^{\bullet-} + 2\text{H}^+ \xrightarrow{\text{SOD}} \text{H}_2\text{O}_2 + \text{O}_2$. 생성된 $\text{H}_2\text{O}_2$는 카탈라아제(Catalase)와 글루타치온 과산화효소(GPx)가 물로 무독화해야 항산화 회로가 완결된다.
- **MDA와의 짝(Pair)**: 연구에서 SOD 활성(방어 축)과 말론디알데히드(MDA, 공격·[[지질과산화]] 손상 축)를 함께 측정하면 [[산화 스트레스]]의 양쪽 균형을 동시에 볼 수 있다.
- **미토콘드리아 품질관리**: 특히 미토콘드리아 내 Mn-SOD(SOD2)는 [[옥살리플라틴]] 등으로 손상된 전자전달계에서 뿜어져 나오는 활성산소를 중화해 [[후근신경절]] 뉴런의 [[미토파지]] 과부하와 축삭 변성을 늦춘다.

---

## 3. 임상 의의 및 한의 연계

- **말초신경병증 병태생리**: [[항암치료 유발 말초신경병증]]과 [[당뇨병성 말초신경병증]] 모두 신경조직 내 항산화 방어 고갈과 [[ROS]] 축적이 [[IL-1β]]·[[MCP-1]] 염증 연쇄와 맞물려 통각 과흥분을 유도한다.
- **치료제 연구의 교훈**: 레시틴화 SOD(PC-SOD) 제제를 [[옥살리플라틴]] 말초신경병증 예방에 직접 투여한 3상 시험(PROSPER)도 수행될 만큼 임상 표적으로 주목받았으나, 단일 외인성 효소 투여만으로 임상적 신경병증을 완전히 차단하기는 쉽지 않아 다표적·보조 전략이 함께 연구된다.
- **한의학 기전 연결**: [[황기계지오물탕]]([[황기]]·[[계지]]·[[백작약]]·[[생강]]·[[대추]])은 대장암 XELOX 항암 환자 혈청에서 [[지질과산화]] 지표(MDA) 상승을 억제하고 SOD 활성을 보존했다. 다만 진료실에서는 혈청 SOD 수치를 단독 치료 판정 지표로 쓰지 말고 [[CTCAE]] 신경병증 등급과 환자 증상으로 효과를 판단한다.

---

## 4. 논문 연결

- **Sun X, Fang Y, et al. (2026)**. Neuroprotection and prevention of oxaliplatin-induced neuropathy with Huangqi Guizhi Wuwu Decoction: a 12-center randomized, double-blind trial with mechanistic validation. *Phytomedicine*. 159:158539. [PMID: 42435525](https://pubmed.ncbi.nlm.nih.gov/42435525/) · [DOI: 10.1016/j.phymed.2026.158539](https://doi.org/10.1016/j.phymed.2026.158539)
  - `[연구 요약]` 12기관 이중눈가림 RCT(n=354) 혈청 ELISA 분석에서 [[황기계지오물탕]] 병용군이 위약 대비 MDA 및 [[IL-1β]]·[[MCP-1]] 상승을 억제하고 항산화 효소 SOD 활성을 보존함을 확인했다.
- **Yamazaki K, Kato T, et al. (2026)**. PROSPER: a phase III trial of lecithinized superoxide dismutase to prevent oxaliplatin-induced peripheral neuropathy in patients with colorectal cancer. *ESMO Gastrointest Oncol*. 13(Pt B):100353. [PMID: 42583153](https://pubmed.ncbi.nlm.nih.gov/42583153/)
  - `[연구 요약]` 대장암 환자의 옥살리플라틴 유발 말초신경병증 예방을 위해 레시틴화 SOD(PC-SOD)를 평가한 3상 임상시험으로, SOD 경로가 OIPN 예방의 직접적 약리 표적으로 검증되고 있음을 보여준다.

---

## 5. 함께 보기

- [[산화 스트레스]] · [[ROS]] · [[지질과산화]] · [[미토파지]] · [[후근신경절]] · [[황기계지오물탕]] · [[옥살리플라틴]] · [[항암치료 유발 말초신경병증]] · [[IL-1β]] · [[MCP-1]] · [[2026-12-03_통합의학약리학_개념학습]]

## 6. 출처 및 참고문헌
- McCord JM, Fridovich I (1969). Superoxide dismutase. An enzymic function for erythrocuprein (hemocuprein). *J Biol Chem*. 244(22):6049-55. [PMID 5389100](https://pubmed.ncbi.nlm.nih.gov/5389100/)
  - 대응 근거: 초과산화물 음이온($\text{O}_2^{\bullet-}$)의 불균등화 반응을 촉매하는 SOD 효소 기능을 최초로 규명한 원전.
- Fukai T, Ushio-Fukai M (2011). Superoxide dismutases: role in redox signaling, vascular function, and diseases. *Antioxid Redox Signal*. 15(6):1583-606. [PMID 21473702](https://pubmed.ncbi.nlm.nih.gov/21473702/)
  - 대응 근거: SOD1(Cu/Zn-세포질)·SOD2(Mn-미토콘드리아 기질)·SOD3(Cu/Zn-세포외액) 3종 동위효소의 구획별 분포, 산화질소(NO) 보호 및 산화환원 신호 조절 종설.
- Wang Y, Branicky R, Noë A, Hekimi S (2018). Superoxide dismutases: Dual roles in controlling ROS damage and regulating ROS signaling. *J Cell Biol*. 217(6):1915-1928. [PMID 29669742](https://pubmed.ncbi.nlm.nih.gov/29669742/)
  - 대응 근거: 활성산소 손상 억제(지질과산화·미토콘드리아 보호)와 생리적 ROS 신호 전달의 이중 역할을 정리한 세포생물학 종설.
- Salama M, Barnes D, Georghiou A, et al. (2025). Anti-oxidative stress therapies prevent severe chemotherapy-induced peripheral neuropathy in colorectal cancer patients treated with oxaliplatin: a systematic review and meta-analysis. *Front Oncol*. 15:1642552. [PMID 41001014](https://pubmed.ncbi.nlm.nih.gov/41001014/)
  - 대응 근거: 옥살리플라틴 유발 말초신경병증(OIPN) 병태생리에서 산화 스트레스 축과 항산화 중재의 예방 효과를 평가한 메타분석.
- Sun X, Fang Y, Yang X, et al. (2026). Neuroprotection and prevention of oxaliplatin-induced neuropathy with Huangqi Guizhi Wuwu Decoction: a 12-center randomized, double-blind trial with mechanistic validation. *Phytomedicine*. 159:158539. [PMID 42435525](https://pubmed.ncbi.nlm.nih.gov/42435525/)
  - 대응 근거: 대장암 XELOX 항암 환자 12기관 이중눈가림 RCT에서 황기계지오물탕의 혈청 MDA·염증성 사이토카인 억제 및 SOD 활성 보존 기전 검증.
- Yamazaki K, Kato T, Yamada T, et al. (2026). PROSPER: a phase III trial of lecithinized superoxide dismutase to prevent oxaliplatin-induced peripheral neuropathy in patients with colorectal cancer. *ESMO Gastrointest Oncol*. 13(Pt B):100353. [PMID 42583153](https://pubmed.ncbi.nlm.nih.gov/42583153/)
  - 대응 근거: 레시틴화 SOD(PC-SOD) 외인성 제제의 옥살리플라틴 말초신경병증 예방 효과를 검증한 3상 임상시험(PROSPER).
