---
title: "When Can We Trust LLM Graders? Calibrating Confidence for Automated Assessment"
authors: [Vasquez Ferrer et al.]
year: 2026
tags: [paper, LLM채점, confidence-calibration, ECE, selective-automation, ASAG, self-reported-confidence]
relevance: 높음
added: 2026-06-26
status: draft
---

# When Can We Trust LLM Graders? Calibrating Confidence for Automated Assessment (Vasquez Ferrer, 2026)

## 한 줄 요약
LLM grader의 정확도를 올리는 대신 "이 채점이 맞을 확률"을 예측하는 confidence calibration 문제로 프레임을 바꿔, self-reported / self-consistency / token-probability 세 방법을 7개 모델 × 3개 educational dataset에서 비교했더니 **단순히 모델에게 confidence를 물어보는 self-reported가 항상 가장 잘 calibrate됨** (avg ECE 0.166 vs self-consistency 0.229). [source: arxiv:2603.29559 (ar5iv HTML)]

## 왜 이 논문이 나왔나
LLM 채점의 신뢰성 문제는 잘 알려져 있다. GPT-4가 human evaluator와 점수가 갈리고[20], 복잡한 문제에서 arithmetic error로 정확도가 20%까지 떨어지며[12], 저품질 답안에서 성능이 크게 무너진다[32]. 그래서 "채점 정확도를 어떻게 올릴까"라는 기존 ASAG 연구 흐름이 있었다. [source: arxiv:2603.29559 (ar5iv HTML)]

이 논문의 핵심 발상 전환: **정확도를 직접 개선하지 말고, "언제 LLM grader를 믿을 수 있는가"를 예측하자**. 이게 되면 high-confidence는 자동 처리하고 uncertain case만 사람에게 flag하는 **selective automation**이 가능해진다. 이때 결정적으로 필요한 게 confidence calibration — confidence 0.8이면 그 구간 예측의 실제 정확도가 80%여야 한다는 것. 문제는 modern NN이 systematically overconfident하고[14] 이게 LLM에서도 지속된다는 점[35]. [source: arxiv:2603.29559 (ar5iv HTML)]

## 핵심 기여
1. **Selective automation 프레이밍**: 채점 정확도 개선이 아니라 "이 grading 예측이 GT와 일치할 확률" $P(M(x)=T(x)\mid x)$를 추정하는 confidence estimator $C$ 문제로 재정의. [source: arxiv:2603.29559 (ar5iv HTML)]
2. **세 confidence 방법의 체계적 비교**: [[self-reported-confidence]], [[self-consistency]], [[token-probability]]를 7개 LLM(4B~120B) × 3개 dataset에서 통제된 조건으로 비교. self-reported가 모든 조건에서 best calibration. [source: arxiv:2603.29559 (ar5iv HTML)]
3. **"Confidence floor" 관찰**: confidence 분포가 high value에 heavily skewed → threshold를 직관적 중간값(0.5)이 아니라 각 모델/방법의 관찰된 분포에 상대적으로 설정해야 한다는 실무 가이드. [source: arxiv:2603.29559 (ar5iv HTML)]

## 방법론
### Task 정의
Binary grading task: $T:(Q,S,R)\rightarrow\{0,1\}$ — question $Q$, student response $S$, rubric item $R$이 주어지면 답안이 rubric을 satisfy하면 1, 아니면 0. LLM grader $M$이 $T$를 근사하지만 일부 input에서 $M(x)\neq T(x)$. 목표는 confidence estimator $C(x)\in[0,1]$가 $P(M(x)=T(x)\mid x)$를 추정하게 하는 것. 모든 방법은 모델이 뱉는 JSON의 `"verdict"` key(yes/no)에 기반해 동작. [source: arxiv:2603.29559 (ar5iv HTML)]

### 세 confidence 방법
**Token Probability** (1 call): output token 분포에서 top-20 토큰을 가져와 case-insensitive yes/no variant들의 probability mass를 합산. 실제 emit된 verdict 토큰이 "yes"면 $\hat y=1$이고 confidence는 $P_{\text{yes}}$, "no"면 $\hat y=0$이고 $P_{\text{no}}$. [source: arxiv:2603.29559 (ar5iv HTML)]

**Self-Reported Confidence** (1 call): verdict와 함께 1~10의 numeric confidence $c_{\text{raw}}$를 뱉게 하고 $C_{\text{self}}(x)=\frac{c_{\text{raw}}-1}{9}$로 정규화. 모델의 internal reasoning 기반 self-assessed uncertainty를 잡음. [source: arxiv:2603.29559 (ar5iv HTML)]

