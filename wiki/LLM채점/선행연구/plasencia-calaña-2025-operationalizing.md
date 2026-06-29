---
title: "Operationalizing Automated Essay Scoring: A Human-Aware Approach"
authors: [Plasencia-Calaña]
year: 2025
tags: [paper, AES, automated-essay-scoring, fairness, explainability, robustness, LLM, QWK]
relevance: 높음
added: 2026-06-26
status: draft
---

# Operationalizing Automated Essay Scoring: A Human-Aware Approach (Plasencia-Calaña, 2025)

## 한 줄 요약
AES를 accuracy 하나가 아니라 robustness/fairness/explainability 같은 human-aware 차원으로 비교했더니, ML 기반 모델이 accuracy(QWK)는 더 높지만 explainability는 약하고, LLM은 explanation은 풍부하지만 둘 다 bias와 edge score robustness에서 똑같이 실패하더라는 비교 분석 논문.

[source: arxiv:2506.21603 (ar5iv HTML)]

## 왜 이 논문이 나왔나
- 기존 AES 문헌은 대부분 accuracy(주로 [[QWK]]) 최적화에만 집중. 하지만 실제 교육 현장에 배포(operationalize)하려면 accuracy만으론 부족하다는 게 저자 주장 [source: arxiv:2506.21603 (ar5iv HTML)]
- "theoretical advances in AES"와 "requirements for operationalizing AES" 사이에 gap이 있다고 명시. bias는 특정 demographic group을 불리하게 하고, explainability 부족은 신뢰/채택을 막는다 [source: arxiv:2506.21603 (ar5iv HTML)]
- 선행 fairness 연구(e.g. Yang et al. 2024, Litman et al. 2021)는 fairness만 다루거나 ML vs LLM 비교를 안 하거나, ML 분야에서 널리 쓰는 fairness metric을 안 쓴다는 한계 → 이걸 메우려는 것 [source: arxiv:2506.21603 (ar5iv HTML)]
- 핵심 RQ: "main type의 AES 접근법들이 robustness, bias, explainability 같은 human-aware operationalization 차원에서 어떤 challenge와 차이를 보이는가?" [source: arxiv:2506.21603 (ar5iv HTML)]

## 핵심 기여
1. AES를 accuracy 너머 **robustness / fairness / explainability** 3차원으로 명시적으로 분해하고, 각 차원에서 ML vs LLM을 head-to-head 비교 [source: arxiv:2506.21603 (ar5iv HTML)]
2. AES 고유 fairness metric(OSA, OSD, CSD)뿐 아니라 **ML 분야 표준 fairness metric**(equalized odds 등)을 가져와 multiclass로 확장 적용 [source: arxiv:2506.21603 (ar5iv HTML)]
3. ML과 LLM 모두 edge score(매우 낮거나 높은 점수)에서 실패하고 bias를 보인다는 점, 그리고 LLM은 explanation에서만 확실히 우위라는 trade-off를 실험으로 보임 [source: arxiv:2506.21603 (ar5iv HTML)]

## 방법론
세 가지 대표 접근군을 골라 비교 [source: arxiv:2506.21603 (ar5iv HTML)]:

**1. Handcrafted feature 기반**
- feature: Word2vec + TF-IDF + readability + text complexity + grade level
- classifier: Histogram Gradient Boosting (classification & regression), LightGBM regression
- HGB 하이퍼파라미터: lr=0.1, max 100 iterations, leaf nodes 30, max depth 3, min samples per leaf 20 (overfitting 방지용). LightGBM도 max depth 3, num leaves 30 [source: arxiv:2506.21603 (ar5iv HTML)]

**2. Transformer feature 기반 ([[DeBERTa]])**
- finetuned DeBERTaV3, 또는 DeBERTaV2 embedding + BiLSTM classifier
- LSTM: 2-layer (256 → 128 hidden), dropout 0.5 / recurrent dropout 0.4, input size 768 (DeBERTa embedding dim), ReLU, batch 16, 150 epochs, Adam, cross-entropy
- DeBERTaV3 finetuning: batch 32, 40 epochs [source: arxiv:2506.21603 (ar5iv HTML)]

**3. LLM 기반 (GPT-4o-mini)**
- GPT-4o 대신 mini 선택 이유: 비용/carbon footprint 낮고 일부 prompt에선 성능 차 marginal [source: arxiv:2506.21603 (ar5iv HTML)]
- temperature=0.2 (stability 위해). 저자는 temp <0.5면 stable scoring 된다고 주장 [source: arxiv:2506.21603 (ar5iv HTML)]
- 두 전략 비교: **zero-shot** vs **few-shot + chain-of-thought (CoT)**
- prompt: expert essay evaluator persona + rubric("Holistic Rating for Source-Based Writing") + "score = score value" 파싱용 포맷 지정
- few-shot은 score당 example essay 2개. CoT는 "Let's think step by step." 추가 [source: arxiv:2506.21603 (ar5iv HTML)]

