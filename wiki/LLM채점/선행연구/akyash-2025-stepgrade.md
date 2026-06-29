---
title: "StepGrade: Grading Programming Assignments with Context-Aware LLMs"
authors: [Akyash et al.]
year: 2025
tags: [paper, llm, automated-grading, chain-of-thought, programming-education, code-evaluation]
relevance: 높음
added: 2026-05-28
status: draft
---

# StepGrade: Grading Programming Assignments with Context-Aware LLMs (Akyash, 2025)

## 한 줄 요약
Chain-of-Thought (CoT) prompting으로 GPT-4가 프로그래밍 과제를 functionality → code quality → algorithmic efficiency 순서로 sequential하게 평가하게 해서, regular prompting 대비 human evaluator와의 MAE를 전반적으로 낮췄다.

[source: sources/Akyash 등 - 2025 - StepGrade Grading Programming Assignments with Context-Aware LLMs.pdf]

## 왜 이 논문이 나왔나
전통적인 automated grading (Autolab, WebCAT 등)은 test case 기반 correctness만 보고, code quality나 efficiency는 무시한다. ML-based 방법들은 handcrafted feature에 의존해 diverse coding style에 취약하다. LLM-based 접근도 각 criterion을 isolated하게 평가하는 경향이 있어 세 기준 간의 상호의존성(e.g., 코드 품질이 나쁘면 효율성 판단도 맥락 없이 이뤄짐)을 반영하지 못한다.

핵심 동기: 세 grading criterion(functionality, code quality, efficiency)은 서로 deeply interconnected한데, regular prompting은 이를 독립적으로 처리해서 depth 없는 feedback이 나온다. [source: sources/Akyash 등 - 2025 - StepGrade Grading Programming Assignments with Context-Aware LLMs.pdf]

## 핵심 기여
1. **StepGrade framework**: CoT prompting을 grading에 적용, 세 criterion을 sequential하게 평가하는 구조적 framework 제안
2. **Context carryover**: 각 step이 이전 step의 evaluation 결과를 input으로 받아 context-aware 평가를 가능하게 함
3. **Empirical validation**: 30개 Python 과제(Easy/Intermediate/Advanced)에서 human evaluation 대비 MAE를 측정, CoT가 regular prompting보다 일관되게 낮은 MAE를 달성

[source: sources/Akyash 등 - 2025 - StepGrade Grading Programming Assignments with Context-Aware LLMs.pdf]

## 방법론

### [[chain-of-thought-prompting]] in StepGrade

세 단계로 구성된 sequential evaluation pipeline:

**Step 1 — Functional Evaluation**
- Input: assignment question + student code
- 평가 내용: 다양한 input(edge case 포함)에서 correct output 생성 여부, logical error, missing functionality
- Output: grade (1~10) + detailed feedback

**Step 2 — Code Quality Evaluation**
- Input: assignment + student code + **Step 1 결과**
- 평가 내용: variable naming, modularity, comments/docstrings, readability, best practices
- Output: grade + feedback

**Step 3 — Algorithmic Efficiency Evaluation**
- Input: assignment + student code + **Step 1 + Step 2 결과 모두**
- 평가 내용: time/space complexity, performance bottleneck, optimization 제안 (hash table, divide-and-conquer, dynamic programming 등)
- Output: grade + feedback

각 step의 prompt는 명시적으로 structured — "follow these steps: 1. ... 2. ... Finally, assign a grade" 형식. 이 explicit step enumeration이 CoT의 핵심 메커니즘.

**왜 sequential인가**: functionality가 맞아야 code quality의 맥락이 생기고, 두 결과를 봐야 efficiency 판단이 의미 있다. 예를 들어 코드가 brute-force지만 functionally correct한 경우 efficiency step에서 구체적인 대안(DP 등)을 제안할 수 있다.

[source: sources/Akyash 등 - 2025 - StepGrade Grading Programming Assignments with Context-Aware LLMs.pdf]

## 실험 결과

데이터셋: 30개 Python 과제, 실제 student submission, 3 difficulty level (각 10개)

평가 metric: MAE (Mean Absolute Error) between LLM grade and human grade

