<div align="center">

<img src="./assets/heechan-industrial-ai-profile-banner-v6.jpg" alt="Heechan Choi’s portfolio in semiconductor manufacturing and maritime AI" width="100%" />

# Heechan Choi

**Semiconductor metrology · Manufacturing data analysis · Smart manufacturing**

[![5 projects](https://img.shields.io/badge/PROJECTS-5-39D6C4?style=for-the-badge&labelColor=0B1117)](#대표-프로젝트--featured-projects)
[![FabGuard AI live demo](https://img.shields.io/badge/LIVE-FABGUARD_AI-E4A83D?style=for-the-badge&labelColor=0B1117&logo=vercel&logoColor=white)](https://fabguard-ai.vercel.app/?lang=en#summary)
[![Technical collaboration](https://img.shields.io/badge/OPEN_TO-TECHNICAL_COLLABORATION-5A91B8?style=for-the-badge&labelColor=0B1117)](#기술-협업--technical-collaboration)

I studied embedded systems at Tech University of Korea and minored in smart manufacturing.<br>
I was the first author of two maritime AI papers in the ACK 2026 proceedings.

**If you could review only 40 of 392 production records, which would you choose?**

In a time-ordered test on UCI SECOM, [FabGuard AI](https://github.com/heechan9/fabguard-ai)’s top 40 included **5 of 24 known failures**. A random sample of 40 would contain **2.45 failures on average**. This result is **preliminary** because the evaluation data was [reviewed during development](https://github.com/heechan9/fabguard-ai/blob/main/docs/TEST_EXPOSURE.md).

**[Try the English demo](https://fabguard-ai.vercel.app/?lang=en#summary)** · [Results and limitations](https://github.com/heechan9/fabguard-ai/blob/main/results/v1/RESULTS_SUMMARY.md) · [AI use and contributions (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/governance/AI_USAGE.md)

</div>

| Project · English overview | My contribution |
|---|---|
| [FabGuard AI](https://github.com/heechan9/fabguard-ai/blob/main/docs/MELBOURNE_COLLABORATION.md) | I defined the inspection problem and compared ranked and random selection for the same number of checks. |
| [Bunkering AI](https://github.com/heechan9/bunkering-ai/blob/main/README.en.md) | I led the team and used a safety stock rule to benchmark ship refueling policies across 100 simulated voyages. |
| [PaulGuard](https://github.com/heechan9/AdversarialAI_Security/blob/main/README.en.md) | I ran tests on Windows to see how image filters affected two classifiers across 781 ship images. |

## 사용 언어와 기술 | Languages and tools

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111827)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Data analysis & machine learning**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![Gymnasium](https://img.shields.io/badge/Gymnasium-0081A5?style=flat-square)

**Web & visualization**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**Testing & collaboration**

![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

These tools appear in my research and team projects. The project notes below describe my role and the evidence behind each result.

## 대표 프로젝트 | Featured projects

### 01 · [FabGuard AI](https://github.com/heechan9/fabguard-ai) — 반도체 검사 우선순위

<a href="https://github.com/heechan9/fabguard-ai"><img src="./assets/projects/fabguard.svg" alt="FabGuard AI 프로젝트 미리보기" width="100%" /></a>

**Data analysis** · Python · NumPy · pandas · scikit-learn · Matplotlib<br>
**Web demo** · JavaScript · HTML · CSS · Vercel

검사할 수 있는 물량이 정해졌을 때 어떤 생산 기록부터 살펴볼지 연구했습니다. 공개 제조 데이터 UCI SECOM 1,567건을 시간순으로 나눠 앞선 기록으로 학습하고, 이후 392건으로 평가했습니다.

- **점검 결과** · 상위 40건에 불량 24건 중 5건이 포함됐고, 19건은 점검 범위 밖에 있었습니다. 무작위로 40건을 뽑을 때의 기대값은 2.45건입니다.
- **한계** · 평균 정밀도(AP)는 교차검증 0.216에서 이후 평가 구간 0.094로 떨어졌습니다. [개발 중 평가 데이터를 확인](https://github.com/heechan9/fabguard-ai/blob/main/docs/TEST_EXPOSURE.md)한 잠정치이며, 독립된 생산 로트에서 추가 검증이 필요합니다.
- **내 역할** · 연구 질문과 점검 범위를 정하고 AI 도구로 구현한 실험의 결과를 해석했습니다. [기여 기록](https://github.com/heechan9/fabguard-ai/blob/main/docs/governance/AI_USAGE.md)

[한국어 데모](https://fabguard-ai.vercel.app/) · [추가 검증](https://github.com/heechan9/fabguard-ai/blob/main/docs/PHASE1_ADVANCED_VALIDATION.md) · [합격 판정보다 점검 순서를 다룬 이유](docs/PROJECT_NOTES.md#fabguard-ai)

### 02 · [Bunkering AI](https://github.com/heechan9/bunkering-ai) — 선박 급유 정책 비교

<a href="https://github.com/heechan9/bunkering-ai"><img src="./assets/projects/bunkering.svg" alt="Bunkering AI 프로젝트 미리보기" width="100%" /></a>

**Simulation** · Python · Gymnasium · PyTorch · Double DQN<br>
**Ocean Lab** · TypeScript · React<br>
**U01 checks** · C++17 · CMake

팀장으로 안전재고 기준을 정하고 합성 항해 100회에서 급유 정책을 비교했습니다. Double DQN은 평균 보상이 가장 높았지만 항해당 급유가 **5.31회**로 안전재고 규칙의 **1.00회**보다 잦았고, 모의 비용지수도 더 높았습니다. 보상값만으로 비용 절감을 판단하기 어려웠습니다.

[기여 기록](https://github.com/heechan9/bunkering-ai/blob/main/CONTRIBUTIONS.md) · [평가 결과](https://github.com/heechan9/bunkering-ai/blob/main/docs/technical/official_evaluation.md) · [보상과 비용이 다른 방향을 가리켰을 때](docs/PROJECT_NOTES.md#bunkering-ai)

### 03 · [PaulGuard](https://github.com/th0oel/26_AdversarialAIsecurity) — 선박 영상 분류 신뢰성

<a href="https://github.com/th0oel/26_AdversarialAIsecurity"><img src="./assets/projects/adversarial.svg" alt="PaulGuard 선박 영상 분류 프로젝트 미리보기" width="100%" /></a>

**Image classification** · Python · TensorFlow · Keras · NumPy · MobileNetV2<br>
**MARIS** · TypeScript · React

Windows에서 선박 이미지 781장으로 두 모델을 평가하고 필터를 비교했습니다. MobileNetV2의 정확도는 원본에서 **78.5%**, FGSM 교란(ε = 0.01)을 가한 이미지에서 **12.4%**였습니다. 영상 검사 모델을 평가할 때 입력 변화에 따른 성능도 따로 확인해야 하는 이유입니다.

[기여 기록](https://github.com/th0oel/26_AdversarialAIsecurity/blob/main/CONTRIBUTIONS.md) · [팀 실험 결과](https://github.com/th0oel/26_AdversarialAIsecurity/blob/main/docs/CURRENT_RESEARCH_STATUS.md) · [내 포크](https://github.com/heechan9/AdversarialAI_Security) · [로컬 재현과 외부 검증을 구분하기](docs/PROJECT_NOTES.md#adversarial-ai-security)

<details>
<summary><b>추가 실험 자료와 연구 계획</b></summary>

[급유 정책의 연료수지와 보상 검토](https://github.com/heechan9/bunkering-ai/blob/main/docs/technical/reward_diagnostics_results_4seed.md)

[PaulGuard 팀 공식 저장소](https://github.com/th0oel/26_AdversarialAIsecurity) · [내 포크의 영문 설명](https://github.com/heechan9/AdversarialAI_Security/blob/main/README.en.md)

[FabGuard 실험 계획](https://github.com/heechan9/fabguard-ai/blob/main/docs/validation/EXPERIMENT_CONTRACT.md) · [향후 연구 계획](https://github.com/heechan9/fabguard-ai/blob/main/docs/project/ROADMAP.md)

</details>

## 데이터 검증과 탐색 연구 | Other work

### 04 · [TriGuard AI](https://github.com/heechan9/triguard-ai) — 공공데이터 통합과 품질 점검

<a href="https://github.com/heechan9/triguard-ai"><img src="./assets/projects/triguard.svg" alt="TriGuard AI 프로젝트 미리보기" width="100%" /></a>

**Data integration** · Python · pandas · NumPy<br>
**Dashboard** · Streamlit · JavaScript · HTML · CSS

5개 기관의 공공데이터 12종을 통합하는 팀 프로젝트를 이끌었습니다. 배포 전 원본 교체, 행 누락과 중복, 전국 합계 불일치를 점검했습니다. [검증 기록](https://github.com/heechan9/triguard-ai/blob/main/docs/LECTURE_APPLICATION.md)

### 05 · [MelSpace](https://github.com/heechan9/Melspace) — 우주선 텔레메트리 예비 분석

<a href="https://github.com/heechan9/Melspace"><img src="./assets/projects/melspace.svg" alt="MelSpace — NASA 공개 우주선 텔레메트리 이상 구간 탐지 연구. 궤도·그래프는 개념도이며 실제 실험 결과가 아님" width="100%" /></a>

**Pilot analysis** · Python · NumPy · Control charts (SPC)

NASA 공개 텔레메트리 A-1 채널의 학습 데이터를 예비 분석했습니다. 자체 탐지기 구현과 테스트 데이터 평가는 후속 과제입니다.

<details>
<summary>데이터 검증 방법과 예비 분석의 한계</summary>

**MelSpace** · 학습 데이터 첫 열의 기준 구간에서 값이 일정해 기존 관리도로 경보율을 계산할 수 없었습니다. 점검량과 포착 건수는 합성 예제로 검산했습니다. [첫 예비 분석](https://github.com/heechan9/Melspace/blob/main/research/pilot/README.md)

**TriGuard AI** · 서비스 방향과 검증 요구사항을 정하고 결과를 검토했습니다. 위험점수와 실제 사후 지표 간의 관계는 아직 검증하지 않았습니다. [기여 기록](https://github.com/heechan9/triguard-ai/blob/main/CONTRIBUTIONS.md) · [표시 수치를 원자료와 다시 대조하기](docs/PROJECT_NOTES.md#triguard-ai)

**설비 데이터 품질** · 로컬 Fledge 환경에서 수집·재시작·중복 처리를 점검했습니다. 공개 태양광 시계열로 결측을 확인하고 합성 데이터로 개별값 관리도 기반 CSV 점검을 시험했습니다.

</details>

## 경험과 기반 | Experience

한국공학대학교에서 임베디드시스템공학을 전공하고 스마트팩토리를 부전공했습니다. 한양대학교 ERICA에서 TFT 제작과 전기적 특성 평가를 실습했고, 한국공학대학교에서 패키지 휨 측정과 X선 검사를 경험했습니다.

<details>
<summary>산업 R&D · 팀 프로젝트 · 반도체 및 제조 교육</summary>

| 영역 | 경험 |
|---|---|
| 학력 | 한국공학대학교 전자공학부 임베디드시스템공학 전공 · 스마트팩토리 부전공 졸업 |
| 산업 R&D | 미래내일 일경험 — 대유에이텍 R&D 연구소 선행연구팀, 2024 |
| 반도체 공정 교육 | 데이터기반 반도체 Photo 공정(NCS, 코멘토), 2026 · FAB 공정실습(서울테크노파크), 2026 |
| 반도체 설비·소자 교육 | 설비기술 직무부트캠프 〈반도체 장비 엔지니어 A to Z〉(코멘토), 2025 · 첨단산업 인재양성 부트캠프 〈반도체 소자 및 설계〉(한국공학대), 2023~2024 |
| 해양 ICT | 스마트해운물류×ICT 멘토링 — Bunkering AI 팀장, PaulGuard 팀원, 2026 |
| 국제협업 | G-STAR×Hanoi — 한·베 EV 배터리 소재 공급망 및 생산입지 분석 |

| 구분 | 과정 | 기관 | 기간 | 시간 |
|---|---|---|---|---|
| 공정 | 데이터기반 반도체 Photo 공정 (NCS 반도체개발 19030601) | 고용노동부 K-Digital Credit · ㈜코멘토 | 2026.05~06 | |
| 공정 | FAB 공정실습 | 서울테크노파크 | 2026.09.15 | |
| 산업·직무 | 반도체 산업·직무 과정 | 서울과학기술대학교 × ㈜테크맥스 | 2026.07~09 | |
| 산업·직무 | One Shot 반도체 커리어 트랙 | 이공계 핵심인재양성 평생교육원(렛유인) | 2026.03~04 | 44시간 |
| 특강 | 반도체 패키징 기술 특강 (첨단 AI 칩용, 김진규 강사) | 중소벤처기업부 · 중소벤처기업진흥공단 · 한국공학대학교 | 2025.12.05 | 6시간 |
| 설비 | 설비기술 직무부트캠프 〈반도체 장비 엔지니어 A to Z〉 | ㈜코멘토 | 2025.06~07 | |
| 소자 | 첨단산업 인재양성 부트캠프 〈반도체 소자 및 설계〉 | 교육부 · 한국공학대학교 반도체인력양성사업단 | 2023.10.20~2024.02.23 | |
| 스마트제조 | 스마트공장 실무과정 (개론·생산관리·SSD 제품 생산·MES) | 중소벤처기업부 · 중소벤처기업진흥공단 | 2023.05~08 | |

</details>

## 기술 협업 | Technical collaboration

I welcome feedback on inspection priorities, sensor data quality, and evaluation methods. [Read the FabGuard research brief](https://github.com/heechan9/fabguard-ai/blob/main/docs/MELBOURNE_COLLABORATION.md) or open an issue in the relevant repository.
