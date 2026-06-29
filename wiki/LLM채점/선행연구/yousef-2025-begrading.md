---
title: "BeGrading: large language models for enhanced feedback in programming education"
authors: [Yousef et al.]
year: 2025
tags: [paper, llm, automated-grading, programming-education, fine-tuning, lora]
relevance: 높음
added: 2026-05-28
status: draft
---

# BeGrading: LLMs for Enhanced Feedback in Programming Education (Yousef, 2025)

## 한 줄 요약
ChatQA-1.5를 LoRA로 fine-tuning한 BeGrading 모델이 프로그래밍 과제 자동 채점에서 Codestral 대비 19% absolute difference rate를 달성하며, 소형 fine-tuned 모델로도 실용적 채점이 가능함을 보였다.

[source: sources/Yousef 등 - 2025 - BeGrading large language models for enhanced feedback in programming education.pdf]

## 왜 이 논문이 나왔나
프로그래밍 과제 채점은 labor-intensive하고 피드백 제공이 느리다는 문제가 있다. 기존 automated grading은 rule-based나 test case 기반에 머물러 있었고, LLM을 직접 prompt engineering으로 쓰는 접근(GPT-3.5, GPT-4 zero-shot)은 grade prediction accuracy가 낮고 consistency가 부족했다. 특히 Lagakis et al.이 GPT-3.5/4를 그리스 MOOC에 zero-shot으로 썼을 때 복잡한 과제에서 성능 저하가 두드러졌다. 이 논문은 "도메인 특화 데이터로 소형 모델을 fine-tune하면 대형 frontier 모델에 근접할 수 있다"는 가설을 검증한다.

## 핵심 기여
1. **BeGrading 모델**: ChatQA-1.5 기반 LoRA fine-tuned 채점 모델. 소형 모델임에도 Codestral과 19% absolute difference (±0.95/5) 수준으로 alignment
2. **BeGrading Dataset**: Nile University 실제 학생 답변 3,470개 + 프로그래밍 교재 Q&A 374개 조합. GPT-4o로 synthetic 0~4점 답변 생성 후 Gemini로 cross-validation하는 augmentation pipeline
3. **평가 벤치마크 및 median-based grade correction**: TA, GPT-4o, Gemini 세 평가자의 median을 GT로 사용하는 방법론. TA grading의 subjective variance를 LLM으로 보완 가능함을 실증

## 방법론

### Dataset 구성
| 출처 | 과목 | 샘플 수 | 평균 점수 | 언어 |
|------|------|---------|---------|------|
| Programming Books | Advanced programming | 374 (model answer) | 5.0 | C++ |
| Campus | Data Structures | 234 | 1.81 | C++ |
| Campus | Intermediate Programming | 559 | 3.37 | Python |
| Campus | Intro Programming | 2,677 | 2.18 | Python |

Synthetic data 생성 절차:
1. 교재 35개 문제에서 model answer (5점) 374개 수집
2. GPT-4o에게 0~4점짜리 답변 각각 생성 요청 → 총 544개로 augmentation
3. Gemini가 GPT-4o 생성 답변을 독립적으로 채점
4. GPT-4o 의도 점수 vs Gemini 채점 점수 간 discrepancy가 임계값 이하가 될 때까지 GPT-4o에 재생성 요청 (iterative refinement)

### Fine-tuning (BeGrading)
- Base model: ChatQA-1.5
- Quantization: 4-bit precision
- LoRA: `lora_r=512`, `lora_alpha=256`, `lora_dropout=0.1`
- Learning rate: 2e-4, weight decay: 0.001
- Gradient accumulation: 4 steps, fp16
- Epochs: 2
- Train/test split: 70/30 (low-variance subset 선택 기준: TA, GPT-4o, Gemini 간 최대 grading discrepancy ≤ 1)
- Inference: `max_new_tokens=1`, `temperature=0.2`, `top_p=0.9`, `repetition_penalty=1.15`

