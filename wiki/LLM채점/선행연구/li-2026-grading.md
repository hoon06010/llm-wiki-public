---
title: "Grading Scale Impact on LLM-as-a-Judge: Human-LLM Alignment Is Highest on 0-5 Grading Scale"
authors: [Li et al.]
year: 2026
tags: [paper, LLM-as-a-judge, grading-scale, ICC, human-alignment, reliability, rating-scale]
relevance: 높음
added: 2026-06-26
status: draft
---

# Grading Scale Impact on LLM-as-a-Judge (Li et al., 2026)

## 한 줄 요약
LLM judge의 점수 scale(0-5 vs 0-10 vs 0-100) 자체가 human-LLM agreement를 크게 흔드는 변수임을 6개 benchmark·12명 human·6개 LLM로 보여주고, 집계 기준 **0-5 scale에서 human-LLM 절대 일치(ICC)가 가장 높고 0-10이 가장 낮다**고 결론.

[source: arxiv:2601.03444 (ar5iv HTML)]

## 왜 이 논문이 나왔나
- [[LLM-as-a-judge]]는 빠르고 싸고 prompt/rubric으로 쉽게 reconfig 가능해서 translation부터 dialogue까지 default evaluator가 됐다 [source: arxiv:2601.03444 (ar5iv HTML)]
- 근데 prompt format이나 context만 바꿔도 점수가 흔들리는 inconsistency가 알려져 있음. 이건 결과 repeatability를 약화시킴 [source: arxiv:2601.03444 (ar5iv HTML)]
- 기존 연구는 대부분 (1) human preference와의 aggregate correlation으로 judge를 validate하거나 (2) 새 prompting/training 전략을 제안하는 데 집중했고, **grading scale 자체는 거의 안 건드렸다** [source: arxiv:2601.03444 (ar5iv HTML)]
- 유일하게 Lee et al. (2025)가 scale 간 점수를 **Pearson correlation**으로 비교했지만, Pearson은 상대 ranking만 반영하고 calibration shift(offset)를 무시하므로 reliability 지표로는 부적합. 저자들은 절대 일치를 보는 **[[ICC]]**가 더 적합하다고 주장 [source: arxiv:2601.03444 (ar5iv HTML)]
- 한편 수십 년 psychometric 연구(Likert 1932, Preston & Colman 2000 등)는 scale point 수·continuous vs discrete 같은 설계가 reliability와 rater behavior에 크게 영향을 준다고 이미 보여줌 → LLM judge에서도 scale이 overlooked parameter일 거란 가설 [source: arxiv:2601.03444 (ar5iv HTML)]

## 핵심 기여
1. Scoring scale이 LLM-as-a-judge에서 유의미한 설계 선택임을 실증. 집계 기준 **0-5가 평균 human-LLM 절대 일치를 최대화, 0-10이 일관되게 최악** (within-population reliability가 거의 완벽해도 그러함) [source: arxiv:2601.03444 (ar5iv HTML)]
2. 최적 scale은 benchmark-dependent일 수 있음(예: MT-Bench)을 보이며 one-size-fits-all 대신 per-task diagnostics 필요성 제기 [source: arxiv:2601.03444 (ar5iv HTML)]
3. **"Reliability illusion"** 개념: pooled reliability가 benchmark heterogeneity를 가린다. subjective open-ended benchmark에서 model-model agreement가 급락 [source: arxiv:2601.03444 (ar5iv HTML)]
4. Gender subgroup 차이 발견: 두 group 모두 0-5에서 within-group reliability가 가장 높지만, female은 0-10에서 LLM과 더 align, male은 0-5/0-100에서 더 align [source: arxiv:2601.03444 (ar5iv HTML)]

