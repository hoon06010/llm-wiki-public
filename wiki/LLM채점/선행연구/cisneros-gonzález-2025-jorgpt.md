---
title: "JorGPT: Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs)"
authors: [Cisneros-González et al.]
year: 2025
tags: [paper, llm-grading, automated-assessment, programming-education, rubric, human-in-the-loop]
relevance: 높음
added: 2026-05-28
status: draft
---

# JorGPT: Instructor-Aided Grading of Programming Assignments with LLMs (Cisneros-González, 2025)

## 한 줄 요약
여러 LLM(GPT-4o, o3-mini, DeepSeek 등)을 rubric 기반으로 학부 프로그래밍 과제 채점에 적용하고, regression ensemble로 human grader와 adjusted R² = 0.9156, MAE = 0.4579를 달성했다.

[source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]

## 왜 이 논문이 나왔나

"Introduction to Programming" 같은 과목에서 학생이 많이 풀고 많이 채점받을수록 실력이 느는데, 120명짜리 수업에서 한 과제당 30분/학생이면 주당 60시간이 채점에 쓰인다. 물리적으로 과제 횟수를 늘릴 수 없고, 피로 누적으로 일관성도 떨어진다. [source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]

기존 자동 채점은 test case pass/fail이나 unit testing(JUnit, PyTest) 위주라 code quality, style, 논리적 흐름 같은 정성적 차원을 평가 못 한다. LLM이 이 갭을 메울 수 있는지 검증하는 게 동기다.

## 핵심 기여

1. **Multi-LLM 비교 프레임워크**: 동일 prompt·rubric 조건에서 6개 LLM(GPT-4o, GPT-4.1, o3-mini, Gemini 2.0 Flash, DeepSeek, Qwen-Plus)을 672개 실제 학생 제출물에 대해 비교
2. **Regression-based calibration**: 여러 LLM 점수를 predictor로 쓰는 multiple linear regression으로 instructor 점수를 근사. 단일 모델보다 훨씬 높은 예측력(R² 0.79→0.92)
3. **Canvas LMS 통합 파이프라인**: CSV export → PyQt5 GUI → LLM API → Excel 결과 → instructor review → Canvas feedback. 300시간 이상 수작업을 15분 미만으로 단축

[source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]

## 방법론

### 시스템 아키텍처

Canvas에서 학생 제출물을 CSV로 export → PyQt5 GUI에서 LLM 선택 + rubric 편집 → API 호출 → JSON + Excel 결과 저장 → instructor 검토 후 Canvas로 feedback 전달.

익명성 보장: 이름은 내부 관리용으로만 쓰고 LLM에게 전달 안 함. 빈 제출물은 API 호출 skip.

### Prompt 설계

두 파트 구조:
- **System role**: 교수 역할 부여, rubric 포함. "you are a university professor…"
- **User role**: `<CODE></CODE>` 태그로 감싼 학생 코드

Prompt injection 방어: `<CODE>` 태그로 코드 영역 명시적 구분, system/user role 분리.

Zero-shot 방식. temperature=0 (결정론적 출력).

### Rubric

5개 dimension, 각 0–10점 (총 50점):
1. **Logic**: syntax error 무시, 논리적 정확성만 평가
2. **Comments**: 주석 없으면 반드시 0점
3. **Efficiency**: 중복·비효율 여부
4. **Readability and Style**: plain text editor 환경이라 들여쓰기 미비 감점 없음
5. **Task Fulfillment**: 문제 요구사항 달성도

최종 점수는 `/50`으로 표현 후 `/10`으로 환산.

### Statistical Analysis

- Pearson correlation: LLM 점수 vs instructor 점수
- Multiple linear regression: LLM 점수들을 predictor로, instructor 점수를 response variable로
- 5-fold cross-validation, 80% train / 20% test (n=547 / 125)
- ANOVA로 유의미한 predictor 선별
- Residual analysis로 white noise, normality, homoscedasticity 확인

최종 reduced model 방정식:

```
Adjusted Assessment = 0.30944 + 0.35528·DeepSeek + 0.10219·GPT_4o + 0.53638·o3_mini + ε
```

Gemini와 GPT-4.1은 ANOVA에서 non-significant → 제외.

[source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]

## 실험 결과

### Pearson Correlation (LLM vs instructor)

| Model | Pearson r |
|---|---|
| DeepSeek | >0.9 |
| Qwen-Plus | >0.9 |
| o3-mini | >0.9 |
| GPT-4o | >0.8 |
| GPT-4.1 | >0.8 |
| Gemini 2.0 Flash | >0.8 (단, lenient bias 있음) |

