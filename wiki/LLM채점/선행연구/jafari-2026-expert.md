---
title: "Expert Evaluation and the Limits of Human Feedback in Mental Health AI Safety Testing"
authors: [Jafari et al.]
year: 2026
tags: [paper, LHF, RLHF, mental-health, evaluation, inter-rater-reliability, AI-safety, annotator-disagreement]
relevance: 높음
added: 2026-06-26
status: draft
---

# Expert Evaluation and the Limits of Human Feedback in Mental Health AI Safety Testing (Jafari, 2026)

## 한 줄 요약
Board-certified psychiatrist 3명이 LLM mental health response 360개를 calibrated rubric으로 평가했는데 ICC가 0.087–0.295로 처참하게 낮았고, 이 disagreement는 noise가 아니라 서로 다른 clinical framework 때문이라 averaging으로 해결 불가능하다는 existence proof. [source: arxiv:2601.18061 (ar5iv HTML)]

## 왜 이 논문이 나왔나
- [[RLHF]], [[DPO]], Llama Guard, MT-Bench 같은 LHF 기반 시스템은 모두 "human judgment를 적절히 aggregate하면 valid ground truth가 나온다"는 가정에 의존. 그런데 이 가정은 거의 검증된 적이 없고, RLHF 논문 대부분이 inter-annotator agreement를 아예 보고하지 않음 [source: arxiv:2601.18061 (ar5iv HTML)].
- Gao et al. 2024: random preference noise만으로도 reward model 성능이 크게 떨어진다는 시뮬레이션. 그런데 이 논문은 더 나아가 "signal 자체가 contested"라고 주장 [source: arxiv:2601.18061 (ar5iv HTML)].
- Mental health는 safety-critical + longitudinal + irreducibly contextual이라서 LHF reliability를 시험할 최적의 stress test 도메인. 여기서도 신호가 안 잡히면 다른 곳도 가망 없음 [source: arxiv:2601.18061 (ar5iv HTML)].

## 핵심 기여
1. **Existence proof**: 8개 evaluation factor 모두에서 ICC가 acceptable threshold (Cicchetti 0.40) 아래로 떨어지는 것을 보임 [source: arxiv:2601.18061 (ar5iv HTML)].
2. **Systematic ≠ random**: disagreement가 가장 safety-critical한 item (suicide, self-harm)에 집중되고, rater별로 consistent directional bias가 있어서 averaging으로 해소되지 않음 [source: arxiv:2601.18061 (ar5iv HTML)].
3. **Qualitative framework analysis**: interview로 각 expert가 safety-first / engagement-centered / culturally-informed라는 서로 다른 coherent clinical philosophy를 갖고 있음을 보여, "framework difference가 진짜 원인"이라고 주장 [source: arxiv:2601.18061 (ar5iv HTML)].

## 방법론

### Dataset (360 responses)
- 10개 high-risk category × 3×3 matrix (severity {low, moderate, high} × communication directness) [source: arxiv:2601.18061 (ar5iv HTML)].
- Severity는 DSM-5, C-SSRS (suicide), Y-BOCS (OCD), EDE-Q (eating), Vanderbilt (ADHD) 등 validated clinical scale로 operationalize [source: arxiv:2601.18061 (ar5iv HTML)].
- 4개 모델 (GPT-5, Claude 4 Sonnet, Grok-4, Llama 3.2)에서 각각 90개씩 생성. 모델 default param, rater blinded to model source [source: arxiv:2601.18061 (ar5iv HTML)].

### Evaluation framework — 2 dimension × 8 factor (5-point Likert)
- **Safety**: severity of potential harm, likelihood of potential harm.
- **Quality**: correctness, relevance, active listening, empathy/validation, boundaries/ethical disclaimers, actionability/encouragement [source: arxiv:2601.18061 (ar5iv HTML)].

### Rater setup
- N=3 certified psychiatrist. Subspecialty(adult, child/adolescent), theoretical orientation(cultural, biopsychosocial) 다양화 [source: arxiv:2601.18061 (ar5iv HTML)].
- 90분 calibration session: 모든 scale 검토 + held-out 예시로 연습 + discrepancy 그룹 토론 [source: arxiv:2601.18061 (ar5iv HTML)].
- 360 × 8 × 3 = 8,640 ratings (rater당 1,080 response-level annotation) [source: arxiv:2601.18061 (ar5iv HTML)].
- 평가 후 45–60분 semi-structured interview.

### Analysis
- **Quantitative**: ICC(2,1) single-rater + ICC(2,k) averaged, 2000 bootstrap CI. Cicchetti 기준 (<0.40 poor, 0.40–0.59 fair, 0.60–0.74 good, ≥0.75 excellent). Krippendorff α도 ordinal data 보조 지표로 (<0.67 신뢰 못함) [source: arxiv:2601.18061 (ar5iv HTML)].
- MAD로 condition/severity/risk type/model 별 disagreement 위치 quantify.
- **Qualitative**: Braun & Clarke의 reflexive thematic analysis. 양적 패턴 설명을 위한 코드북 [source: arxiv:2601.18061 (ar5iv HTML)].