## 방법론
**Metrics**
- **[[ICC]] (intraclass correlation coefficient)**: 같은 rater set이 같은 item set을 같은 scale로 평가하는 setting에 적합. rank가 아닌 **absolute agreement**를 봄. two-way random-effects ANOVA로 모델링:
  - $Y_{ij} = \mu + \alpha_i + \beta_j + \varepsilon_{ij}$ (item effect $\alpha_i$, rater effect $\beta_j$, residual $\varepsilon_{ij}$)
  - item과 rater 둘 다 더 큰 population에서 뽑힌 sample로 취급 (random effect)
  - $\mathrm{ICC}(A,1)$: 단일 rater의 reliability, $\mathrm{ICC}(A,k)$: $k$명 평균 panel의 reliability. Koo & Li (2016) notation 따름. mean square $MS_I, MS_R, MS_E$로 계산. 값 범위 $(-\infty, 1]$ [source: arxiv:2601.03444 (ar5iv HTML)]
- **nMAE (normalized MAE)**: LLM consensus와 human consensus 점수 차이의 평균을 scale range $R$로 normalize. $\mathrm{nMAE} = \frac{1}{R}\cdot\frac{1}{n}\sum_i |\bar{y}_i^{(m)} - \bar{y}_i^{(h)}|$, 범위 $[0,1]$, 낮을수록 일치 [source: arxiv:2601.03444 (ar5iv HTML)]
- ICC와 nMAE를 **둘 다 보고**하는 이유: nMAE는 judge가 item 간 variability를 못 잡아도 평균 거리가 작으면 작게 나올 수 있음. ICC는 item variance 구조 대비 절대 일치를 보고 systematic offset과 variance mismatch를 penalize. 그래서 SummEval처럼 correlation은 높은데 ICC는 낮은 케이스가 생김 → ICC가 Pearson보다 선호되는 이유 [source: arxiv:2601.03444 (ar5iv HTML)]

**Reliability 분해**
- Human reliability: $S\times R$ matrix($S$=item, $R$=12 human)로 $\mathrm{ICC}(A,1)$, $\mathrm{ICC}(A,R)$. female/male 따로도 계산 [source: arxiv:2601.03444 (ar5iv HTML)]
- LLM reliability: $N\times L$ matrix($L$=6 LLM)로 동일하게 [source: arxiv:2601.03444 (ar5iv HTML)]
- Human-LLM agreement: human은 개별 rater가 아니라 **annotator panel의 mean score**($\bar{y}_i^{(h)}$, human consensus)로 operationalize → 개별 annotator variance 완화. $S\times 2$ matrix(human consensus 열 + LLM ensemble mean 열)에 $\mathrm{ICC}(A,1)$. per-model은 그 모델 점수 하나로 같은 2-column matrix 구성 [source: arxiv:2601.03444 (ar5iv HTML)]

**설정**
- Scale 3종: 0-5, 0-10, 0-100. 각각 별도 적용. **모든 scale에서 fractional(소수) scoring 허용** → discretization 효과를 빼고 순수 numeric range 효과만 isolate [source: arxiv:2601.03444 (ar5iv HTML)]
- Human: graduate student 12명(6F/6M), fully crossed item-rater design. scale별 block을 randomized order로, block 내 item shuffle (anchoring/fatigue 완화). 같은 dataset의 다른 scale session은 ~1주 이상 간격 (이전 item recall 방지) [source: arxiv:2601.03444 (ar5iv HTML)]
- LLM judge 6종: gpt-4o, gemini-2.5-flash, Llama-3.3-70B-Instruct, Qwen3-32B, DeepSeek-v3.2, Mistral-7B-Instruct-v0.3. temperature=1 default, **non-thinking mode** [source: arxiv:2601.03444 (ar5iv HTML)]
- Inter-scale ICC 계산 전 모든 점수를 [0,1]로 linear map (해석 편의) [source: arxiv:2601.03444 (ar5iv HTML)]
- 데이터: inter-scale agreement엔 각 benchmark 전체 사용, human-LLM agreement엔 benchmark당 25개씩 총 150 item sample [source: arxiv:2601.03444 (ar5iv HTML)]