| Difficulty | Criterion | Regular MAE | CoT MAE |
|---|---|---|---|
| Easy | Functionality | 0.66 | **0.44** |
| Easy | Code Quality | 0.53 | **0.40** |
| Easy | Efficiency | 0.61 | **0.41** |
| Intermediate | Functionality | 0.71 | **0.52** |
| Intermediate | Code Quality | 0.44 | **0.24** |
| Intermediate | Efficiency | 0.51 | **0.26** |
| Advanced | Functionality | 0.62 | **0.56** |
| Advanced | Code Quality | 0.95 | **0.62** |
| Advanced | Efficiency | 0.54 | 0.58 ← CoT가 더 나쁨 |

눈에 띄는 점: Advanced efficiency에서 CoT(0.58) > Regular(0.54). 유일한 역전 케이스. 이유는 논문에서 별도 분석 없음.

Code quality에서 improvement가 가장 두드러짐 (Intermediate: 0.44 → 0.24, Advanced: 0.95 → 0.62).

[source: sources/Akyash 등 - 2025 - StepGrade Grading Programming Assignments with Context-Aware LLMs.pdf]

## 한계점 / 비판
- **데이터셋 규모**: 30개 과제만으로 검증. 통계적으로 유의미하다고 보기 어렵고, 과제 선택 bias가 있을 수 있음
- **단일 모델**: GPT-4만 사용. open-source LLM이나 다른 model family에 대한 generalizability 미검증
- **단일 학생 제출본**: 각 과제당 student submission이 몇 개인지 명시 안 됨. 그림 3 보면 과제당 1개 코드처럼 보임 → 실제 grade distribution을 반영 못할 수 있음
- **Advanced efficiency 역전**: CoT가 regular보다 나쁜 케이스(0.58 vs 0.54)가 설명 없이 넘어감
- **Human evaluator 단수 가능성**: human evaluation을 "reference standard"라 하는데 inter-rater reliability나 evaluator 수가 명시 안 됨
- **비용 미언급**: CoT는 token을 훨씬 많이 써서 API cost가 크게 늘어남. 실용성 측면 분석 없음
- **과제 종류 편향**: Python만, UCF 학생 submissions. 다른 언어/기관 일반화 미보장

[source: sources/Akyash 등 - 2025 - StepGrade Grading Programming Assignments with Context-Aware LLMs.pdf]

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[wei-2022-chain-of-thought]] — CoT prompting 원논문 (Wei et al., NeurIPS 2022)
- [[achiam-2023-gpt4]] — GPT-4 technical report
- [[dong-2024-grading-summarization]] — CodeBERT/MiniLM 기반 grading
- [[yousef-2025-begrading]] — fine-tuned LLM grading ([[begrading]])
- [[feng-2020-codebert]] — CodeBERT

## 데이터셋 / 벤치마크
- 자체 수집 30개 Python programming assignment (UCF 학생 실제 제출물)
- Easy 10개, Intermediate 10개, Advanced 10개
- Human expert evaluation을 GT로 사용
- 공개 데이터셋 아님 (논문에서 release 언급 없음)

## 관련 페이지
- [[chain-of-thought-prompting]]
- [[automated-grading]]
- [[llm-code-evaluation]]
- [[prompt-engineering]]

## Open Questions
- Advanced efficiency에서 CoT가 오히려 더 나쁜 이유가 뭘까? Context carryover가 오히려 noise를 증폭시킨 건지?
- Step 3에서 Step 1+2 결과를 모두 context로 넣으면 prompt가 매우 길어지는데, GPT-4의 attention이 앞쪽 context를 실제로 잘 활용하는지 (lost-in-the-middle 문제)?
- human grader가 몇 명이고 inter-rater agreement는 어느 정도인가? 단일 grader라면 "human evaluation"이 GT로서 신뢰성이 낮음
- 같은 과제에 대해 여러 student code를 넣으면 consistency가 유지되는가? (같은 코드를 여러 번 넣었을 때 grade variance는?)
- 이 3-step 순서(functionality → quality → efficiency)가 최적인가? quality → functionality → efficiency 순서나 병렬 평가 후 합산과 비교한 ablation이 없음
- LLM이 test case를 "assume reasonable test cases"로 직접 생성하는데, 실제로 edge case를 얼마나 잘 커버하는가? 검증 방법이 없음