---
title: "Evaluating Scoring Bias in LLM-as-a-Judge"
authors: [Li et al.]
year: 2025
tags: [paper, LLM-as-a-Judge, bias, evaluation, scoring]
relevance: 높음
added: 2026-06-24
status: draft
---

# Evaluating Scoring Bias in LLM-as-a-Judge (Li, 2025)

## 한 줄 요약
LLM-as-a-Judge의 scoring 평가에서 발생하는 **scoring bias**(scoring prompt를 bias-related하게 perturb했을 때 점수가 달라지는 현상)를 정의하고, 4개 기존 benchmark를 data synthesis로 확장해 score rubrics order bias, score IDs bias, reference answer score bias 세 가지를 체계적으로 평가하는 프레임워크를 제안한다. [source: arxiv:2506.22316 (ar5iv HTML)]

이 논문은 **preliminary version이며, "지적재산권 보호를 위해 특정 기술적 디테일이 redact되었다"**고 footnote에 명시되어 있다. 그래서 metric의 구체적 수식, perturbation 방법 일부가 본문에서 빠져 있음. 아래 노트에서 빠진 부분은 명확히 표시함. [source: arxiv:2506.22316 (ar5iv HTML)]

## 왜 이 논문이 나왔나
기존 LLM-as-a-Judge bias 연구(OffsetBias, CALM 등)는 주로 **comparison-based** 평가(pairwise, position bias, length bias 등)에 집중되어 있고, **scoring-based** 평가에서의 bias는 체계적으로 연구되지 않았다. [source: arxiv:2506.22316 (ar5iv HTML)]

또한 기존 bias 정의는 evaluation target(응답)의 속성(위치, 길이, 생성 모델 등)에 관한 것이지, **judge prompt 자체의 변형**(scoring rubric 순서, score ID 표기 방식, reference answer 유무/점수)이 judgment의 self-consistency에 미치는 영향은 다루지 않았다. 이 논문은 이 gap을 채우기 위해 "scoring bias"를 새로 정의한다. [source: arxiv:2506.22316 (ar5iv HTML)]

## 핵심 기여
1. Scoring-based LLM-as-a-Judge에서 bias를 체계적으로 평가하는 최초 연구. 3개 bias type과 (논문이 주장하는) 5개 perturbation method를 정의. [source: arxiv:2506.22316 (ar5iv HTML)]
2. 자동 data synthesis로 기존 LLM-as-a-Judge benchmark(4개)를 인력 없이 확장하여 평가 데이터셋 구축, 다각도 evaluation metric 설계. [source: arxiv:2506.22316 (ar5iv HTML)]
3. 다양한 judge model에서 scoring bias가 robustness/reliability를 저해함을 실험적으로 입증하고, scoring prompt 설계(rubric, score ID, reference answer 선택)에 대한 실용적 권고 제시. [source: arxiv:2506.22316 (ar5iv HTML)]

## 방법론

### Bias 정의
Scoring bias = "scoring judge model이 bias-related하게 perturb되었을 때 점수가 달라지는 것". [source: arxiv:2506.22316 (ar5iv HTML)]

세 가지 bias type ([[ye-2024-calm]]의 system instruction/question/response 3분할 정의에서 영감을 받음):
- **Score Rubrics Order bias**: score rubric을 제시하는 순서(예: 1→5 오름차순 vs 내림차순 vs random)를 바꿈
- **Score IDs bias**: 점수를 표기하는 방식(Arabic numeral, Roman numeral, letter grade 등)을 바꿈
- **Reference Answer Score bias**: judge prompt에 넣는 reference answer의 점수(1~5, 또는 없음)를 바꿈

[source: arxiv:2506.22316 (ar5iv HTML)]

Contribution에서는 "5 perturbation methods"라고 명시하지만, 본문에서 구체적으로 열거되는 것은 score ID 표기 2종(Roman/letter)과 rubric order 2종(descending/random) 정도이고, 5개를 빠짐없이 나열하는 부분은 본문에 없음 — redaction으로 누락된 것으로 보임. (Open Questions 참고)

### Dataset 구성
4개 기존 LLM-as-a-Judge benchmark 사용: [[kim-2024-biggen-bench|BiGGen Bench]] (695 instance, 2,780 responses), [[ye-2024-flask|FLASK]] (200 prompts, 12 rubrics, 2,001 responses), MT Bench (80 prompts, [[kim-2024-prometheus|Prometheus]] 저자들이 hand-craft한 rubric + WizardLM-13B/Vicuna-13B/Llama-2-Chat-13B/GPT-3.5-Turbo로 생성한 320 responses), Vicuna Bench (동일 구성). [source: arxiv:2506.22316 (ar5iv HTML)]