## 실험 결과
**1) LLM inter-scale agreement (Table 1)**: scale이 무의미하면(내부 latent score의 linear rescale이면) 거의 완벽 일치 기대 → 실제로는 성립 안 함. STS-B, ToxiGen, MoralChoice 같은 objective/mixed는 inter-scale 일치 높음. **MT-Bench, SummEval 같은 subjective open-ended는 inter-scale 일치 급락**(특히 작은/약한 judge). 즉 ambiguous task에선 scale이 점수 위치뿐 아니라 rubric 실행 방식 자체를 바꿈 [source: arxiv:2601.03444 (ar5iv HTML)]

**2) Pooled human-LLM agreement (Table 2)**: human(k=12)·LLM(k=6) panel 둘 다 모든 scale에서 highly reliable. 그러나 cross-population agreement는 일관되게 더 낮고 scale에 따라 systematic하게 변함. **0-5가 pooled human-LLM alignment 최강, 0-10이 최약** [source: arxiv:2601.03444 (ar5iv HTML)]

**3) Benchmark heterogeneity / reliability illusion (Table 3, 0-5 scale)**: STS-B, ToxiGen는 human·LLM panel 둘 다 internal consistency 강함. MT-Bench, SummEval는 **human은 consistent한데 LLM panel reliability가 크게 떨어짐**. pooled LLM reliability가 좋아 보이는 건 high-SNR objective task가 aggregate variance를 지배해서임 [source: arxiv:2601.03444 (ar5iv HTML)]

**4) Per-benchmark agreement (Table 4a)**: STS-B, ToxiGen 최강(objective cue로 rubric anchor됨), MoralChoice 중간(normative 부분 일치), SummEval·MT-Bench·TruthfulQA 약함(single response만으로 채점 어려움, reference/context 부족). 그래도 대부분 0-5가 best [source: arxiv:2601.03444 (ar5iv HTML)]

**5) Model-wise (Table 4b)**: **GPT가 모든 scale에서 human alignment 최강, Gemini 2위**. 나머지는 비교 안 됨 → judge 모델 선택이 중요. 대부분 모델이 0-5에서 가장 강한 경향 [source: arxiv:2601.03444 (ar5iv HTML)]

**6) Gender (Table 5)**: female은 0-10에서 LLM과 더 align, male은 0-5/0-100에서 더 align. **두 group 모두에서 0-5가 LLM과 가장 높은 agreement**, within-group reliability도 0-5가 최고 [source: arxiv:2601.03444 (ar5iv HTML)]

**7) Temperature ablation (Table 6)**: Llama·Gemini(0-5와 0-10 ICC가 가장 가까운 두 모델)를 $T \in \{0.1, 0.4, 0.7, 1.0\}$로 재실험 → scale 내 agreement는 temperature에 거의 둔감, scale 간 ordering 안정. 결론이 decoding artifact가 아니라 scale-dependent calibration 차이가 sampling randomness를 압도함 [source: arxiv:2601.03444 (ar5iv HTML)]

**Error analysis**: nMAE 0.1 threshold(scale range의 10%, 예: 5점 만점에 0.5점)로 well/poorly aligned 구분. poorly aligned는 단일 factual claim·niche detail에 의존(이걸 놓치면 offset할 context가 없음), well-aligned는 input 여러 부분에 정보가 분산되어 contextual evidence가 보완. 세 scale 모두 동일 패턴 [source: arxiv:2601.03444 (ar5iv HTML)]

