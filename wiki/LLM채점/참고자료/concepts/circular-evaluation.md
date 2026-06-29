---
tags: [concept, evaluation, methodology, ground-truth]
status: draft
---

# Circular Evaluation

LLM으로 ground truth(GT)를 구성하고, 다시 LLM으로 그 GT 대비 성능을 평가하는 순환 구조. AI 기준에 AI가 잘 맞는 건 당연하므로 외적 타당도(external validity)가 없다.

## 전형적 패턴

```
GT 구성: TA + GPT-4o + Gemini의 median
평가: 모델 출력 vs 위 GT 비교
→ GPT-4o 계열 모델이 "잘 맞는" 건 당연
```

[[yousef-2025-begrading]]의 GT 구성 방식이 정확히 이 패턴. TA가 아웃라이어일 경우 GT가 사실상 LLM 2개의 평균이 되어버린다.

## 문제점

1. **순환성**: 평가 기준 자체가 피평가 모델과 같은 계열에서 나옴
2. **human 기준 희석**: TA 점수의 가중치가 구조적으로 낮아짐
3. **기준 미확인**: "이 GT가 실제 human 전문가 기준과 얼마나 맞는가"를 별도로 검증 안 함

## 왜 이게 선행연구의 공통 약점인가

[[선행연구-gap맵핑-2026-06]]의 Gap ④ (Human GT 신뢰성)와 직접 연결됨. 대부분의 채점 논문이 human GT를 단순 가정하거나 circular 방식으로 구성하고 inter-rater ICC를 측정하지 않는다.

[[jafari-2026-expert]]·[[thomas-2026-modernizing]]은 "human GT조차 믿을 수 없다"는 걸 직접 보임 — circular evaluation은 그 신뢰성 문제를 더 심화시킨다.

## 해결 방향

- Human-only 채점자와 LLM-assisted 채점자를 분리해서 inter-rater ICC 측정
- GT 구성 과정을 평가 과정과 분리 (독립 데이터셋 또는 held-out human 채점)
