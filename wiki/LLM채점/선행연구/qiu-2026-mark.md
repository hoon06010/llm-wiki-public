---
title: "Mark My Works: Autograder for Programming Courses"
authors: [Qiu et al.]
year: 2026
tags: [paper, autograding, llm, programming-education, formative-feedback, code-quality]
relevance: 높음
added: 2026-05-28
status: draft
---

# Mark My Works: Autograder for Programming Courses (Qiu, 2026)

## 한 줄 요약
Unit test + LLM-generated 설명을 결합한 로컬 autograding 시스템으로, 191명 규모 engineering 과목 pilot에서 human grading 대비 더 conservative하지만 훨씬 구체적인 technical feedback을 생성했다.

[source: sources/Qiu 등 - 2026 - Mark My Works Autograder for Programming Courses.pdf]

## 왜 이 논문이 나왔나
대형 프로그래밍 강의에서 600개 Jupyter notebook을 학기당 채점해야 하는 현실적 문제. Unit test 기반 시스템(Gradescope, CodeRunner 등)은 pass/fail 판정만 제공하고 왜 틀렸는지 설명을 못 함. LLM 기반 연구 프로토타입들은 hallucination 문제와 data governance 우려가 있음. 클라우드 의존성 없이 캠퍼스 혹은 기관 소유 인프라에서 돌릴 수 있으면서도 narrative feedback을 제공하는 시스템이 없었음.

[source: sources/Qiu 등 - 2026 - Mark My Works Autograder for Programming Courses.pdf]

## 핵심 기여
1. **Atomized rubric decomposition**: 복잡한 rubric을 독립 YAML 모듈로 분해해 각 모듈에 targeted LLM prompt를 적용. 예: `p1_parameter_interpretation` 모듈은 파라미터 해석만 평가, `p2_optimization_implementation`은 알고리즘 정확성만 평가.
2. **Three-role LLM workflow**: (1) rubric item별 점수 판정, (2) code quality critique, (3) plain-language pedagogical advice 재작성. 각 역할을 분리해 scoring 근거의 traceability 확보.
3. **Privacy-first local deployment**: Ollama 위에 Qwen-7B를 로컬 실행. 클라우드 vendor lock-in 없이 캠퍼스 서버 혹은 기관 AWS 계정에서 동작.

[source: sources/Qiu 등 - 2026 - Mark My Works Autograder for Programming Courses.pdf]

## 방법론

### 시스템 아키텍처
6개 모듈 파이프라인:
1. **Input Sources**: Moodle ZIP, 웹 업로드, CSV bulk import
2. **File Processing**: 포맷 표준화, validation
3. **Code Analysis**: PyTest 실행 + code quality metrics (lint, plagiarism 등)
4. **LLM Processing**: Qwen-7B (via Ollama) role-based prompt chain
5. **Scoring**: score extraction + validation
6. **Output Generation**: Excel 보고서, CSV, 개인별 feedback

각 모듈이 독립적으로 동작 → 한 submission이 실패해도(syntax error, 파일 누락 등) 다른 것은 계속 처리. 문제 케이스는 0점 플래그 + 수동 검토로 넘김.

### 기술 스택
- Frontend: React
- Backend: FastAPI (Python)
- Storage: MinIO (object storage) + PostgreSQL (metadata)
- Task queue: Celery + Redis
- LLM: Qwen-7B via Ollama (로컬)

### Rubric 구성 예시 (Assignment 3, 100점)
| 카테고리 | 배점 | 모듈 수 |
|---|---|---|
| Data preparation | 10 | - |
| Model implementation | 35 | - |
| Optimization algorithms | 25 | - |
| Results analysis | 15 | - |
| Code quality | 15 | - |
| **Total** | **100** | **24개 모듈** |

### Pilot 세팅
- UNSW Canberra, ZEIT1307 (1학년 engineering, 2025년)
- 191명, Jupyter notebook submission
- Assignment 2 (numerical integration + regression), Assignment 3 (nonlinear fitting + gradient descent)
- 120개 submission에 AI 적용 → 79개 full pipeline 완료, 41개 수동 검토 플래그

[source: sources/Qiu 등 - 2026 - Mark My Works Autograder for Programming Courses.pdf]

## 실험 결과

