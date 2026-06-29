# concepts Index

## 노트 목록
- [[hallucination]] — LLM 채점 맥락에서의 hallucination 정의, 발생 조건, 완화 전략 (cpp-grader 실전 관찰 포함)
- [[consistency-vs-accuracy]] — ICC 높아도 MAE 높을 수 있음: systematic bias. 일관성 ≠ 정확성 개념 정리.
- [[circular-evaluation]] — LLM으로 GT 구성 후 LLM으로 평가하는 순환 구조의 문제와 해결 방향.
- [[chain-of-thought]] — CoT prompting이 채점에서 갖는 효과: 소형 모델(8-9B)에서는 MAE 개선, 대형 모델에서는 오히려 소폭 악화. sequential CoT의 누적 컨텍스트 노이즈 문제 포함.
- [[r-vs-r-squared]] — Pearson R과 결정계수 R²의 차이 및 채점 연구에서의 올바른 사용법.
- [[rubric-granularity-trap]] — 등급 수(granularity)를 늘리면 모델 합의율이 하락해 자동화 비율이 급락하는 구조적 트레이드오프. 2-way vs 5-way 수치 포함.
- [[BM25]] — (stub)
- [[qwen]] — (stub)

## 관련 노트 연결
- [[hallucination]] ↔ [[chain-of-thought]]: CoT로 추론 과정을 명시하면 hallucination 감소 효과가 보고되어 있으나, 대형 모델에서는 CoT가 오히려 additive error를 유발할 수 있어 tradeoff 관계.
- [[consistency-vs-accuracy]] ↔ [[circular-evaluation]]: 둘 다 평가 신뢰성 문제. circular evaluation은 GT 자체의 신뢰성 문제, consistency-vs-accuracy는 모델 출력 평가 지표의 오독 문제.
- [[consistency-vs-accuracy]] ↔ [[rubric-granularity-trap]]: rubric 세분화가 높아지면 모델 간 agreement(일관성)와 coverage(자동화 비율) 모두 하락 — 일관성 저하가 자동화 실패로 직결되는 경로.
- [[r-vs-r-squared]] ↔ [[consistency-vs-accuracy]]: R이 높아도 MAE가 높을 수 있듯, R²로 측정한 예측력과 실제 채점 정확성은 다른 차원. 두 지표를 혼용하면 systematic bias를 놓친다.
- [[chain-of-thought]] ↔ [[rubric-granularity-trap]]: 둘 다 "더 많이/세밀하게 할수록 좋다"는 직관에 반례를 제시 — CoT는 대형 모델에, 세분화는 자동화 목표에 역효과.
