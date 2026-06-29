---
title: "A systematic comparison of Large Language Models for automated assignment assessment in programming education: Exploring the importance of architecture and vendor"
authors: [Jukiewicz]
year: 2025
tags: [paper, llm-grading, automated-assessment, programming-education, benchmarking, model-comparison]
relevance: 높음
added: 2026-05-28
status: draft
---

# A Systematic Comparison of LLMs for Automated Programming Assignment Assessment (Jukiewicz, 2025)

## 한 줄 요약
18개 LLM을 6,000개 이상의 프로그래밍 과제 제출물에 대해 체계적으로 비교한 결과, 모델들은 vendor별로 뚜렷한 grading 철학을 보이며, 최고 성능 모델도 인간 교사와의 agreement는 moderate 수준(ICC ≤ 0.47)에 그친다.

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]

## 왜 이 논문이 나왔나
LLM 기반 자동 채점 연구들이 대부분 단일 모델 또는 소수 모델만 비교하거나, 이미 outdated된 모델(GPT-3.5 시대)을 대상으로 하고 있었다. GPT-5, Claude Opus 4.1 등 최신 flagship 모델들이 출시된 시점에서 현재 상용 LLM들의 grading behavior를 side-by-side로 비교한 대규모 연구가 없었다. 특히 vendor family 간 체계적 차이, model size의 영향, human agreement 수준을 동시에 분석한 연구가 부재했다.

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]

## 핵심 기여
1. **최초 대규모 side-by-side 비교**: 4개 vendor, 18개 최신 LLM을 6,081개 programming task record에 대해 동일 조건으로 평가
2. **Vendor clustering 발견**: 같은 vendor 모델들이 통계적으로 유사한 grading pattern을 형성하며 6개 distinct cluster로 구분됨
3. **Human-AI agreement gap 정량화**: 최고 모델(claude-haiku-3.5)도 ICC = 0.470으로 "good reliability" 기준(ICC ≥ 0.75) 미달. 인간 교사는 모든 AI 모델보다 높은 점수를 부여
4. **Model size 효과 확인**: full-scale 버전이 mini/nano 변형보다 일관되게 높은 human agreement 달성

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]

## 방법론

### 데이터셋
- 인지과학 학생 대상 입문 프로그래밍 코스 4년치 데이터
- 총 ~6,500개 task record → 미응답 제외 후 6,081개 question-answer pair 사용
- 9개 주제: if-else, loops, random/time module, lists/tuples/dicts, strings, functions (basic), functions (recursion), OOP, GUI(tkinter)

### 평가 대상 모델 (18개)
- **Anthropic**: claude-3-5-haiku (20241022), claude-opus-4-1 (20250805), claude-sonnet-4 (20250514)
- **DeepSeek**: deepseek-chat, deepseek-reasoner
- **Google**: gemini-2.0-flash-lite, gemini-2.0-flash, gemini-2.5-flash-lite, gemini-2.5-flash, gemini-2.5-pro
- **OpenAI**: gpt-4.1-mini, gpt-4.1-nano, gpt-4.1, gpt-4o-mini, gpt-4o, gpt-5-mini, gpt-5-nano, gpt-5

### Prompting 전략
[[chain-of-thought]] 방식 일관 적용. 핵심 구조:
1. 모델이 먼저 자기 풀이를 생성 (출력엔 포함 안 함)
2. 학생 답안과 비교
3. `{"is_same_as_actual", "student_grade", "feedback"}` JSON만 출력

**Curriculum scope constraint** 중요: 해당 수업까지 배운 개념으로만 평가. 나중에 배울 개념 부재로 감점 금지. 이는 교육적 공정성을 위한 설계 결정.

Grading scale: correct(1) / almost correct(0.5) / incorrect(0)

### 분석 방법
- **Descriptive**: grade distribution (0/0.5/1 비율), mean, std
- **Correlation**: Spearman rank correlation (grading 방향 유사성), Cohen's κ (point-by-point exact agreement)
- **Statistical test**: Friedman test (전체 차이) + Conover post-hoc (pairwise, Holm/Holm-Sidak correction)
- **Clustering**: k-means (silhouette score로 k=6 결정) + hierarchical clustering (distance = 1−ρ Spearman)
- **Human agreement**: ICC(2,1) — 각 모델 vs 인간 교사, 그리고 각 모델 vs 18개 모델 consensus(majority vote)

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]

## 실험 결과

### 모델별 평균 점수 및 분포

| Model | Count 0 | Count 0.5 | Count 1 | Mean | Std |
|-------|---------|-----------|---------|------|-----|
| claude-haiku-3.5 | 1281 | 2207 | 2593 | 0.608 | 0.384 |
| claude-opus-4.1 | 2838 | 1399 | 1844 | 0.418 | 0.431 |
| claude-sonnet-4 | 2151 | 2060 | 1870 | 0.477 | 0.406 |
| deepseek-chat | 1956 | 2729 | 1396 | 0.454 | 0.368 |
| deepseek-reasoner | 3579 | 798 | 1704 | 0.346 | 0.440 |
| gpt-4o | 2451 | 1051 | 2579 | 0.511 | 0.455 |
| gpt-4.1-nano | 4186 | 264 | 1631 | 0.290 | 0.442 |
| gpt-5 | 2893 | 1345 | 1843 | 0.414 | 0.433 |
| **Human teacher** | — | — | 3854 | **0.726** | 0.391 |

(전체 18개 모델 중 주요 행만 선별. 인간 교사 median=1이 63.38%로 모든 AI 모델 초과)

