<div align="center">

<img src="./assets/heechan-industrial-ai-profile-banner-v6.jpg" alt="스마트 항만, 반도체 팹, 산업 AI 관제 시스템을 연결한 최희찬의 산업 AI 포트폴리오" width="100%" />

# Heechan Choi

I’m an electronics engineering graduate focused on semiconductor metrology, quality, and smart manufacturing.

**If you could review only 40 of 392 production records, which would you choose?**

In a time-ordered evaluation on UCI SECOM, [FabGuard AI](https://github.com/heechan9/fabguard-ai)’s top 40 included **5 of 24 known failures**. A random sample of 40 would contain **2.45 on average**.<br>
This result is **preliminary** because the evaluation data was [reviewed during development](https://github.com/heechan9/fabguard-ai/blob/main/docs/TEST_EXPOSURE.md).

**[Try the English demo](https://fabguard-ai.vercel.app/?lang=en#summary)** · [Results and limitations](https://github.com/heechan9/fabguard-ai/blob/main/results/v1/RESULTS_SUMMARY.md) · [AI use and contributions (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/governance/AI_USAGE.md)

</div>

| Project · English overview | My contribution |
|---|---|
| [FabGuard AI](https://github.com/heechan9/fabguard-ai/blob/main/docs/MELBOURNE_COLLABORATION.md) | I set the scope of the study and compared ranked and random selection for the same number of inspections. |
| [Bunkering AI](https://github.com/heechan9/bunkering-ai/blob/main/README.en.md) | I led the team and used a safety stock rule as a benchmark for comparing refueling policies in simulated voyages. |
| [PaulGuard](https://github.com/heechan9/AdversarialAI_Security/blob/main/README.en.md) | I tested two classifiers on 781 ship images and compared image filters in a Windows environment. |

<div align="center">

### 반도체·스마트제조에서 데이터로 무엇을 먼저 점검할지 정하고, 그 판단의 근거와 한계를 검증합니다

한국공학대학교 전자공학부 임베디드시스템공학을 전공하고 스마트팩토리를 부전공으로 졸업했습니다.<br>
2026년에는 공개 반도체 제조데이터 분석, 해양 운항 시뮬레이션, 선박 영상 AI와 법률 AI 안전성 검증 프로젝트를 진행했습니다.<br>
**반도체 공정·품질·수율과 스마트제조 분야**에서 일하는 것을 목표로 합니다.

[![대표 프로젝트](https://img.shields.io/badge/대표_프로젝트-5개-39D6C4?style=for-the-badge&labelColor=0B1117)](#대표-프로젝트--featured-projects)
[![실행 데모](https://img.shields.io/badge/LIVE-FABGUARD_AI-E4A83D?style=for-the-badge&labelColor=0B1117&logo=vercel&logoColor=white)](https://fabguard-ai.vercel.app/)
[![협업](https://img.shields.io/badge/OPEN_TO-TECHNICAL_COLLABORATION-5A91B8?style=for-the-badge&labelColor=0B1117)](#기술-협업--technical-collaboration)

</div>

## 프로젝트와 제조 분야의 연결

| 프로젝트 | 다룬 문제 | 제조 분야로 가져가려는 역량 |
|---|---|---|
| FabGuard AI | 불량 비율이 낮은 데이터에서 점검 순서 정하기 | 검사·재검 우선순위 설계, 시간순 평가 |
| Bunkering AI | 연료 구매 정책을 안전성과 비용으로 비교 | 재고 보충·운영 정책을 여러 지표로 비교 |
| PaulGuard | 선박 영상 분류 모델의 입력 교란 취약성 | 비전 검사 모델의 신뢰성 평가 |
| TriGuard AI | 여러 기관 데이터를 통합한 지역 위험 점검 | 이종 데이터 통합과 배포 전 정합성 검증 |
| Judicial AI Safety Lab | 법률 AI의 근거·변경 이력과 사람 검토 절차 점검 | 근거 추적, 변경 영향 검토, 검증 상태 관리 |

## 대표 프로젝트 | Featured projects

프로젝트의 주제와 작업 범위를 정하고, AI 도구와 팀원에게 작업을 나눠 진행했습니다. Adversarial AI에서는 제 PC에서 모델 평가와 필터 비교 실험을 실행하고, 원본 결과 파일을 검토에 사용했습니다. 구현과 검토에 참여한 도구, 제가 수행한 일, 팀원의 기여는 프로젝트별 기록에 남겼습니다.

### 01 · [FabGuard AI](https://github.com/heechan9/fabguard-ai) — 반도체 생산 건 우선점검

<a href="https://github.com/heechan9/fabguard-ai"><img src="./assets/projects/fabguard.svg" alt="FabGuard AI 프로젝트 미리보기" width="100%" /></a>

검사 여력이 제한된 현장에서, 엔지니어가 어떤 생산 건부터 점검할지 정하는 문제를 선택했습니다. 공개 반도체 생산데이터 UCI SECOM(1,567건, 익명 측정변수 590개, Fail 비율 6.6%)으로 점검 순서를 매기고, 일부만 점검했을 때 Fail을 얼마나 찾는지 평가했습니다. 자동 합격/불합격 판정은 범위에서 제외하고, 점검할 순서를 제안하는 데 집중했습니다. 앞 75% 기간으로 학습한 모델로 뒤 25% 기간을 순위화했습니다. 같은 모델을 0.5 임계값으로 분류하면 평가 구간의 Fail 24건을 하나도 찾지 못해, 순위 기반으로 정의한 이유를 뒷받침했습니다.

평가 구간 392건에서 위험 상위 10%인 40건을 점검했을 때 **Fail 24건 중 5건을 포착**했습니다. 같은 수를 무작위로 점검할 때의 기대값(40 × 24/392 ≈ 2.45건)의 약 2배입니다(V1 모델). [개발 중 평가 데이터를 미리 확인](https://github.com/heechan9/fabguard-ai/blob/main/docs/TEST_EXPOSURE.md)했기 때문에 이 결과는 **잠정치**입니다. 평균 정밀도(AP)는 학습 구간 교차검증 0.216에서 이후 평가 구간 0.094로 떨어졌습니다. 독립된 제조 데이터로 다시 검증해야 합니다.

> **내 역할** · UCI SECOM으로 고위험 생산 건의 점검 순서를 다루는 주제를 선정하고, 초기 실험 계약과 활용 범위를 제시했습니다. 결과 해석과 공개할 내용을 검토하고 최종 배포를 결정했습니다. [기여 기록](https://github.com/heechan9/fabguard-ai/blob/main/docs/governance/AI_USAGE.md)

**근거:** [실행 데모](https://fabguard-ai.vercel.app/) · [V1 결과와 한계](https://github.com/heechan9/fabguard-ai/blob/main/results/v1/RESULTS_SUMMARY.md) · [보정·부트스트랩 등 추가 검증](https://github.com/heechan9/fabguard-ai/blob/main/docs/PHASE1_ADVANCED_VALIDATION.md) · [실험 계약](https://github.com/heechan9/fabguard-ai/blob/main/docs/validation/EXPERIMENT_CONTRACT.md) · [로드맵](https://github.com/heechan9/fabguard-ai/blob/main/docs/project/ROADMAP.md)

**개발 노트:** [합격 판정보다 점검 순서를 다룬 이유](docs/PROJECT_NOTES.md#fabguard-ai)

---

### 02 · [Bunkering AI](https://github.com/heechan9/bunkering-ai) — 선박 연료 구매 정책 비교

<a href="https://github.com/heechan9/bunkering-ai"><img src="./assets/projects/bunkering.svg" alt="Bunkering AI 프로젝트 미리보기" width="100%" /></a>

선박은 연료가 떨어지면 안 되지만, 필요 이상으로 자주 급유하면 비용과 운용 부담이 커집니다. 2026 스마트해운물류×ICT 멘토링에서 팀장을 맡아, 가격·환율·잔량·잔여 항로를 보고 급유 여부를 정하는 정책을 비교했습니다. 초기 규칙 2종은 대부분의 항해에서 연료가 고갈됐습니다. 안정적으로 도착하는 정책과도 비교하기 위해 안전재고 규칙을 추가하고, 규칙 3종과 Double DQN을 같은 난수 조건의 가상 항해 100회로 평가했습니다.

합성 시뮬레이션에서 Double DQN과 안전재고 규칙은 각각 100회 모두 목적지에 도착했습니다. DQN은 평균 보상이 가장 높았지만, 항해당 급유 행동이 5.31회로 안전재고 규칙(1.00회)보다 많았고 합성 비용지수도 847,118 대 545,393으로 높았습니다. 이 환경의 보상은 가격이 평균보다 낮을 때 급유하면 가점을 주지만 구매량과 구매비용은 반영하지 않습니다. 따라서 **보상을 높이는 행동과 비용을 줄이는 행동이 어긋날 수 있다**는 점을 확인했습니다. 구매비용과 잔여 연료를 보상에 반영하는 설계는 후속 실험 후보입니다.

> **내 역할** · 팀장으로 문제와 요구사항을 정하고, State·Action·Reward 및 평가지표의 방향을 검토했습니다. 안전재고 기준선의 요구사항을 정의하고, AI 지원 구현 후 팀원이 Windows에서 별도로 재현·검토하도록 작업을 나눴습니다. 결과 검토, 멘토링 대응과 보고서 통합을 맡았으며, 독립 재현과 병합은 이현수가 수행했습니다. [기여 기록](https://github.com/heechan9/bunkering-ai/blob/main/CONTRIBUTIONS.md)

**근거:** [저장소](https://github.com/heechan9/bunkering-ai) · [공식 평가와 해석 범위](https://github.com/heechan9/bunkering-ai/blob/main/docs/technical/official_evaluation.md) · [연료수지·보상 진단](https://github.com/heechan9/bunkering-ai/blob/main/docs/technical/reward_diagnostics_results_4seed.md)

**개발 노트:** [보상과 비용이 다른 방향을 가리켰을 때](docs/PROJECT_NOTES.md#bunkering-ai)

---

### 03 · [PaulGuard (Adversarial AI Security)](https://github.com/th0oel/26_AdversarialAIsecurity) — 선박 영상 분류 모델 강건성

<a href="https://github.com/th0oel/26_AdversarialAIsecurity"><img src="./assets/projects/adversarial.svg" alt="PaulGuard 선박 영상 분류 프로젝트 미리보기" width="100%" /></a>

선박 이미지를 잘 분류하는 모델이 입력에 작은 교란을 줬을 때도 같은 성능을 유지하는지 시험했습니다. 같은 멘토링 과정의 팀 프로젝트로, CNN·MobileNetV2의 정상 정확도를 기준선으로 두고 FGSM 교란 강도(ε)에 따른 변화를 측정했습니다. 공격 성공률은 원래 맞힌 이미지만 분모로 삼아 계산했고, ε=0에서 정상 평가 결과와 일치하는지 확인했습니다.

공개 이미지 781장에서 정상 정확도가 더 높았던 MobileNetV2(78.5%)는 ε=0.01 교란에서 12.4%까지 떨어졌고, CNN은 64.5%에서 41.6%가 됐습니다. 이 실험에서는 정상 정확도가 높은 모델이 교란에 더 강하지 않았습니다. 비전 모델은 정상 정확도와 별도로 입력 변화 조건에서도 시험해야 한다는 점을 보여 준 결과입니다. 단순 필터 방어의 비교 결과는 저장소에 정리했습니다.

> **내 역할** · 검증 범위와 저장소 통합 조건을 정하고, Windows PC에서 원본 781장과 두 모델로 테스트·근거 감사를 직접 실행했습니다(PR #3·#11). 가우시안·평균 필터 비교 실험도 직접 실행해 원본 결과 파일을 제공했습니다. 감사 도구는 Jules의 구현을 Codex가 다시 검토하며 잘못된 입력이 검사를 통과하는 경우를 보완했습니다. 저는 검토 범위와 통합 조건을 정했고, 이미지 시각 검토는 팀원이 수행했습니다. [기여 기록](https://github.com/th0oel/26_AdversarialAIsecurity/blob/main/CONTRIBUTIONS.md)

**근거:** [팀 공식 저장소](https://github.com/th0oel/26_AdversarialAIsecurity) · [내 포크](https://github.com/heechan9/AdversarialAI_Security) · [내 포크의 영문 설명](https://github.com/heechan9/AdversarialAI_Security/blob/main/README.en.md) · [FGSM·필터 방어 결과](https://github.com/th0oel/26_AdversarialAIsecurity/blob/main/docs/CURRENT_RESEARCH_STATUS.md)

**개발 노트:** [로컬 재현과 외부 검증을 구분하기](docs/PROJECT_NOTES.md#adversarial-ai-security)

---

### 04 · [TriGuard AI](https://github.com/heechan9/triguard-ai) — 공공데이터 기반 지역 병력운용 위험 점검

<a href="https://github.com/heechan9/triguard-ai"><img src="./assets/projects/triguard.svg" alt="TriGuard AI 프로젝트 미리보기" width="100%" /></a>

병무청·질병관리청·방위사업청 등 5개 기관의 데이터 12종은 형식과 기준이 달라, 지방청별 인력 운용 위험을 한눈에 비교하기 어렵습니다. 2026 공공데이터·AI 활용 경진대회 팀 프로젝트로, 인력·감염병·물자 지표를 합친 위험점수와 지도 대시보드를 만들었습니다. 담당자가 원자료 시점과 세부 지표를 확인한 뒤 판단하도록 설계했습니다. 공개 통계 화면에는 정의한 원본 대조 항목의 불일치를 배포 전에 탐지하는 검증기를 두었습니다. 대조 항목은 원본 해시, 연도·지방청 키 중복, 행 누락, 수치, 전국 합계, 다운로드 CSV입니다.

검증기가 잘못된 데이터를 실제로 거부하는지도 확인했습니다. 원본 교체, 행 중복·누락, 수치 변경, 다운로드 파일 손상, 잘못된 인원 수 값을 주입한 사례에서 각 불일치를 탐지했고, 검증에 실패하면 새 배포 산출물을 만들지 않도록 연결했습니다. 위험점수는 아직 실제 사후 지표와 비교해 검증하지 않았습니다.

> **내 역할** · 서비스 방향과 요구사항을 정하고, 사용할 공공데이터와 활용 시나리오를 선정했습니다. 구현 결과를 검토하고 저장소 운영을 맡았습니다. [기여 기록](https://github.com/heechan9/triguard-ai/blob/main/CONTRIBUTIONS.md)

**근거:** [저장소](https://github.com/heechan9/triguard-ai) · [요구사항–검증 연결표](https://github.com/heechan9/triguard-ai/blob/main/docs/LECTURE_APPLICATION.md)

**개발 노트:** [표시 수치를 원자료와 다시 대조하기](docs/PROJECT_NOTES.md#triguard-ai)

---

### 05 · [Judicial AI Safety Lab](https://github.com/heechan9/judicial-ai-safety-lab) — 법률 AI 근거 검증과 사람 검토

<a href="https://github.com/heechan9/judicial-ai-safety-lab"><img src="./assets/projects/judicial-dike.png" alt="디케와 저울을 모티브로 한 Judicial AI Safety Lab — 근거 확인과 사람 검토" width="100%" /></a>

법률 AI가 인용한 자료를 다시 확인할 때 출처와 법령 변경 여부, 아직 확인하지 못한 근거를 한곳에서 볼 수 있도록 연구용 도구를 만들었습니다. 이 도구에 앞선 네 프로젝트에서 사용한 기준선 비교·근거 추적·변경 감지 방법을 연결했습니다. 검토할 자료와 코드 버전을 고정해 결과를 추적하고, 자동 처리 후에는 사람의 검토를 기다리도록 구성했습니다. 사람이 검토 결과를 기록해야 최종 검토 패키지를 만들 수 있습니다.

PC에서 공식 자료를 수집하는 과정에서는 인증 실패 응답도 정상 자료로 집계되는 문제가 드러났습니다. 이후 판례 상세정보의 필수 항목과 요청·응답의 판례 번호를 대조하고, 오류 응답은 수집 실패로 처리하도록 보완했습니다.

**공식 판례 30건의 상세자료 수집과 식별정보 대조를 완료**했고, 30건 모두 평가 전 자료 검사를 통과했습니다(v13 고정 평가 대상). 해당 자료를 바탕으로 평가 산출물과 전문가용 검토 자료를 구성했습니다. 이는 자료의 출처와 평가 준비 상태를 확인한 결과이며, 법률 판단의 정확도를 뜻하지는 않습니다. 실제 전문가 평가는 아직 시작 전입니다. 공식 법원 시스템이 아닌 연구용 프로젝트로, 근거 확인과 사람 검토 절차를 다룹니다.

> **내 역할** · 연구문제와 활용 범위를 정하고, 기존 프로젝트에서 가져올 검증 방법을 선택했습니다. 제 노트북의 Anaconda 환경에서 자료 수집·검증을 실행했고, 이 과정에서 드러난 오류는 AI 지원으로 검증 로직을 보완했습니다. 근거 자료 검토, 최종 통합 여부 결정과 저장소 운영을 맡았습니다. [기여 기록](https://github.com/heechan9/judicial-ai-safety-lab/blob/main/CONTRIBUTORS.md)

**근거:** [웹 데모](https://heechan9.github.io/judicial-ai-safety-lab/) · [30건 자료 검증 현황](https://github.com/heechan9/judicial-ai-safety-lab/blob/main/docs/V13_REAL_DATA_STATUS.md) · [수집 오류와 검증 보완](https://github.com/heechan9/judicial-ai-safety-lab#v120--fail-closed-official-detail-payload-validation) · [저장소](https://github.com/heechan9/judicial-ai-safety-lab)

**개발 노트:** [응답 파일이 생겼다고 자료 수집 성공은 아니었다](docs/PROJECT_NOTES.md#judicial-ai-safety-lab)

## 현재 작업 | Current work

### [MelSpace](https://github.com/heechan9/Melspace) — 우주선 텔레메트리 이상 구간 탐지 (A-1 학습 데이터 예비 분석)

<a href="https://github.com/heechan9/Melspace"><img src="./assets/projects/melspace.svg" alt="MelSpace — NASA 공개 우주선 텔레메트리 이상 구간 탐지 연구. 궤도·그래프는 개념도이며 실제 실험 결과가 아님" width="100%" /></a>

NASA 공개 데이터의 A-1 채널로 [첫 예비 분석](https://github.com/heechan9/Melspace/blob/main/research/pilot/README.md)을 진행했습니다. 학습 데이터 첫 열의 기준 구간에서 값이 일정해 기존 관리도로 경보율을 계산할 수 없었습니다. 점검량과 포착 건수는 합성 예제로 검산했습니다. **자체 탐지기 구현과 실제 테스트 데이터 평가는 아직 남아 있습니다.**

- **산업설비 시계열 데이터 품질.** FabGuard에서 설비 데이터 처리를 시험했습니다. 로컬 Fledge v3.1.0과 연동해 수집·재시작·중복 처리를 확인했고, Solar Data Tools로 공개 태양광 발전 시계열(호주·영국·프랑스 등)의 결측·품질 리포트를 생성했습니다. 실제 설비 센서 데이터가 아니라 공개 시계열에 품질 점검 방법을 먼저 적용해 본 단계입니다.
- **SPC 점검.** 개별값 관리도(NIST 식) 기반 CSV 점검 도구를 합성 데이터로 구현했습니다.

## 기술 협업 | Technical collaboration

산업 데이터 품질, 제한된 점검 여력에서의 위험 순위화, 산업설비 시계열 분야의 기술 검토와 협업을 환영합니다. 관련 저장소의 Issue에 문제, 데이터 범위, 기대하는 결과를 남겨 주세요.

*Open to issue-based technical review on industrial data quality, risk ranking under inspection budgets, and equipment time-series pipelines. See the [FabGuard review brief](https://github.com/heechan9/fabguard-ai/blob/main/docs/MELBOURNE_COLLABORATION.md).*

## 경험과 기반 | Experience

At Tech University of Korea, I majored in embedded systems and minored in smart manufacturing. I was the first author of two maritime AI papers in the ACK 2026 proceedings.

| 영역 | 경험 |
|---|---|
| 학력 | 한국공학대학교 전자공학부 임베디드시스템공학 전공 · 스마트팩토리 부전공 졸업 |
| 산업 R&D | 미래내일 일경험 — 대유에이텍 R&D 연구소 선행연구팀, 2024 |
| 반도체 공정 교육 | 데이터기반 반도체 Photo 공정(NCS, 코멘토), 2026 · FAB 공정실습(서울테크노파크), 2026 |
| 반도체 설비·소자 교육 | 설비기술 직무부트캠프 〈반도체 장비 엔지니어 A to Z〉(코멘토), 2025 · 첨단산업 인재양성 부트캠프 〈반도체 소자 및 설계〉(한국공학대), 2023~2024 |
| 해양 ICT | 스마트해운물류×ICT 멘토링 — Bunkering AI 팀장, Adversarial AI 팀원, 2026 |
| 국제협업 | G-STAR×Hanoi — 한·베 EV 배터리 소재 공급망 및 생산입지 분석 |

<details>
<summary><b>반도체·제조 교육 전체 목록</b></summary>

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

## 사용 기술 | Working stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Gymnasium](https://img.shields.io/badge/Gymnasium-0081A5?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