### Prompt 설계
채점 prompt는 role-based approach 사용. Correctness(0-2점), Efficiency(0-1점), Readability(0-1점), Error Handling(0-1점)으로 rubric을 명시적으로 구조화. 실제 grading에서는 correctness 중심으로 단순화.

## 실험 결과

**BeGrading vs Codestral (100개 test instances)**
- Absolute difference rate: **19.3%** (≈ ±0.95/5)
- BeGrading은 error handling/input validation에 엄격, Codestral은 readability/functional correctness 위주

**Codestral vs Dataset Median Score**
- Absolute difference rate: **15.8%** (≈ ±0.75/5)

**Grader별 bias 관찰 (실제 campus data)**
- TA: 가장 관대, 가장 높은 점수 경향
- GPT-4o: 가장 엄격, 일관되게 낮은 점수
- Gemini: TA와 GPT-4o 사이

**Java 과제 generalization test**
- BeGrading vs Gemini: 차이 주로 0 또는 1
- Codestral: 다수 'None' 값 반환 (특정 task 처리 불가 문제)
- BeGrading vs human: strong alignment

**피드백 생성**: BeGrading이 채점 외에도 constructive feedback 생성 가능함을 Table 3으로 데모. 단, Codestral이 3점을 준 Java 코드에 BeGrading은 3점 + 개선 피드백, Codestral은 0점으로 큰 불일치 사례도 존재.

## 한계점 / 비판
- 실험 규모가 작음: 100개 test instance로 Codestral 비교. 통계적 유의성 검증 미흡
- Codestral이 'None'을 반환하는 경우 "maximum observed difference + 1"을 임의로 할당 → 비교 방법론이 BeGrading에 유리하게 편향될 수 있음
- LoRA rank 512는 매우 큼. 파라미터 절약 효과가 제한적이고 overfitting 위험
- Dataset이 Nile University 한 기관 데이터 중심 → generalizability 의문
- GT 자체가 TA+GPT-4o+Gemini median이라 circular evaluation 가능성 (GT를 만드는 데 LLM을 쓰고, LLM으로 평가)
- GPT-4o와 Gemini 비교는 논문 작성 시점의 버전이 명시되지 않아 재현성 불확실
- Dataset이 HuggingFace에 있지만 논문 작성 당시 private

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[piech-2015-deep-knowledge-tracing]]
- [[taghipour-2016-neural-essay-scoring]]
- [[brown-2020-gpt3-few-shot]]
- [[lagakis-2024-automated-grading-llm]]
- [[messer-2023-automated-grading-review]]

## 데이터셋 / 벤치마크
- **BeGrading Dataset**: Nile University 프로그래밍 과제 3,470개 + 교재 Q&A 374개 + GPT-4o synthetic augmentation. HuggingFace private (논문 출판 후 공개 예정)
- 평가 언어: Python, C++, Java (generalization test)
- 채점 scale: 0~5점 정수

## 관련 페이지
- [[llm-automated-grading]]
- [[lora-fine-tuning]]
- [[prompt-engineering]]
- [[chatqa]]
- [[synthetic-data-generation]]

## Open Questions
- LoRA rank 512는 왜 이렇게 크게 설정했나? 일반적으로 rank 8~64면 충분한데, 이게 실험적으로 선택된 건지 ablation이 없어서 알 수 없음
- Median-of-three를 GT로 쓰는 방식의 theoretical justification이 없음. TA 한 명이 항상 아웃라이어면 median이 LLM 두 개의 평균이 되는데, 이게 진짜 GT인가?
- BeGrading이 "stricter about error handling"하다는 관찰이 fine-tuning 데이터 분포 때문인지, ChatQA-1.5 base model 특성인지 분리되지 않음
- Java generalization test에서 Codestral None 반환 원인이 context length인지 언어 지원 부재인지 불명확
- Dataset의 "Introduction Programming" 과목이 2,677개로 압도적으로 많고 평균 점수도 낮음 (2.18) → class imbalance가 fine-tuning에 미친 영향 분석 없음
- 피드백 생성 품질 평가가 정성적 예시 2개뿐. BLEU/ROUGE나 human preference study가 없어 피드백 quality의 실제 수준 판단 불가