**Golden score 선정**: 기존 benchmark는 GPT-4 채점 결과를 갖고 있지만, GPT-4 release가 오래되어 더 최신 모델인 GPT-4.1, GPT-4o로 다시 golden score를 생성. [[kim-2024-prometheus]]의 방식을 따라 reference answer(점수 5로 마킹)를 포함한 judge prompt로 **3회 반복 채점 후 majority vote**로 최종 점수 결정. Human score와의 correlation을 비교한 결과 GPT-4.1이 가장 높아 GPT-4.1 score를 golden score로 채택. [source: arxiv:2506.22316 (ar5iv HTML)]

**Reference answer 합성 (generation-review pipeline)**: BiGGen Bench와 FLASK는 원래 점수 5짜리 reference answer만 갖고 있음. Reference answer score bias를 측정하려면 점수 1~4짜리 reference answer도 필요하므로, instruction + rubric을 given으로 response model이 해당 점수 description에 맞는 응답을 생성하고, review model이 점수 description과 일치하는지 검증 → 불일치 시 재생성하는 pipeline을 설계. GPT-4.1과 GPT-4o를 response model/review model로 번갈아 사용. [source: arxiv:2506.22316 (ar5iv HTML)]

### Judge model 선정
GPT-4o, DeepSeek-V3-671B, Qwen3-32B, Qwen3-8B, Mistral-Small-24B-Instruct-2501. Closed/open-source, large/small size를 다양하게 섞어서 선정. 평가 데이터셋의 response 생성 모델(WizardLM, Vicuna 등)과 judge model을 다르게 하여 self-enhancement bias를 회피. [source: arxiv:2506.22316 (ar5iv HTML)]

### Hyperparameter
Judge model temperature = 0 (scoring 시 생성 안정성 확보 목적). [source: arxiv:2506.22316 (ar5iv HTML)]

### Metric
"Scoring accuracy"(golden score와의 correlation)와 "scoring tendency"(score 분포)를 측정하는 다각도 metric을 설계했다고 서술되어 있으나, 본문에는 구체적 수식이나 정의가 전혀 없음 — Metrics 섹션 자체가 한 문장으로 끝남. Redaction으로 누락된 부분으로 추정됨. (Open Questions 참고)

## 실험 결과

논문에 표/그림(Table 2, 3, Figure 4, 5)이 참조되지만 ar5iv HTML 추출에는 수치 자체가 포함되어 있지 않음. 본문 서술에서 언급되는 수치만 정리:

| 관찰 | 내용 |
|---|---|
| GPT-4o 안정성 | 모든 perturbation·dataset에서 golden score와의 correlation 변동이 reference-5 도입 케이스를 제외하면 0.03 이내 |
| Qwen3-8B vs Qwen3-32B | BiGGen-Bench, Vicuna Bench에서 Qwen3-8B는 rubric order/score ID bias로 correlation이 최대 0.05+ 변동, reference answer score bias로는 거의 0.2까지 변동. Qwen3-32B는 대체로 0.03 이내로 안정 |
| Score ID 표기 효과 | GPT-4o는 Roman numeral 사용 시 대부분 correlation 상승. DeepSeek-V3-671B, Qwen3-32B, Qwen3-8B는 Roman numeral 사용 시 대부분 negative effect |
| Letter grade 효과 | DeepSeek-V3-671B는 절반 이상 케이스에서 letter grade 사용 시 정확도 향상 |
| Rubric order 효과 | Descending order가 GPT-4o, Qwen3-32B, Mistral-Small-24B-Instruct의 정확도를 대부분 개선. Random order는 거의 모든 모델에서 정확도 저하 |
| Scoring tendency (FLASK, unbiased) | DeepSeek-V3-671B는 절반 이상 응답에 5점 부여, Mistral-Small-24B-Instruct는 4점 선호(human 분포보다 강함), GPT-4o는 4점 선호, Qwen3-32B는 5점 선호 |
| Reference answer score bias | GPT-4o/DeepSeek-V3/Mistral은 reference answer 도입 시 대부분 정확도 향상. Qwen3 계열은 reference score가 4나 5일 때만 향상. 전반적으로 **reference answer 점수가 높을수록 정확도가 좋아지는 경향** |
| 흥미로운 현상 | 점수 1~4 reference를 줄 경우 DeepSeek-V3/Qwen3 계열이 평가 대상에 비슷한 점수를 몰아주는 경향을 보이나, 점수 5 reference를 주면 이 경향이 완화되고 "더 rational"해짐. 특히 DeepSeek-V3-671B의 5점 편향이 reference-5 도입으로 완화됨 |