### Grading 스타일 분류
- **Liberal** (1 비율 높음): gpt-4o, claude-haiku-3.5
- **Restrictive** (0 비율 높음): deepseek-reasoner, gpt-4.1-nano
- **Balanced** (0.5 많이 사용): claude-sonnet-4, gemini-2.0-flash-lite, deepseek-chat

### Correlation 분석
- Spearman ρ 전체 범위: 0.55–0.89 (모두 양의 상관)
- 같은 vendor 내 최고: gpt-5 family ρ ≈ 0.80–0.89, gemini family ρ ≈ 0.79–0.83
- Claude-haiku-3.5, gpt-4.1-nano는 다른 모델들과 ρ = 0.55–0.68로 낮음
- Cohen's κ 범위: 0.20–0.74. Spearman보다 일관되게 낮음 → "grading 방향은 비슷하지만 exact score 일치는 훨씬 낮다"

### 통계 검정
- Friedman test: χ²(17) = 10,630.24, p < 0.001
- 153개 pairwise 비교 중 95%에서 유의한 차이 (p < 0.05 after Holm correction)
- 유의하지 않은 7쌍 예: (gemini-2.5-flash, claude-opus-4.1), (gpt-4.1, claude-sonnet-4), (gemini-2.0-flash-lite, gpt-4o)

### Clustering (k=6)
| Cluster | 모델들 | 특징 |
|---------|--------|------|
| gpt-5 | gpt-5, gpt-5-mini, gpt-5-nano | score 1 비율 높음 |
| gpt-4 | gpt-4o, gpt-4o-mini, gpt-4.1, gpt-4.1-mini | 0.5와 1 균형 |
| Gemini | gemini 전 5종 | score 1 우세, lenient |
| DeepSeek | deepseek-chat, deepseek-reasoner | 0.5 빈번, cautious |
| Claude | claude-sonnet-4, claude-opus-4.1 | score 1 우세 |
| Outlier | gpt-4.1-nano, claude-haiku-3.5 | 각각 0 극단/0.5 극단 |

### Human Agreement (ICC)
| 최고 | claude-haiku-3.5: 0.470 (moderate) |
|------|------|
| 최저 | gpt-4.1-nano: 0.204 (slight) |
| 대부분 | 0.30–0.43 (fair~moderate) |
| 기준 | good = ICC ≥ 0.75 → **전 모델 미달** |

### Model Consensus Agreement (ICC)
- 18개 모델 majority vote를 reference로 삼으면 대부분 ICC > 0.8
- 최고: gpt-4.1-mini (0.892), claude-opus-4.1 (0.888)
- 최저: gpt-4.1-nano (0.599), claude-haiku-3.5 (0.664)
- 역설: 모델끼리는 high agreement, 인간 교사와는 moderate → "shared systematic error" 가능성

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]

## 한계점 / 비판
- 단일 기관, 단일 코스(입문 프로그래밍, 인지과학 전공자 대상)로 generalizability 제한
- Prompt 설계가 저자 경험에 의존적 → 다른 prompt 전략 비교 없음
- Human grading을 gold standard로 전제하지만, 교사 grading 자체의 신뢰도(ICC)를 검증하지 않음
- Model consensus를 reference로 쓰는 분석은 circular reasoning 위험 — 저자도 인정하고 있음
- Binary/rubric 기반 점수(0/0.5/1)만 분석, qualitative feedback 품질은 평가 안 함
- 모델 temperature 등 inference hyperparameter 미보고 — reproducibility 우려
- claude-haiku-3.5가 human agreement 1위인 이유에 대한 설명 없음 (fine-tuning 추정만)

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[cisneros-gonzález-2025-jorgpt]]
- [[dong-2024-grading]]
- [[akyash-2025-stepgrade]]

## 데이터셋 / 벤치마크
- 자체 수집 데이터셋: 인지과학 입문 프로그래밍 코스, 4개년, 6,081개 question-answer pair
- 공개 여부 불명확 (논문에서 repository 링크 미제공)
- 9개 topic 커버리지: conditionals, loops, random, data structures, strings, functions, recursion, OOP, GUI

## 관련 페이지
- [[llm-grading]]
- [[automated-assessment]]
- [[chain-of-thought]]
- [[intraclass-correlation-coefficient]]

## Open Questions
- claude-haiku-3.5가 더 큰 claude-sonnet-4, claude-opus-4.1보다 human agreement가 높은 이유가 뭔가? "specialized fine-tuning"이라고 추정하는데, 이게 사실이라면 어떤 학습 데이터 차이가 있는 건지 알 수 없음
- Human-AI agreement gap의 원인이 "AI가 틀린 것"인지 "인간 교사가 inconsistent한 것"인지 이 논문으로는 판별 불가. ICC(human vs human inter-rater)를 측정했다면 훨씬 명확했을 텐데
- Vendor clustering이 나오는 게 architecture 때문인지, training data/RLHF 방식 때문인지, 아니면 단순히 같은 base model에서 파생됐기 때문인지 불분명
- 6점 척도나 rubric 기반 더 세밀한 채점에서도 같은 clustering이 나올까? 0/0.5/1 3점 척도는 너무 조악해서 vendor 차이가 과장됐을 수도 있음
- CoT prompting 없이 zero-shot만 했을 때 결과는? 저자가 CoT만 썼는데 비교군이 없어서 CoT 효과 자체를 볼 수 없음
- Temperature=0으로 고정했는지 확인 안 됨. 같은 모델을 같은 조건에서 여러 번 돌리면 얼마나 변동이 있을까 (repeatability 이슈)

[source: sources/Jukiewicz - 2025 - A systematic comparison of Large Language Models for automated assignment assessment in programming.pdf]