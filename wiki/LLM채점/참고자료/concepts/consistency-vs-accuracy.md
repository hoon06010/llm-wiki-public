---
tags: [concept, evaluation, systematic-bias, icc]
status: draft
---

# 일관성 ≠ 정확성 (Consistency ≠ Accuracy)

자동 채점에서 자주 혼동되는 구분. ICC가 높아도 MAE가 높을 수 있다 — 모델이 "항상 같은 방향으로 틀리는" 경우.

## 과녁 비유

- **일관성 낮음 + 정확성 낮음**: 화살이 흩어져 있고 중앙에도 없음
- **일관성 높음 + 정확성 낮음**: 화살이 모여 있는데 중앙이 아님 → **systematic bias**
- **일관성 높음 + 정확성 높음**: 이상적인 상태

## 실제 사례: CodEv Gemma2 9B

[[tseng-2025-codev]]에서 Gemma2 9B의 intra-model ICC = 0.998 (거의 완벽한 일관성). 그런데 human 대비 MAE는 여전히 높음. 해석: 모델이 "항상 일관되게 human과 다른 기준으로" 채점하는 것 — 랜덤 노이즈가 아니라 systematic offset.

## 왜 중요한가

채점 시스템 평가 지표로 ICC/Spearman ρ(일관성)만 보면 systematic bias를 놓친다. **ICC + MAE를 함께 봐야** 모델이 "일관되게 맞는지" vs "일관되게 틀리는지" 구분 가능.

[[jukiewicz-2025-systematic]]에서 AI 모델끼리 ICC = 0.8 이상이지만 human ICC = 0.47인 사례도 같은 구조 — "shared systematic error" 가능성.

## 관련 개념

- [[deng-2026-rubricconditioned]] — rubric 등급 세분화 시 accuracy 하락, threshold 조이면 coverage 하락
- [[norman-2026-reliability]] — reliability(일관성)와 validity(정확성)가 따로 논다는 "consistency–bias paradox"
- [[jukiewicz-2025-systematic]] — AI 모델 간 shared systematic error 가능성
