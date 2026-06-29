---
title: "CodEv: An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructive Feedback"
authors: [Tseng et al.]
year: 2025
tags: [paper, automated-grading, llm, code-evaluation, chain-of-thought, ensemble, education]
relevance: 높음
added: 2026-05-28
status: draft
---

# CodEv: An Automated Grading Framework Leveraging LLMs for Consistent and Constructive Feedback (Tseng, 2025)

## 한 줄 요약
CoT prompting + LLM ensemble을 결합한 자동 코드 채점 프레임워크 CodEv를 제안하며, 소형 모델(8-9B)이 대형 모델 수준의 채점 일관성을 달성함을 보인다.

[source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

## 왜 이 논문이 나왔나
기존 자동 채점 시스템은 test case 실행 결과에만 의존하거나, LLM을 쓰더라도 GPT-4 같은 고비용 대형 모델을 전제로 했다. 실제 교육 현장에서는 비용·계산 자원 문제로 대형 proprietary 모델 사용이 어렵고, 소형 모델은 성능이 불안정하다. 또한 기존 연구들은 LLM이 생성한 feedback의 품질을 별도로 검증하지 않았다. CodEv는 소형 모델로도 일관되고 신뢰할 수 있는 채점·피드백을 제공하는 실용적 워크플로우를 목표로 한다. [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

## 핵심 기여
1. **CoT 기반 채점 템플릿**: zero-shot-CoT 프롬프트로 LLM이 correctness/readability/functionality를 기준별로 step-by-step 평가하도록 유도 → reasoning 품질 향상
2. **LLM Ensemble**: 동일 모델을 반복 쿼리 후 sampling-and-voting으로 최빈값을 최종 점수로 결정 → 랜덤 변동성 억제, 소형 모델 성능 격차 축소
3. **일관성 검증 파이프라인**: ICC를 사용한 intra-model / inter-model agreement test + G-Eval 기반 feedback 품질 평가 → 프레임워크 신뢰도 정량화

[source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

## 방법론

### 전체 파이프라인 (3단계)
1. **Template Design** → 2. **LLM Ensemble** → 3. **Robustness Test & Result Generation**

### 1. Template Design
두 가지 프롬프트 템플릿:
- **Zero-shot**: 점수 + feedback 직접 요청
- **Zero-shot-CoT**: 각 평가 기준(correctness of output 0-80점, code readability 0-10점, functionality 0-10점)을 step-by-step으로 breakdown하도록 요청. `reasoning_steps` → `comment` → `score` 순서로 JSON 출력 강제.

CoT를 적용하는 핵심 이유는 기준별 reasoning을 먼저 생성하게 함으로써 최종 점수의 근거를 명확히 하고, 모델이 partial credit을 적절히 부여하도록 유도하는 것. [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

### 2. LLM Ensemble
- 동일 프롬프트로 Q회 반복 쿼리 (실험에서 Q=10 사용)
- 세 가지 집계 방법 비교: **Sampling-and-voting** (최빈값), **Average**, **Median**
- MAE metric: $\text{MAE} = \frac{1}{m}\sum_{i=1}^{m} \left|\text{Mode}\{Score_{i,q}\}_{q=1}^{Q} - Score_{i,\text{human}}\right|$
- 실험 결과 대부분 모델에서 sampling-and-voting이 가장 낮은 MAE → 이를 최종 방법으로 채택

Li et al. (2024)의 "More Agents Is All You Need" 아이디어를 채택. [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

### 3. Robustness Test & Result Generation
**ICC (Intraclass Correlation Coefficient)** 사용:
- **Intra-model**: ICC(2, k) — two-way random model. 동일 모델의 반복 쿼리를 random rater로 취급. 일반화 가능.
- **Inter-model**: ICC(3, k) — two-way fixed model. 특정 모델 조합에만 해당하는 fixed rater 평가.

Cohen's Kappa나 Krippendorff's Alpha는 categorical 변수용이라 연속적 점수에 부적합 → ICC 선택.

**[[G-Eval]]** 기반 feedback 품질 평가:
- GPT-4o를 평가 모델로 사용
- 점수 집합 $S = \{s_1, ..., s_n\}$에 대해 각 점수의 token probability $p(s_i)$를 LLM에서 추출 → weighted sum으로 연속적 점수 산출
- BLEU/ROUGE 같은 n-gram 기반 metric은 human judgment와 상관관계가 낮아 배제 [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

## 실험 결과

### 실험 설정
- 데이터: 대만 대학 introductory programming 수강생, 문제당 30명 코드 샘플
- 과제 3종: Cyclic Quadrilateral Check, Sum of Factors Calculation, GCD Calculation (C언어)
- GT: 조교(TA) 수동 채점
- 모델: Llama 3.1 8B, Gemma2 9B (소형) / Llama 3.1 70B, GPT-4o (대형)

### Ensemble 방법 비교 (ensemble size=10)

| Model | Average | Sampling & Voting | Median |
|-------|---------|-------------------|--------|
| Llama3.1 8B | 19.02 | **17.22** | 17.42 |
| Gemma2 9B | 20.39 | 20.61 | 20.62 |
| Llama3.1 70B | 6.20 | 6.30 | **5.81** |
| GPT-4o | 6.69 | **6.30** | 6.44 |

### CodEv vs Zero-shot 비교 (ensemble size=10)

| Model | Zero-Shot MAE | CodEv MAE | diff |
|-------|---------------|-----------|------|
| Llama3.1 8B | 17.22 | **12.66** | -4.56 |
| Gemma2 9B | 20.61 | **12.32** | -8.29 |
| Llama3.1 70B | 6.30 | 6.50 | +0.20 |
| GPT-4o | 6.30 | 6.48 | +0.18 |

소형 모델에서만 유의미한 개선. 대형 모델은 CoT가 오히려 additive error를 유발해 소폭 악화. [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

### Intra-model Agreement (ICC(2,k))

| Model | ICC(2,k) | p-value | CI95% |
|-------|----------|---------|-------|
| Llama3.1 8B | 0.971 | <0.001 | [0.96, 0.98] |
| Gemma2 9B | 0.998 | <0.001 | [1.00, 1.00] |
| Llama3.1 70B | 0.981 | <0.001 | [0.98, 0.99] |
| GPT-4o | 0.989 | <0.001 | [0.99, 0.99] |

모든 모델 ICC > 0.97 → 반복 쿼리 간 매우 높은 일관성.

### Inter-model Agreement (ICC(3,k))
ICC(3,k) = 0.840, p < 0.001, CI = [0.78, 0.88] → 모델 간 채점 기준이 상당히 일치.

### Feedback 품질 (G-Eval, 0~1 scale)
모든 모델 점수 범위: [0.58, 0.74]. GPT-4o 최고. 과반수 0.5 이상이지만 개선 여지 있음. [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

## 한계점 / 비판
- 소형 모델은 여전히 대형 모델 대비 MAE ~6점 차이 (12 vs 6)
- Feedback 평가에 GPT-4o를 사용 → self-judgment bias 가능성 (GPT-4o가 GPT-4o 생성 텍스트를 평가)
- GT 자체가 TA 주관적 채점 → readability, functionality 기준의 inconsistency 내포
- 실험 규모가 작음: 3개 과제, 과제당 30명, 단일 학교
- Code-specific LLM이 general-purpose LLM보다 오히려 낮은 성능 → 코드 도메인 지식보다 reading comprehension이 채점 품질에 더 중요하다는 발견 (예상 외)
- 모델이 문제 요구사항을 초과하는 edge case를 지적하는 경향 → over-strict 피드백 [source: sources/Tseng 등 - 2025 - CodEv An Automated Grading Framework Leveraging Large Language Models for Consistent and Constructi.pdf]

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[chain-of-thought-prompting]] — Wei et al. (2023), CoT의 이론적 근거
- [[g-eval]] — Liu et al. (2023), LLM-based NLG evaluation metric
- [[more-agents-is-all-you-need]] — Li et al. (2024), ensemble 기법의 직접 출처
- [[jukiewicz-2025-systematic]] — 동일 도메인 비교 논문
- [[llama3]] — Meta Llama 3.1 모델
- [[gemma2]] — Google Gemma2 모델

## 데이터셋 / 벤치마크
- 자체 수집 데이터: 대만 국립중산대학교 정보관리학과 introductory programming 수업
- 3개 C언어 과제 (Cyclic Quadrilateral, Sum of Factors, GCD)
- 과제당 30명 학생 코드 + TA 수동 채점 (GT)
- 공개 데이터셋 아님

## 관련 페이지
- [[automated-grading]]
- [[chain-of-thought-prompting]]
- [[llm-ensemble]]
- [[intraclass-correlation-coefficient]]
- [[g-eval]]
- [[llm-evaluation]]

## Open Questions
- Gemma2 9B의 intra-model ICC가 0.998로 거의 완벽한데, 이게 진짜 일관성인지 아니면 모델이 항상 동일한 (잘못된) 점수를 내뱉는 것인지 구분이 안 됨. MAE는 높은데 ICC도 높다면 systematic bias가 있는 것
- Code-specific 모델이 general 모델보다 왜 성능이 낮은가? 채점은 코드 실행 이해보다 문제 설명 + 기준 문서 읽기 능력이 더 중요하다는 가설인데, 이를 ablation으로 검증한 게 없음
- Sampling-and-voting에서 최빈값이 없는 경우(모든 점수가 다를 때) 어떻게 처리하는지 논문에서 명시 안 됨
- 대형 모델에서 CoT가 오히려 MAE를 소폭 높이는 이유: "additive errors or misinterpretations"라고만 설명. reasoning step이 추가되면서 오히려 잘못된 방향으로 추론이 고착되는 것인지 더 분석 필요
- G-Eval score [0.58, 0.74]가 실제로 "좋은" 피드백인지 아닌지의 절대적 기준 없음. 저자들도 "개선 여지 있다"고만 함
- 30명 샘플로 ICC 계산이 통계적으로 충분한지 의문. 신뢰구간이 좁게 나온 건 문제 수가 적어서 k가 크기 때문일 수 있음