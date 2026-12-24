<div align="center">

**🇺🇸 English** · [🇰🇷 한국어](https://github.com/heechan9/heechan9/blob/main/README.ko.md)

<img src="./assets/heechan-industrial-ai-profile-banner-v6.jpg" alt="Heechan Choi’s portfolio in semiconductor manufacturing and maritime AI" width="100%" />

# Heechan Choi

**Semiconductor metrology · Manufacturing data analysis · Smart manufacturing**

[![5 projects](https://img.shields.io/badge/PROJECTS-5-39D6C4?style=for-the-badge&labelColor=0B1117)](#featured-projects)
[![FabGuard AI live demo](https://img.shields.io/badge/LIVE-FABGUARD_AI-E4A83D?style=for-the-badge&labelColor=0B1117&logo=vercel&logoColor=white)](https://fabguard-ai.vercel.app/?lang=en#summary)
[![Research portfolio](https://img.shields.io/badge/RESEARCH-PORTFOLIO-7DC9FA?style=for-the-badge&labelColor=0B1117)](https://heechan-choi-research.hc24734503.chatgpt.site/en/)
[![Technical collaboration](https://img.shields.io/badge/OPEN_TO-TECHNICAL_COLLABORATION-5A91B8?style=for-the-badge&labelColor=0B1117)](#technical-collaboration)

I studied embedded systems at Tech University of Korea and minored in smart manufacturing.<br>
I was the first author of two maritime AI papers in the ACK 2026 proceedings.

**If you could review only 40 of 392 production records, which would you choose?**

In a time-ordered evaluation on UCI SECOM, the top 40 records ranked by [FabGuard AI](https://github.com/heechan9/fabguard-ai) included **5 of the 24 known failures**. Random selection would capture **2.45 failures on average**. The result is **preliminary** because the evaluation data was [reviewed during development](https://github.com/heechan9/fabguard-ai/blob/main/docs/TEST_EXPOSURE.md).

**[Try the English demo](https://fabguard-ai.vercel.app/?lang=en#summary)** · [Results and limitations](https://github.com/heechan9/fabguard-ai/blob/main/results/v1/RESULTS_SUMMARY.md) · [AI use and contributions (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/governance/AI_USAGE.md)

</div>

| Project overview | My contribution |
|---|---|
| [FabGuard AI](https://github.com/heechan9/fabguard-ai/blob/main/docs/MELBOURNE_COLLABORATION.md) | I defined the inspection problem and compared model rankings with random selection at the same inspection capacity. |
| [Bunkering AI](https://github.com/heechan9/bunkering-ai/blob/main/README.en.md) | I led the team and defined a safety stock rule to benchmark refueling policies across 100 simulated voyages. |
| [PaulGuard](https://github.com/heechan9/AdversarialAI_Security/blob/main/README.en.md) | I tested two classifiers on 781 ship images and compared the effects of image filters on Windows. |
| [MelSpace](https://github.com/heechan9/Melspace) · [Live demo](https://melspace.vercel.app/?lang=en) | I tested how alert grouping and review order affect which anomalies people can find in NASA spacecraft data. |

## Languages and tools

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

The notes below each banner show where my teammates and I used these tools.

## Featured projects

### 01 · [FabGuard AI](https://github.com/heechan9/fabguard-ai) — Prioritizing semiconductor inspections

<a href="https://github.com/heechan9/fabguard-ai"><img src="./assets/projects/fabguard.svg" alt="FabGuard AI — ranking semiconductor records for inspection" width="100%" /></a>

**Data analysis** · Python · NumPy · pandas · scikit-learn · Matplotlib<br>
**Web demo** · JavaScript · HTML · CSS · Vercel

I studied how to prioritize inspections when engineers can review only a fraction of production records. The evaluation used 1,567 public UCI SECOM records in chronological order. The model learned from the first 1,175 and ranked the last 392 for review.

- **Results** · The 40 highest-ranked records contained 5 failures. The other 19 failures fell outside the review set. A random sample of 40 would contain 2.45 failures on average.
- **Limitations** · Average precision fell from 0.216 in cross-validation to 0.094 on the later records. These results are preliminary because [the evaluation data was reviewed during development](https://github.com/heechan9/fabguard-ai/blob/main/docs/TEST_EXPOSURE.md). Validation on independent production lots is still needed.
- **My role** · I defined the research question and the inspection scope, then interpreted the results of experiments implemented with AI assistance. [Contribution record (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/governance/AI_USAGE.md)

[English demo](https://fabguard-ai.vercel.app/?lang=en#summary) · [Additional validation (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/PHASE1_ADVANCED_VALIDATION.md) · [Why rank inspections instead of predicting pass or fail? (Korean)](docs/PROJECT_NOTES.md#fabguard-ai)

### 02 · [Bunkering AI](https://github.com/heechan9/bunkering-ai) — Comparing ship refueling policies

<a href="https://github.com/heechan9/bunkering-ai"><img src="./assets/projects/bunkering.svg" alt="Bunkering AI — comparing refueling policies in simulated voyages" width="100%" /></a>

**Simulation** · Python · Gymnasium · PyTorch · Double DQN<br>
**Ocean Lab** · TypeScript · React<br>
**U01 checks** · C++17 · CMake

As team lead, I defined a safety stock rule and compared refueling policies over 100 simulated voyages. Double DQN earned the highest average reward, yet it triggered **5.31 refueling actions per voyage** versus **1.00** for the safety stock rule. Its simulated cost index was also higher. The reward alone gave us no evidence of cost savings.

[Contributions (Korean)](https://github.com/heechan9/bunkering-ai/blob/main/CONTRIBUTIONS.md) · [Evaluation results (Korean)](https://github.com/heechan9/bunkering-ai/blob/main/docs/technical/official_evaluation.md) · [Why reward and cost diverged (Korean)](docs/PROJECT_NOTES.md#bunkering-ai)

### 03 · [PaulGuard](https://github.com/th0oel/26_AdversarialAIsecurity) — Reliability of ship image classifiers

<a href="https://github.com/th0oel/26_AdversarialAIsecurity"><img src="./assets/projects/adversarial.svg" alt="PaulGuard — evaluating the robustness of ship image classifiers" width="100%" /></a>

**Image classification** · Python · TensorFlow · Keras · NumPy · MobileNetV2<br>
**MARIS** · TypeScript · React

I evaluated two models on 781 ship images using a Windows PC and compared preprocessing filters. MobileNetV2 accuracy fell from **78.5%** on the original images to **12.4%** after FGSM perturbations (ε = 0.01). The drop shows why a visual inspection model needs separate tests for sensitivity to input changes.

[Team contributions](https://github.com/th0oel/26_AdversarialAIsecurity/blob/main/CONTRIBUTIONS.md) · [Team results (Korean)](https://github.com/th0oel/26_AdversarialAIsecurity/blob/main/docs/CURRENT_RESEARCH_STATUS.md) · [My fork](https://github.com/heechan9/AdversarialAI_Security) · [Local testing and independent reproduction (Korean)](docs/PROJECT_NOTES.md#adversarial-ai-security)

### 04 · [MelSpace](https://github.com/heechan9/Melspace) — Exploring spacecraft telemetry

<a href="https://github.com/heechan9/Melspace"><img src="./assets/projects/melspace.svg" alt="MelSpace — the orbit and telemetry chart illustrate the project concept. The review results are linked below." width="100%" /></a>

**[Try the MelSpace demo in English](https://melspace.vercel.app/?lang=en)** · [한국어 데모](https://melspace.vercel.app/?lang=ko)

**Spacecraft alert review** · Python · NumPy · Statistical process control · Interactive replay

Which alerts should you review first? I compared three ways to prioritize alerts across 50 channels in NASA’s public SMAP and MSL records. With 99 alerts per strategy, reviewing the longest alerts first covered 17 of 67 labeled events. Rotating through channels covered 22. Adding moving-average alarms to that rotation covered 26, gaining six events and missing two that the rotation alone had covered. Three of the six gains came from one channel (F-7).

The ranking changed under a simulated time limit of 22,025 seconds. Rotation alone covered 22 events in 103 reviews, while the combined strategy covered 15 in 32 reviews. Each review cost 30 seconds plus one second per active sample. Each queue stopped before the first alert that exceeded the remaining budget. These are retrospective comparisons on preprocessed data. The time costs are assumptions, and the source scaling uses test-set extremes.

[Methods and limitations (Korean)](https://github.com/heechan9/Melspace/blob/d1bce509caefeaf9b2f5b7a39e7b6409c0f88b4d/research/replay/README.md) · [99-alert results](https://github.com/heechan9/Melspace/blob/d1bce509caefeaf9b2f5b7a39e7b6409c0f88b4d/results/channels/fusion.json) · [Time simulation](https://github.com/heechan9/Melspace/blob/d1bce509caefeaf9b2f5b7a39e7b6409c0f88b4d/results/channels/time_budget.json)

<details>
<summary><b>Additional experiments and research plans</b></summary>

[Fuel balance and reward analysis (Korean)](https://github.com/heechan9/bunkering-ai/blob/main/docs/technical/reward_diagnostics_results_4seed.md)

[PaulGuard team repository](https://github.com/th0oel/26_AdversarialAIsecurity) · [English overview of my fork](https://github.com/heechan9/AdversarialAI_Security/blob/main/README.en.md)

[FabGuard evaluation plan (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/validation/EXPERIMENT_CONTRACT.md) · [Research roadmap (Korean)](https://github.com/heechan9/fabguard-ai/blob/main/docs/project/ROADMAP.md)

</details>

## Other projects

### 05 · [TriGuard AI](https://github.com/heechan9/triguard-ai) — Integrating and checking public data

<a href="https://github.com/heechan9/triguard-ai"><img src="./assets/projects/triguard.svg" alt="TriGuard AI — data quality checks across five public agencies" width="100%" /></a>

**Data integration** · Python · pandas · NumPy<br>
**Dashboard** · Streamlit · JavaScript · HTML · CSS

I led a team that combined 12 public datasets from five agencies. Before release, we checked for replaced source files, missing or duplicate rows, and discrepancies in national totals. [Validation record (Korean)](https://github.com/heechan9/triguard-ai/blob/main/docs/LECTURE_APPLICATION.md)

<details>
<summary>Data quality checks and limitations</summary>

**TriGuard AI** · I defined project goals and validation requirements and reviewed the results. We have yet to compare the risk scores with observed outcomes. [Contributions (Korean)](https://github.com/heechan9/triguard-ai/blob/main/CONTRIBUTIONS.md) · [Checking reported figures against source data (Korean)](docs/PROJECT_NOTES.md#triguard-ai)

**Equipment data quality** · I tested data collection, restart behavior, and duplicate handling in a local Fledge setup. I checked public solar power time series for gaps and used synthetic data to test a CSV inspection tool based on an individuals chart.

</details>

## Education and experience

My training at Hanyang University ERICA covered thin-film transistor (TFT) fabrication and electrical characterization. At Tech University of Korea, I also measured package warpage and performed X-ray inspections.

### International experience

- 🇪🇸 **EBIR Bathroom Lighting** — Remote R&D internship from South Korea · Jul–Aug 2021
- 🇺🇸 **Michigan State University** — VIPP Summer Program, Hands-on Blockchain (online) · Aug 2021
- 🇳🇿 **Massey University** — Global Challenge Programme (online) · Feb 2022
- 🇻🇳 **G-STAR × Hanoi** — Korea–Vietnam student team project · Nov 2023–Feb 2024
- 🇺🇸 **Scite (Research Solutions)** — Winter AI Bootcamp for Researchers · Completed online, Dec 2026 · [Certificate](https://heechan-choi-research.hc24734503.chatgpt.site/en/#evidence-scite-winter)
- 🇦🇺 **ILSC Melbourne** — General English Program · Planned for March 2027

### Internships

- **DAYOU A-TECH · Advanced Research Team** — Oct–Dec 2024. I helped the R&D team prepare technical documentation, manage benchmarking samples, and coordinate exhibitions and seminars.
- **EBIR Bathroom Lighting · R&D** — Jul–Aug 2021. I worked remotely from South Korea with the team in Valencia, Spain. I reviewed a Python workflow in Google Colab for collecting European retail product data and tried adapting it to additional country sites. Price comparisons, visualization, and sentiment analysis of customer reviews were planned follow-up tasks.

<details>
<summary>Industrial R&D, team projects, and semiconductor training</summary>

| Area | Experience |
|---|---|
| Education | Tech University of Korea · Electronics Engineering, with a major in Embedded Systems Engineering and a minor in Smart Factory |
| Industrial R&D | DAYOU A-TECH, Advanced Research Team · Work experience program for young professionals, 2024 |
| Semiconductor processes | Data-driven photolithography training with Comento (NCS) and hands-on fab training at Seoul Technopark, 2026 |
| Equipment and devices | Semiconductor equipment engineering bootcamp with Comento, 2025 · Semiconductor devices and design bootcamp at Tech University of Korea, 2023–2024 |
| Maritime ICT | Smart Shipping and Logistics × ICT mentoring · Team lead for Bunkering AI and team member on PaulGuard, 2026 |
| International collaboration | G-STAR × Hanoi · Analysis of Korea–Vietnam supply chains and production sites for EV battery materials |

| Area | Training | Provider | Dates | Hours |
|---|---|---|---|---|
| Process | Data-driven semiconductor photolithography (NCS 19030601) | Ministry of Employment and Labor, K-Digital Credit and Comento | May–Jun 2026 | — |
| Process | Hands-on semiconductor fab training | Seoul Technopark | Sep 15, 2026 | — |
| Industry | Semiconductor industry and career paths | SeoulTech and Tech Max | Jul–Sep 2026 | — |
| Industry | One Shot Semiconductor Career Track | LETUIN | Mar–Apr 2026 | 44 |
| Packaging | Semiconductor packaging for advanced AI chips, taught by Min-gyu Kim | Ministry of SMEs and Startups, Korea SMEs & Startups Agency (KOSME), and Tech University of Korea | Dec 5, 2025 | 6 |
| Equipment | Semiconductor Equipment Engineering A to Z | Comento | Jun–Jul 2025 | — |
| Devices | Advanced Industry Talent Bootcamp in Semiconductor Devices and Design | Ministry of Education and Tech University of Korea | Oct 20, 2023–Feb 23, 2024 | — |
| Manufacturing | Smart factory practice covering production management, SSD manufacturing, and MES | Ministry of SMEs and Startups and KOSME | May–Aug 2023 | — |

</details>

## Technical collaboration

I welcome feedback on inspection priorities, sensor data quality, and evaluation methods. [Read the FabGuard research brief](https://github.com/heechan9/fabguard-ai/blob/main/docs/MELBOURNE_COLLABORATION.md) or open an issue in the relevant repository.
