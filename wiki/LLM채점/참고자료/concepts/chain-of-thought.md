---
tags: [concept, prompting, chain-of-thought, cot]
status: draft
---

# Chain-of-Thought (CoT) Prompting

LLM이 최종 답을 내기 전에 reasoning step을 명시적으로 생성하도록 유도하는 prompting 기법.

## 채점 맥락에서의 효과

### 소형 모델 (8-9B): 효과 있음

[[tseng-2025-codev]]: Gemma2 9B에 CoT 적용 시 MAE 20.6 → 12.3. 소형 모델은 기본 추론 능력이 부족하므로 reasoning step을 명시하면 partial credit 부여 등 nuance가 개선됨.

### 대형 모델 (GPT-4o 계열): 오히려 소폭 악화

[[tseng-2025-codev]]: 대형 모델에서는 CoT가 "additive errors or misinterpretations"를 유발해 MAE가 소폭 상승. 이미 잘 추론하는 모델에게 step-by-step 강제하면 잘못된 방향으로 추론이 고착될 수 있음.

> 교훈: CoT는 추론 능력 부족을 보완하는 도구. 이미 충분히 잘 하는 모델에게는 overhead이자 방해.

### Sequential CoT의 함정

[[akyash-2025-stepgrade]]: 기능성 → 가독성 → 효율성 순서로 이전 단계 결과를 컨텍스트로 넘기는 sequential 채점. 대부분 개선됐으나 복잡한 코드에서 역전 케이스 발생 — 누적 컨텍스트가 노이즈로 작용 (lost-in-the-middle). **앞 단계가 뒷 단계의 판단 근거가 되어야만 CoT 연결이 도움이 됨.**

## 관련

- [[tseng-2025-codev]] — CoT + ensemble 조합
- [[akyash-2025-stepgrade]] — sequential CoT
- [[consistency-vs-accuracy]] — CoT가 일관성은 높여도 정확성을 보장하지 않음
