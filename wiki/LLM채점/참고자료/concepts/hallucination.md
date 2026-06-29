---
tags: [hallucination, reliability, llm-grading]
status: draft
---

# Hallucination (LLM 채점 맥락)

## 정의

LLM이 입력에 존재하지 않는 사실을 사실인 것처럼 생성하는 현상. 채점 맥락에서는 없는 변수명 언급, 로직 오독, 틀린 점수 근거 등으로 나타남.

## 채점에서 hallucination이 발생하는 조건

- **긴 코드 입력**: context window 후반부로 갈수록 집중도 저하 → 변수명·함수명 오인 빈도 증가
- **청크 분할 채점**: 전체 맥락 없이 부분만 보면 오히려 없는 의존성을 추론해 만들어냄
- **자연어 루브릭**: 채점 기준이 모호할수록 LLM이 임의로 해석 → 할루시네이션과 구분 어려운 기준 창작 발생

## 실전 관찰 (cpp-grader 개발 경험)

cpp-grader v2에서 긴 학생 코드 처리 시 실제로 목격한 패턴:
- 코드에 없는 변수명을 피드백에서 언급
- 존재하는 로직을 "구현되지 않았다"고 잘못 채점
- 루브릭 항목을 무시하고 자체 기준으로 점수 부여

v3에서 코드 청크 분할을 시도했으나 오히려 전체 맥락 상실로 hallucination이 다른 형태로 증가.

→ 현재로선 LLM 단독 채점의 구조적 한계. 컴파일/실행 기반 정답 검증과 병행해야 신뢰할 수 있음.

## 완화 전략

- JSON 구조화 루브릭: 자연어 기준보다 항목별 명세가 LLM 해석 편차 감소
- 짧은 코드 단위 처리 + 전체 맥락 요약 별도 제공 (단순 분할은 역효과)
- 자기 수정 루프 (agent loop): 한 번 생성한 채점 결과를 재검토하게 하면 일부 오류 자기 교정
- 테스트 기반 ground truth와 LLM 피드백을 분리하는 하이브리드 구조

## Open Questions

- context window가 충분히 크면 (긴 코드 전체 수용) hallucination이 줄어드는가, 아니면 길이 자체가 문제인가?
- structured output (JSON mode) 강제가 근거 hallucination도 줄이는가?

## 관련

- [[chain-of-thought]] — 추론 과정을 명시하면 hallucination 감소 효과 보고됨