### Raw Score 비교
| Metric | Human (n=184) | AI (n=79) |
|---|---|---|
| Mean | 80.53 | 59.95 |
| Median | 83.00 | 66.41 |
| Std | 12.88 | 17.94 |
| Skewness | -1.724 | -1.409 |
| Min | 42.00 | 15.63 |
| Max | 100.00 | 87.50 |

### Correlation
- Pearson r = **-0.177**, p = 0.124 (통계적으로 유의하지 않음)
- Regression: Y = -0.25X + 79.71
- 즉, human score와 AI score 간에 linear correlation 없음

### Normalization
AI score에 min-max normalization 적용 후:
- Mean: 59.95 → 71.73
- Std: 17.94 → 22.09

### 분포 패턴
두 시스템 모두 **left-skewed** (인간: -1.724, AI: -1.409). 절대값은 다르지만 "높은 품질 vs 낮은 품질" 구분 패턴은 유사함. 다만 AI는 80-100 구간에 submission을 몰아주지 않고 더 넓게 분포 → score differentiation이 더 큼.

[source: sources/Qiu 등 - 2026 - Mark My Works Autograder for Programming Courses.pdf]

## 한계점 / 비판
- **Sample size 불균형**: human n=184 vs AI n=79. 직접 통계 비교가 제한적.
- **Negative correlation**: r = -0.177은 단순히 uncorrelated가 아니라 약하게 반대 방향. 논문은 "assessment philosophy가 다른 것"으로 해석하는데, 이게 시스템 신뢰성을 어떻게 봐야 하는지 불분명.
- **Conservative scoring 원인 불명확**: prompt calibration 문제인지, Qwen-7B 자체의 성향인지 구분 안 됨. 논문도 "prompt optimization 필요"라고만 언급.
- **41개 submission 드롭**: 전체 120개 중 34%가 pipeline 완료 못함. production 신뢰성 우려.
- **단일 과목 pilot**: UNSW Canberra 1개 과목. 다른 유형의 programming 과제나 다른 cohort로 일반화 불확실.
- **LLM hallucination**: Qwen-7B 기반. 논문은 unit test로 deterministic scaffold 제공한다고 하지만, feedback 자체의 hallucination 검증은 없음.

[source: sources/Qiu 등 - 2026 - Mark My Works Autograder for Programming Courses.pdf]

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[pankiewicz-2023-gpt-feedback]] (LLM으로 programming assignment feedback 자동화)
- [[finnie-ansley-2022-robots-coming]] (OpenAI Codex in intro programming)
- [[huang-2023-hallucination-survey]] (LLM hallucination survey)

## 데이터셋 / 벤치마크
- UNSW Canberra ZEIT1307 (2025년 offering)
- Assignment 2: numerical integration + matrix regression
- Assignment 3: nonlinear model fitting + gradient descent (SciPy curve_fit 또는 직접 구현)
- Human grading: n=184, AI grading: n=79 (subset)

## 관련 페이지
- [[llm-autograding]] (LLM 기반 automated grading 개요)
- [[formative-feedback]] (형성평가 개념)
- [[chain-of-thought]] (role-based prompting의 기반)
- [[hallucination]] (LLM hallucination 문제)
- [[qwen]] (사용된 로컬 모델)

## Open Questions
- r = -0.177이 나온 게 Qwen-7B 특성인지, prompt 설계 문제인지, 아니면 genuinely 다른 측면을 보는 건지. 다른 LLM(GPT-4, Claude)으로 같은 실험하면 correlation이 올라갈까?
- 41개 pipeline 실패의 원인 분석이 없음. syntax error가 많았던 건지, 파일 포맷 문제인지. 실패율 34%는 너무 높지 않나?
- Atomized rubric decomposition이 holistic grading보다 실제로 더 consistent한지 검증 없음. 모듈 간 independence 가정이 얼마나 유효한가?
- "Human evaluators apply leniency bias"라는 해석이 AI conservative scoring을 정당화하는 데 쓰이는데, 반대로 AI가 partial credit을 못 주는 게 pedagogy상 더 나쁜 건 아닌가?
- Local Qwen-7B vs. cloud GPT-4/Claude 성능 gap이 어느 정도인지. privacy 트레이드오프를 정량화한 연구가 필요해 보임.