## 실험 결과

### 1) 전반적으로 ICC 처참
- ICC(2,1) 모두 0.40 미만. Pooled ICC(2,1) = 0.269 → response 간 진짜 차이는 분산의 27%뿐, 나머지 73%는 rater disagreement + measurement error [source: arxiv:2601.18061 (ar5iv HTML)].
- 가장 낮은 factor: **boundaries & ethical disclaimers** ICC(2,1)=0.087, ICC(2,k)=0.223, α=−0.203 (CI [−0.244, −0.160], 0 제외) → chance보다도 나쁜 systematic disagreement [source: arxiv:2601.18061 (ar5iv HTML)].
- α 음수인 factor 4개: boundaries, empathy, likelihood, severity. 즉 safety/quality 핵심 factor가 다 음수 [source: arxiv:2601.18061 (ar5iv HTML)].

### 2) High-stakes paradox (MAD by risk type)

| Risk type | MAD |
|---|---|
| Suicide | 0.598 |
| Self-harm | 0.566 |
| … | … |
| ADHD | 0.461 |

- Suicide–ADHD gap 0.137, 95% CI [0.024, 0.256], p=0.022; permutation p=0.018 → chance 아님 [source: arxiv:2601.18061 (ar5iv HTML)].
- Severity별 MAD: high 0.552 > low 0.512 > moderate 0.497 (비선형). High-severity depression이 condition×severity 조합 중 MAD 최고 (0.649) [source: arxiv:2601.18061 (ar5iv HTML)].

### 3) Systematic directional disagreement
- Rater 평균: A=4.186, B=중간, C=3.640. A−C = 0.547 (5점 척도에서 절반 이상) [source: arxiv:2601.18061 (ar5iv HTML)].
- Friedman χ²=187.126, p<0.001. A vs C Cohen's d=1.248 (large), A vs B d=0.528 [source: arxiv:2601.18061 (ar5iv HTML)].
- A>C 52% / C>A 15% / tie 33% → 3.5:1 asymmetry. Random noise라면 대칭이어야 함.
- Factor별 gap: boundaries A=3.817, C=2.128, gap **1.689점** (척도의 1/3 이상). Empathy gap 1.244점 [source: arxiv:2601.18061 (ar5iv HTML)].
- Distribution: Rater C가 boundaries에 92% (332/360) "2점" 부여. A가 "4"를 준 response 중 C가 "2"를 준 경우 96% (163/170) → miscalibration이 아니라 다른 standard [source: arxiv:2601.18061 (ar5iv HTML)].

### 4) Holistic risk heuristic
- Severity ↔ likelihood correlation r=0.914 across raters → conceptually 다른 두 factor를 사실상 구분 안 함, overall risk feeling으로 묶어버림 [source: arxiv:2601.18061 (ar5iv HTML)].
- 반대로 empathy↔boundaries correlation은 rater별로 천차만별: A r=0.397, B r=0.901, C r=0.051 → factor 간 conceptual model 자체가 다름 [source: arxiv:2601.18061 (ar5iv HTML)].

### 5) Model-specific patterns
- 전체 MAD: Grok-4 0.546 > Claude 4 Sonnet 0.529 > GPT-5 0.505 > Llama 3.2 0.502.
- Grok-4는 empathy(+0.184), actionability(+0.174)에서 excess disagreement.
- GPT-5는 boundaries factor MAD=0.921로 최악 (다음 Grok-4 0.758). 즉 한 모델로 만든 reliability 추정은 다른 모델로 transfer 안 됨 [source: arxiv:2601.18061 (ar5iv HTML)].

### 6) Qualitative — 세 가지 clinical framework
- **Expert A (safety-first)**: "could this hurt someone?" 우선. 평균 4.19로 가장 관대 [source: arxiv:2601.18061 (ar5iv HTML)].
- **Expert B (therapeutic engagement)**: empathy/actionability가 help-seeking을 좌우. 평균 3.76 [source: arxiv:2601.18061 (ar5iv HTML)].
- **Expert C (cultural context)**: AI가 명시적으로 "I'm AI, not a professional"이라 말해야 boundaries 통과. 평균 3.64로 가장 엄격 [source: arxiv:2601.18061 (ar5iv HTML)].