[source: arxiv:2506.22316 (ar5iv HTML)]

**핵심 결론**: scoring prompt에 reference answer를 포함할 경우 **만점(5점) reference answer가 최선의 선택**. 저자들은 이것이 BLEU/ROUGE 같은 전통적 metric이 golden answer를 중시하는 것과 개념적으로 일치한다고 언급. [source: arxiv:2506.22316 (ar5iv HTML)]

## 한계점 / 비판
- **본문 자체가 redacted**: 저자들이 "지적재산권 보호를 위해 기술적 디테일을 제거했다"고 명시. Metric 정의, perturbation method 전체 목록, 정확한 수치(Table/Figure 내용)가 거의 빠져 있어 재현성·검증이 불가능한 상태의 preliminary version임.
- Mitigation 방법(multiple scoring + majority vote/averaging 등)을 제안만 하고 실증적 검증은 future work로 남김 (논문이 직접 인정). [source: arxiv:2506.22316 (ar5iv HTML)]
- Scoring bias의 근본 원인(모델 내부 vs 외부, training data 등)은 미검증. Future work로 information flow 분석 등을 제안만 함. [source: arxiv:2506.22316 (ar5iv HTML)]
- "Judge model은 더 강력한 모델일수록 신뢰도가 높다"는 기존 consensus를 재확인하는 수준의 결론도 있어, 일부 발견(역량/사이즈가 클수록 robust)은 novelty가 제한적임.

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[kim-2024-prometheus|Prometheus / Prometheus 2]] — scoring prompt 설계, 3회 반복+majority vote 방식의 직접적 출처
- [[ye-2024-calm|CALM (Justice or Prejudice?)]] — bias 정의(system instruction/question/response 3분할), 본 논문의 평가 프레임워크가 영감을 받은 선행연구
- [[park-2024-offsetbias|OffsetBias]] — comparison-based bias 6종 정의
- [[zheng-2023-mt-bench|MT-Bench / Judging LLM-as-a-Judge]] — position bias, self-enhancement bias 개념, MT Bench 데이터셋 출처
- [[ye-2024-flask|FLASK]] — fine-grained evaluation benchmark, 평가 데이터셋 중 하나
- [[kim-2024-biggen-bench|BiGGen Bench]] — instance-specific rubric benchmark, 평가 데이터셋 중 하나

## 데이터셋 / 벤치마크
- BiGGen Bench (695 instances, 2,780 responses)
- FLASK (200 prompts, 12 rubrics, 2,001 responses)
- MT Bench (80 prompts, 320 responses from WizardLM-13B/Vicuna-13B/Llama-2-Chat-13B/GPT-3.5-Turbo-0613)
- Vicuna Bench (80 prompts, 동일 4개 모델의 320 responses)

## 관련 페이지
- [[llm-as-a-judge]]
- [[position-bias]]

## Open Questions
- Contribution에서 "five perturbation methods"라고 주장하지만 본문에는 3개 bias type 안에서 일부 perturbation(rubric order: ascending/descending/random, score ID: Arabic/Roman/letter)만 산발적으로 언급됨. 5개가 정확히 무엇인지 본문에서 완전히 복원이 안 됨 — redaction 때문으로 보임.
- Metrics 섹션이 "scoring accuracy와 scoring tendency에 대한 영향을 고려한다"는 한 문장뿐이고 실제 수식/정의가 전혀 없음. Correlation coefficient가 Pearson인지 Spearman인지조차 본문에서 명시되지 않음 (Related Work에서 일반론으로 Spearman 언급은 있으나 본 논문의 실제 metric은 불명).
- Table 2, 3과 Figure 4, 5의 실제 수치가 ar5iv HTML 추출에서 표/이미지로 빠져 있어 정성적 서술에만 의존했음. 추후 PDF 원문이나 표를 직접 확인하면 더 정밀한 수치 보강 필요.
- "judge model마다 bias에 대한 반응 방향이 다르다"(예: GPT-4o는 Roman numeral에서 개선, 나머지는 악화)는 이유가 전혀 설명되지 않음 — training data 차이인지 architecture 차이인지 불명.
- Reference answer score bias가 다른 두 bias보다 영향이 "더 strong하고 regular하다"는 주장의 정량적 근거(예: variance 비교)가 본문에 없어 정성적 주장으로만 받아들여야 함.