**평가 차원 정의**
- *Robustness*: edge score robustness(class imbalance — 점수가 normal 분포라 양극단이 rare), stability(ML은 seed 고정, LLM은 temperature 낮춤), resource use(handcrafted < transformer/NN < LLM, 단 inference 땐 gap 줄고 CoT만 예외), confidence calibration(ML은 confidence score 제공 가능, LLM은 calibrated confidence 없음) [source: arxiv:2506.21603 (ar5iv HTML)]
- *Fairness*: [[equalized-odds]]를 multiclass로 확장해 각 score category별 bias 분석. 추가로 demographic feature만으로 score 예측 가능한지(=데이터 자체 bias)를 HGB로 측정 [source: arxiv:2506.21603 (ar5iv HTML)]
- *Explainability*: ML은 [[SHAP]] feature importance / LIME 같은 기법, LLM은 자연어 reasoning [source: arxiv:2506.21603 (ar5iv HTML)]

**Fairness metric 정의 (논문 내 정리)**
- OSA: $(S-H)^2$를 종속변수, demographic을 독립변수로 linear regression 한 뒤 $R^2$를 fairness metric으로. $R^2$ 클수록 group membership이 정확도에 영향 → bias 큼
- OSD: squared 대신 absolute error로 부호 유지
- Equal Opportunity: $P(\hat{Y}=1\mid Y=1, G=g_1)=P(\hat{Y}=1\mid Y=1, G=g_2)$ (TPR 동일)
- Equalized Odds: $\text{TPR}_1=\text{TPR}_2$ **and** $\text{FPR}_1=\text{FPR}_2$ — over-scored/under-scored 양쪽 다 보기 때문에 이걸 채택 [source: arxiv:2506.21603 (ar5iv HTML)]

**Accuracy metric**: [[QWK]] (Quadratic Weighted Kappa)
$$\kappa = 1 - \frac{\sum_{i,j} w_{ij} O_{ij}}{\sum_{i,j} w_{ij} E_{ij}}, \quad w_{ij}=\frac{(i-j)^2}{(N-1)^2}$$
ordinal data라 큰 disagreement를 더 세게 penalize. 단 GT인 human rater끼리도 disagree → "objectivity of using human judgment as ground truth"에 의문 제기 [source: arxiv:2506.21603 (ar5iv HTML)]

## 실험 결과
데이터: **PERSUADE 2.0** corpus (6~12학년 미국 학생 argumentative essay 25,000+개, 15개 prompt, independent/source-based 두 task, gender·grade·ELL status·race·economic status·disability 등 demographic 포함). 데이터셋 기본 train/test split 사용 [source: arxiv:2506.21603 (ar5iv HTML)]

| 차원 | 결과 |
|---|---|
| Accuracy (QWK) | ML > LLM, 때로 큰 margin. handcrafted feature(HGB regression/classification)가 best |
| LLM 전략 비교 | zero-shot vs few-shot+CoT 간 systematic한 차이 관찰 안 됨 (선행연구는 개선 보고했지만) |
| Edge case robustness | HGB(best 모델)조차 1,2,5,6 같은 극단 점수 오분류. class weight balancing은 "only mitigates". LLM도 동일 문제 + ML과 달리 검증된 완화 전략 없음 |
| Bias | 둘 다 bias 있음. demographic feature만으로 score 예측 시 "Seeking multiple opinions" prompt가 QWK 0.81 (substantial~almost perfect → 매우 높은 bias) |
| Explainability | LLM 우위 |

Bias 세부 (equalized odds, 일부 prompt) [source: arxiv:2506.21603 (ar5iv HTML)]:
- "English learner status"가 gender보다 bias 큼 (일부 prompt 0.40)
- "Seeking multiple opinions" prompt: HGB의 disparate odds가 score 4에서 0.75까지. GPT-4o-mini도 score 2/3/4에서 0.4/0.3/0.12 — bias 있지만 HGB보다 훨씬 낮음
- "Economically disadvantaged": HGB는 보통 ≤0.23이나 위 prompt에서 score 3/4/5에 0.41/0.58/0.83. GPT는 score 4에서 0.25 정도
- "Race/ethnicity" (White vs others): HGB가 score 4에서 0.54, score 5에서 0.91. GPT는 score 2(0.28)/3(0.25) 위주, 훨씬 낮음
- **흥미로운 점**: GPT-4o-mini는 essay 데이터로 학습 안 했는데도 bias를 보이고, 때로는 HGB보다 높은 bias도 보임. 다만 ML이 high bias인 prompt에선 LLM bias가 상대적으로 낮음 [source: arxiv:2506.21603 (ar5iv HTML)]