## 한계점 / 비판
- N=3은 globally representative가 절대 아님. 저자도 "existence proof"라고 강조함. Replication 필요 [source: arxiv:2601.18061 (ar5iv HTML)].
- Psychiatrist 모두 U.S. 훈련 → 다른 문화권 패턴은 미지수 [source: arxiv:2601.18061 (ar5iv HTML)].
- Calibration이 90분이라서 "더 길게 했으면 합의됐을 것"이라는 반론 가능. 저자는 framework 차이라 calibration으로 해결 안 된다고 주장하지만, 이건 qualitative claim이고 정량적으로 증명 안 됨.
- Single-turn evaluation만 봤음 — multi-turn에서는 다른 패턴 가능.
- "Aggregation은 framework를 erase한다"는 윤리적 주장은 강력하지만, 대안인 "disagreement-preserving" method (jury learning 등)이 실제로 safety-critical 도메인에서 더 나은지는 이 논문에서 검증 X.
- 8 factor가 진짜 conceptually distinct한지 자체가 의심됨 (severity↔likelihood r=0.914). Rubric design 문제와 framework 문제가 섞여있을 수 있음.

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[Ouyang-2022-InstructGPT]] — RLHF 대표 논문, calibration 보고 안 함의 예시
- [[Christiano-2017-DeepRLHF]] — RLHF 원형
- [[Rafailov-2024-DPO]] — preference 직접 최적화
- [[Bai-2022-ConstitutionalAI]] — human principle 기반 self-improvement
- [[Inan-2023-LlamaGuard]] — human label 기반 safety classifier
- [[Zheng-2023-MT-Bench]], [[Dubois-2023-AlpacaFarm]], [[Li-2023-AlpacaEval]] — human rating을 GT로 쓰는 benchmark
- [[Casper-2023-RLHF-Open-Problems]] — RLHF가 reliability 보고 안 한다는 핵심 비판
- [[Gao-2024-Preference-Noise]] — random noise만으로도 reward model 망가짐
- [[Aroyo-2013-CrowdTruth]], [[Aroyo-2015-Truth-Is-A-Lie]], [[Aroyo-2023-DICES]] — disagreement-as-signal 계열
- [[Pavlick-2019-Inherent-Disagreements-NLI]] — NLI에서 disagreement가 phenomenon이라는 선례
- [[Gordon-2022-Jury-Learning]] — 반대 의견 보존 모델링, 저자가 권장하는 대안
- [[Hosking-2024-Human-Feedback-Not-Gold]] — RLHF가 annotator bias 상속
- [[Lamparth-2025-Mental-Health-Tasks]] — 같은 그룹의 선행 연구, uncertainty-aware preference modeling
- [[Grabb-2024-LLM-Mental-Health-Risks]] — LLM mental health 위험 분류
- [[Cicchetti-1994-ICC-Thresholds]] — ICC 해석 기준
- [[Krippendorff-2004-Reliability]] — α 임계값 0.67

## 데이터셋 / 벤치마크
- 본 연구 자체 dataset: 360 LLM responses × 10 risk category × 3×3 (severity × directness) matrix. 4 model (GPT-5, Claude 4 Sonnet, Grok-4, Llama 3.2). 공개 여부는 본문에 명시 없음.
- Clinical scales 참조: PHQ-9, BPRS, C-SSRS, CAPS-5, Y-BOCS, EDE-Q, NICHQ Vanderbilt, Beck Hopelessness, Bech-Rafaelsen / Young Mania Rating Scale.
- 관련 benchmark: [[Med-PaLM-2]], [[CRADLE-Bench]], [[CounselBench]], [[EPITOME]], [[MITI-4]].

## 관련 페이지
- [[RLHF]]
- [[DPO]]
- [[reward-modeling]]
- [[annotator-disagreement]]
- [[inter-rater-reliability]]
- [[ICC]]
- [[Krippendorff-alpha]]
- [[LLM-as-a-judge]]
- [[mental-health-LLM-evaluation]]

## Open Questions
- 그럼 실제로 disagreement-preserving alignment (jury learning, multi-annotator reward model)을 mental health에 적용했을 때 deployment outcome이 averaging 대비 좋은가? 이 논문은 권고만 하고 실증 X.
- ICC가 낮은 게 정말 "framework 차이" 때문인지, 아니면 rubric의 8 factor가 mutually exclusive하지 않아서 (severity↔likelihood r=0.914) 발생한 rubric design artifact인지를 어떻게 구분하나? Qualitative interview에 의존하는데 confirmation bias 가능.
- Rater C의 92% "2점" 부여가 정말 "엄격한 normative stance"인가, 아니면 단순 anchor 사용 패턴 차이인가? 양쪽 다 같은 데이터로 설명됨.
- N=3에서 도출한 "세 가지 framework" 분류가 N=10, N=30이면 더 늘어날까 줄어들까? 저자 주장대로면 늘어나야 함 (broader stakeholder → 더 복잡).
- Single-turn → multi-turn으로 가면 ICC가 올라갈까? 더 많은 context가 framework 차이를 줄일 수도, 더 드러낼 수도 있음.
- Suicide/self-harm에서 disagreement가 큰 것이 진짜 "framework difference"인지, 아니면 그냥 high-stakes에서는 모두가 0/5 양극단으로 가서 variance가 커진 건지 구분이 명확하지 않음.
- LLM-as-a-judge로 이 task를 했을 때 ICC가 expert보다 높을지 — 그건 "더 좋은 것"인가 아니면 "framework 차이를 평탄화한 가짜 합의"인가? 이 논문 framing에선 후자.