**Self-Consistency** (n=5 calls): temperature $\tau>0$로 $n$개 샘플을 뽑아 majority vote. confidence는 vote 비율 $C_{\text{SC}}(x)=\max(\frac{\#\{y_i=0\}}{n}, \frac{\#\{y_i=1\}}{n})$. 비용이 5배인데 vote count가 discrete라서(3/5 vs 4/5) granularity가 coarse — 이게 calibration이 나쁜 핵심 원인. [source: arxiv:2603.29559 (ar5iv HTML)]

### Evaluation Metrics
- **ECE** ($B=10$ equal-width bin): $\sum_b \frac{|B_b|}{n}|\text{acc}(B_b)-\text{conf}(B_b)|$. 낮을수록 좋음. [source: arxiv:2603.29559 (ar5iv HTML)]
- **Brier Score**: confidence와 binary correctness의 MSE. calibration+discrimination 결합 측정. [source: arxiv:2603.29559 (ar5iv HTML)]
- **AUC-ROC**: ranking quality(높은 confidence ↔ 높은 정확도). 0.5 random ~ 1.0 perfect. [source: arxiv:2603.29559 (ar5iv HTML)]
- **Coverage at Risk**: 목표 risk 이하를 유지하면서 자동화 가능한 예측 비율. [source: arxiv:2603.29559 (ar5iv HTML)]

### 통계 방법 (이 논문 강점)
**Student-block bootstrap** (1,000 draws, percentile CI): 학생 단위로 resample하되 한 학생의 모든 response를 묶어서 within-student dependence 보존 — 단순 instance bootstrap보다 정직함. 또 random intercept(student/answer/rubric)를 갖는 **linear mixed-effects model**로 feature–calibration interaction을 분석(standardized $\beta$). 작은 question set($\leq 20$)은 fixed effect, 그 외는 random intercept. Method/model dominance는 동일 instance 위에서 **paired bootstrap**, multiple testing은 Benjamini–Hochberg FDR로 통제. [source: arxiv:2603.29559 (ar5iv HTML)]

### 모델 / 구현
7개 LLM, 두 자릿수 scale 차이: small(<20B) = Llama-3.1-8B-Instruct, Qwen3-4B-Thinking, GPT-OSS-20B / large(≥70B) = GPT-OSS-120B, Llama-3.3-70B-Instruct, Qwen3-Next-80B-A3B-Thinking/Instruct. Qwen3-80B의 Thinking vs Instruct는 같은 architecture 내 reasoning mode 비교용. vLLM backend, nucleus sampling, temp 0.6–0.7. [source: arxiv:2603.29559 (ar5iv HTML)]

## 실험 결과
### Finding 1: Self-reported가 best calibration (6개 조건 전부)
| 방법 | ECE (small) | ECE (large) | 전체 avg ECE | avg Brier |
|---|---|---|---|---|
| Self-reported | 0.197 | 0.142 | **0.166** | 0.223 |
| Self-consistency | 0.240 | 0.221 | 0.229 | 0.241 |
| Token probability | 0.226 | 0.242 | 0.235 | 0.244 |

Self-consistency는 5배 inference cost를 쓰고도 38% 더 나쁨. Paired bootstrap에서 median ECE delta $-0.076$~$-0.100$, 모든 6개 row가 7/7 모델에서 significant. Mixed-effects 분석에서 response-level feature가 가장 자주 significant(73.3%), question feature는 드물고(12.4%), rubric feature는 유의미한 효과 없음. [source: arxiv:2603.29559 (ar5iv HTML)]

### Finding 2: Scale은 calibration보다 accuracy를 더 올림
Self-reported 기준 size-averaged ECE 0.197→0.142, Brier 0.252→0.201(≈20%↓). 단 dataset별로 천차만별: SciEntsBank가 가장 큰 gain(ECE 0.208→0.121), RiceChem은 거의 안 움직임(0.162→0.150). **Counterexample**: token probability는 scale이 커지면 RiceChem(0.212→0.250), Beetle(0.251→0.262)에서 ECE가 오히려 **악화**. 즉 "크면 calibration 좋아진다"는 단순 통념이 깨짐. [source: arxiv:2603.29559 (ar5iv HTML)]

### Finding 3: Confidence는 top-skewed (confidence floor)
self-reported+token-prob pooling 시 86%가 0.8 초과, 0.62%만 0.2 미만. Self-consistency는 89.5%가 5/5(=1.0), 6.1%가 4/5, 4.5%가 3/5. 따라서 threshold를 0.5 같은 직관적 중간값이 아니라 관찰된 분포에 맞춰야 함. [source: arxiv:2603.29559 (ar5iv HTML)]

### Per-Model
- **GPT-OSS-120B**: self-reported로 avg ECE **0.100**, Brier 0.180, AUC 0.668 — 다른 large model 대비 ECE 36%↓. reasoning level(high/med/low)에 robust(accuracy 변동 ≤1.2pp, ECE ≤0.009). 튜닝 없이 deploy하기 좋음. [source: arxiv:2603.29559 (ar5iv HTML)]
- **Qwen3-80B Thinking vs Instruct**: accuracy–calibration tradeoff. RiceChem(long-answer)은 thinking이 accuracy(77.5% vs 71.7%)도 calibration(ECE 0.142 vs 0.197)도 우위. 반대로 short-answer(SciEntsBank, Beetle)에선 thinking의 calibration이 더 나쁨 — 긴 reasoning이 단순한 cue를 놓쳐 overconfident해지는 듯. [source: arxiv:2603.29559 (ar5iv HTML)]

### Practical: Coverage at Risk
GPT-OSS-120B/SciEntsBank에서 Coverage@10%Risk ≈20%, Coverage@5%Risk =11.5%. 관찰된 최고는 19.5%(Llama-3.3-70B, SciEntsBank). **즉 엄격한 reliability target(5% risk)에선 전체 예측의 11~20%만 자동화 가능** — selective automation이 커버하는 비율이 modest하다는 현실적 한계. [source: arxiv:2603.29559 (ar5iv HTML)]

## 한계점 / 비판
- **Binary grading만 다룸**: rubric item별 yes/no로 환원. 실제 부분점수/연속 점수 채점으로 어떻게 확장되는지 불명.
- **자동화 커버리지가 낮음**: best run에서도 strict risk 기준 11~20%만 자동화 가능. instructor workload 절감 효과가 생각보다 제한적일 수 있음.
- **Confidence floor 자체에 대한 근본 분석 부족**: 왜 86%가 0.8 초과인지(prompt 설계? RLHF? task 특성?)는 관찰만 하고 원인을 파고들지 않음.
- **Self-consistency $n=5$ 고정**: $n$을 키우면 granularity가 좋아져 결론이 바뀔 수도. cost 논리상 합리적이지만 ablation 없음.
- **Prompt/token set 미공개**(작성 시점): "코드 정리 후 공개" — reproducibility가 아직 미확보.

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[guo-2017-calibration]] — modern NN이 overconfident, temperature scaling 제안[14]
- [[kadavath-2022-know-what-they-know]] — LM이 "mostly know what they know", self-reported confidence의 근거[18]
- [[wang-2023-self-consistency]] — self-consistency(majority vote)의 원전[34]
- [[kuhn-2023-semantic-uncertainty]] — semantic entropy/uncertainty, token-probability 계열[21]
- [[tian-2023-just-ask-for-calibration]] — RLHF 모델의 verbalized confidence가 internal prob보다 잘 calibrate됨[30]
- [[sonkar-2024-ricechem]] — RiceChem long-answer chemistry grading dataset[27]

## 데이터셋 / 벤치마크
- **RiceChem**: long-answer chemistry, 8,392 response / 4 question / 27 rubric item. rubric entailment 형식.
- **SciEntsBank** (SemEval-2013 Task 7): short-answer science, 10,804 response / 200 question.
- **Beetle** (SemEval-2013 Task 7): short-answer electronics/circuit, 3,559 response / 56 question, 평균 답안 길이 ~10 단어.

## 관련 페이지
- [[expected-calibration-error]]
- [[brier-score]]
- [[selective-automation]]
- [[self-reported-confidence]]
- [[self-consistency]]
- [[token-probability]]
- [[automated-short-answer-grading]]

## Open Questions
- Confidence가 왜 top-skewed인가? prompt에서 1~10 scale을 줬는데 모델이 9~10에 몰리는 게 RLHF의 overconfidence 때문인지, grading task가 실제로 대부분 쉬워서인지 구분 안 됨.
- $C_{\text{self}}=\frac{c_{\text{raw}}-1}{9}$ 정규화에서 $c_{\text{raw}}=1$이면 confidence 0이 되는데, 모델이 1을 거의 안 뽑으면 실질 하한이 더 높아짐. confidence floor와 이 정규화의 상호작용이 ECE에 어떤 bias를 주는지?
- Mixed-effects에서 rubric feature가 유의미하지 않다는데, 그럼 채점 confidence가 rubric 난이도와 무관하다는 뜻? 직관에 반함 — rubric 표현이 통제됐기 때문인지 아니면 진짜 무관한지.
- Binary verdict 기반인데, partial credit이 있는 실제 채점에서 calibration이 어떻게 달라지는지 전혀 다루지 않음.
- Coverage@Risk가 낮은 게 confidence 방법의 한계인지 task 자체의 irreducible difficulty인지 — post-hoc calibration(temperature scaling)을 얹으면 coverage가 올라갈지 실험 안 함(이 논문은 elicitation에만 집중).