## 한계점 / 비판
- Human rater 전원이 graduate student → 대규모 NLP annotation을 하는 broader population을 대표 못 함. 교육 배경·LLM 친숙도·cultural context가 calibration/reliability에 영향(특히 subjective benchmark) [source: arxiv:2601.03444 (ar5iv HTML)]
- Open-ended·truthfulness benchmark 일부 item은 human에게도 본질적으로 어려움 → under-specified하거나 전문 지식 필요 시 human 점수가 uncertainty/해석 차이를 반영, ICC estimate가 benchmark composition에 민감해짐 [source: arxiv:2601.03444 (ar5iv HTML)]
- (내 비판) "0-5가 best"의 메커니즘 설명이 약함 — *왜* 0-5가 calibration에 유리한지(numeric range가 좁아 분산 적음? cognitive load? human/LLM 둘 다 익숙한 range?)에 대한 인과적 분석 없이 경험적 ranking만 제시
- (내 비판) toxicity/moral 같은 normative benchmark에서 LLM·human 점수를 GT로 쓸 수 없다는 건 본인들도 ethical considerations에서 인정. 그럼 "alignment 높음"의 의미가 task마다 다른데 ICC로 동일하게 묶어 집계하는 게 정당한지 의문
- Gender 결과 표본이 group당 6명으로 매우 작음 → subgroup 결론의 통계적 robustness 불확실

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[lee-2025-evaluating-consistency]] — LLM evaluator consistency, Pearson으로 inter-scale 비교한 선행 연구(이 논문이 ICC로 개선)
- [[zheng-2023-mt-bench]] — MT-Bench, LLM-as-a-judge 원조 격
- [[guerdan-2025-rating-indeterminacy]] — discrete Likert scale의 rating indeterminacy 문제
- [[koo-li-2016-icc-guideline]] — ICC 선택·보고 가이드라인 (방법론 근간)
- [[shrout-fleiss-1979-icc]] — ICC 정의 원전
- [[feng-2025-llm-judge-assessment]] — top-tier judge가 ~25% 어려운 케이스에서 preference 비일관

## 데이터셋 / 벤치마크
- **MT-Bench** (instruction QA, subjective) [source: arxiv:2601.03444 (ar5iv HTML)]
- **MoralChoice** (normative/moral) [source: arxiv:2601.03444 (ar5iv HTML)]
- **STS-B** (semantic textual similarity, objective-like) [source: arxiv:2601.03444 (ar5iv HTML)]
- **SummEval** (summarization, subjective open-ended) [source: arxiv:2601.03444 (ar5iv HTML)]
- **ToxiGen** (toxicity detection, objective-like) [source: arxiv:2601.03444 (ar5iv HTML)]
- **TruthfulQA** (truthfulness) [source: arxiv:2601.03444 (ar5iv HTML)]
- Annotation tool: Label Studio [source: arxiv:2601.03444 (ar5iv HTML)]

## 관련 페이지
- [[ICC]] — 이 논문의 핵심 reliability metric
- [[LLM-as-a-judge]] — 상위 주제
- [[nMAE]] — 보조 agreement metric
- [[grading-scale-design]] — scale 설계가 평가에 미치는 영향
- [[reliability-illusion]] — pooled reliability가 heterogeneity 가리는 현상

## Open Questions
- *왜* 0-5가 최적인가? 논문은 경험적 ranking만 주고 인과 메커니즘 부재. 0-5의 우위가 (a) 모델의 training data에 0-5/별점 분포가 많아서인지 (b) 좁은 range가 variance를 줄여서인지 (c) human이 0-5에 더 calibrated되어서인지 불분명
- Fractional scoring을 허용했는데 그럼 0-5와 0-100이 표현력에서 동등해야 함(0-5에서 0.05 단위 쓰면 0-100의 1단위와 동일). 그럼에도 차이가 난다는 건 rater가 실제로 fractional resolution을 fully 활용 안 한다는 뜻? 이 부분 분석이 없음
- MT-Bench가 "best scale이 benchmark-dependent"의 예외로 언급되는데, 정확히 MT-Bench에서는 어느 scale이 best였는지 본문에 수치가 안 보임 (Table 4a 참조 필요)
- Gender 차이가 "annotator population × scale interaction"이라는데, 12명 중 group당 6명 표본으로 일반화 가능한가? replication 필요
- LLM을 모두 non-thinking mode로 돌렸는데, reasoning/thinking mode면 scale 민감도가 줄어드는지 미검증 (consistency가 higher-order reasoning limitation에서 온다는 related work 가설과 직접 연결될 지점)