### Regression Model 성능 비교

| Model | Adjusted R² | MAE |
|---|---|---|
| Full (모든 LLM) | 0.9245 | 0.4265 |
| Reduced (significant only) | 0.9156 | 0.4579 |
| DeepSeek 단독 | 0.8307 | 0.6632 |
| GPT-4o 단독 | 0.7935 | 0.7858 |
| o3-mini 단독 | 0.8820 | 0.5428 |

Full vs reduced: R² 차이 <1%, MAE 차이 0.03. Reduced 선택이 parsimony 측면에서 유리.

### Validation Set (n=125)

- MAE = 0.54
- 90%의 prediction이 절대 오차 ≤0.5점
- One-sample t-test: null hypothesis "MAE = 0.5" → p=0.3789 (기각 불가 → pedagogically acceptable)
- 오차 >0.5 케이스 대부분이 false negative (모델이 fail, instructor는 pass)

### 비용 및 처리 시간 (672 submissions)

| Model | 총 비용 | 처리 시간 |
|---|---|---|
| DeepSeek | €0.107 | 1h 53m |
| GPT-4.1 | €0.130 | 22m |
| GPT-4o | €2.948 | 47m |
| o3-mini | €3.987 | 2h 0m |
| Gemini 2.0 Flash | €0 (free tier) | 10m 47s |
| Qwen-Plus | €0 (free tier) | 24m |

Gemini가 속도 면에서 압도적. o3-mini는 output token이 많아 비용 높음.

[source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]

## 한계점 / 비판

- **Gemini의 leniency bias**: 점수 분포가 right-skewed (주로 6점대). Helpfulness bias in fine-tuning으로 추정하지만 black box라 확인 불가
- **Bias audit 미수행**: 코딩 스타일이나 학생 특성에 따른 차별적 불이익 여부를 정량적으로 검증하지 않음. 저자들도 future work으로 남김
- **단일 언어/단일 과목**: C 언어, 초급 프로그래밍만 검증. Python, Java, 고급 과목으로의 일반화 미확인
- **Prompt engineering 미탐구**: 모든 LLM에 동일 prompt 사용 → 각 모델에 최적화된 prompt 썼다면 결과가 달라졌을 가능성
- **외부 API 의존성**: 장기 안정성, 가격 변동, 데이터 프라이버시 우려
- **False negative 패턴**: Conservative bias가 있어 실제로 통과할 학생을 탈락시키는 경향. 교육 맥락에서 치명적일 수 있음

[source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]

## 내 연구 관련성

[직접 작성 예정]

## 인용하는 주요 논문

- [[akyash-2025-stepgrade]] (유사한 LLM 채점 연구)
- [[dong-2024-grading-summarization]]
- [[tseng-2025-codev]]

## 데이터셋 / 벤치마크

- 실제 학부 수업 데이터: 672개 C 언어 프로그래밍 과제 제출물
- Universidad Francisco de Vitoria, "Introduction to Programming" 과목
- 문제 유형: loops, conditionals, functions, basic data structures
- Human instructor grades를 GT로 사용
- 공개 여부: 요청 시 제공 (not publicly released)

## 관련 페이지

- [[llm-grading]]
- [[rubric-based-assessment]]
- [[human-in-the-loop]]
- [[prompt-injection]]

## Open Questions

- Gemini의 leniency bias가 fine-tuning에서 오는 건지 rubric 해석 방식 차이인지 모름. 동일 모델을 stricter system prompt로 테스트하면 어떻게 달라질까?
- Regression calibration이 training set의 instructor 스타일에 overfit된 것 아닐까? instructor가 바뀌면 재학습이 필요한 구조
- False negative (모델이 fail 판정, 실제 pass)가 10%인데, 학생 입장에서 이건 심각한 문제. 왜 conservative bias가 생기는지 원인 분석이 없음
- Temperature=0으로 고정했는데, 채점 일관성 테스트를 같은 제출물에 여러 번 돌려서 variance 측정한 게 없다. Stochastic한 모델에선 다를 수 있음
- 5개 dimension을 단순 합산해서 최종 점수를 내는데, dimension 간 weight이 동일한 게 맞는지 교육학적 근거가 없음
- 논문이 [[베이그레이딩-2025]] 같은 다른 LLM grading 논문들과 어떻게 차별화되는지 명시적 비교가 약함

[source: sources/Cisneros-González 등 - 2025 - JorGPT Instructor-Aided Grading of Programming Assignments with Large Language Models (LLMs).pdf]