Explainability: HGB는 [[SHAP]]으로 Dale-Chall Readability Score, Gunning Fog Index 같은 text statistics가 highly influential하다는 population-level 설명 가능. 하지만 feature-level → human-understandable 설명 사이 gap 존재. 반면 LLM(GPT-4o-mini)은 true score=3 essay에 대해 Point of View / Organization / Language Use / Mechanics 항목별로 essay의 구체적 약점까지 짚는 자연어 설명 생성 → 훨씬 human-understandable. 단 이게 "model이 실제로 어떻게 결정했는지"를 설명하는 건 아님 (LLM도 결정 과정 측면에선 black box) [source: arxiv:2506.21603 (ar5iv HTML)]

## 한계점 / 비판
- 저자 스스로 인정: ML 방법을 extensively 최적화 안 했고 LLM은 fine-tune 안 함 → accuracy 비교가 완전히 공정하진 않음 [source: arxiv:2506.21603 (ar5iv HTML)]
- LLM이 만드는 explanation의 **정확성(faithfulness)**은 "not been sufficiently investigated" — 그럴듯하지만 맞는지 검증 안 됨. 사실상 가장 큰 약점인데 논문도 미해결로 남김 [source: arxiv:2506.21603 (ar5iv HTML)]
- 단일 corpus(PERSUADE 2.0), 단일 LLM(GPT-4o-mini)만 사용 → generalizability 주장 약함
- bias 수치를 "for the sake of space" 전부 안 보여주고 cherry-pick한 insight만 제시 → 재현/전체 그림 파악 어려움
- "temp <0.5면 stable"이라는 주장에 정량적 stability 측정치가 안 보임 (정성 서술)

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[he-2021-debertav3]] (DeBERTaV3, ELECTRA-style pretraining + gradient-disentangled embedding sharing)
- [[he-2020-deberta]] (DeBERTa, disentangled attention)
- [[hochreiter-1997-lstm]] (LSTM)
- [[ke-2017-lightgbm]] (LightGBM)
- [[lee-2023-cot-scoring]] (LLM + CoT for automatic scoring)
- [[yang-2024-aes-fairness]] (AES accuracy/fairness/generalizability 종합 조사, OSA metric 출처)
- [[hardt-2016-equality-opportunity]] (equal opportunity / equalized odds)
- [[crossley-2024-persuade]] (PERSUADE 2.0 corpus)

## 데이터셋 / 벤치마크
- **PERSUADE 2.0**: 6~12학년 argumentative essay 25,000+개, 15 prompt, holistic score + 풍부한 demographic label. fairness 분석에 특히 적합 [source: arxiv:2506.21603 (ar5iv HTML)]

## 관련 페이지
- [[QWK]] (Quadratic Weighted Kappa)
- [[equalized-odds]]
- [[SHAP]]
- [[DeBERTa]]
- [[LLM-as-judge]] / LLM rubric-based scoring
- [[chain-of-thought]]

## Open Questions
- LLM이 학습 essay를 안 봤는데 어떻게 bias가 생기나? 저자는 "LLM training set의 bias 전파"라고만 함 — 어떤 메커니즘인지 구체적 분석 없음
- GPT-4o-mini bias가 ML high-bias prompt에선 낮은데, 이게 모델이 진짜 fair해서인지 아니면 단순히 그 prompt에서 demographic signal을 못 잡아서(=정보 부족)인지 구분 안 됨
- equalized odds를 multiclass로 "확장"했다는데 정확한 정의식(어떻게 binary TPR/FPR를 K-class로 일반화했는지)이 본문에 안 나옴
- LLM explanation이 실제 점수 결정 근거와 일치하는지(faithfulness) — 논문도 미해결로 둔 핵심 질문
- handcrafted feature가 transformer/finetuned DeBERTaV3보다 QWK가 높게 나온 게 PERSUADE의 특성 때문인지, ML 미최적화 vs DeBERTa 미최적화의 비대칭 때문인지 불명확
- confidence calibration을 차원으로 언급했지만 실제 calibration 실험(ECE 등) 수치는 안 보임 — 서술만 있고 측정 없음