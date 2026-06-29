---
tags: [concept, rubric, evaluation, automation, tradeoff]
status: draft
---

# Rubric 세분화의 함정 (Rubric Granularity Trap)

등급 수(granularity)를 늘리면 채점 해상도는 높아지지만 자동화 효율이 급락하는 구조적 트레이드오프.

## 메커니즘

1. 등급이 많아질수록 **모델 합의율 하락** (경계가 모호해질수록 이웃 등급 혼동 증가)
2. consensus threshold 기반 시스템에서 합의 미달 케이스 비율 증가
3. → **human defer 비율 상승** → 자동화 비율 하락
4. → 자동화를 목적으로 도입한 시스템이 오히려 수작업을 늘림

## 수치 (Deng, 2026)

[[deng-2026-rubricconditioned]]의 Trust Curve 실험 (SciEntsBank, N=10 sampling):

| 세분화 | accuracy (auto 처리 케이스) | coverage (자동 처리 비율) — strict threshold 시 |
|--------|----------------------------|-------------------------------------------------|
| 2-way  | 81.1%                      | 85.6%                                           |
| 5-way  | 64.1%                      | **54%**                                         |

threshold를 빡빡하게 조이면 5-way에서 coverage 54%까지 하락 — 절반 이상이 human으로 간다.

## 왜 중요한가

자동 채점 도입의 동기(시간 절감)가 rubric 세분화로 인해 자기 파괴되는 패턴. 등급 수 선택은 단순히 "얼마나 세밀하게 평가할 것인가"가 아니라 **자동화 목표와의 정렬** 문제.

- 2-way (pass/fail): 합의율 높음, coverage 높음, 하지만 feedback 해상도 낮음
- 5-way 이상: feedback 풍부, 하지만 자동화 비율 급락

## 실전 함의

- rubric 설계 시 "등급 수 많을수록 좋다"는 가정 경계
- 세분화가 필요하다면 threshold를 완화하거나 uncertainty가 높은 케이스에만 세분화 적용하는 hybrid 구조 고려
- [[korthals-2026-towards]]의 SURE pipeline도 같은 구조: 확신 있는 케이스만 자동 처리

## 관련

- [[deng-2026-rubricconditioned]] — 위 수치의 출처
- [[korthals-2026-towards]] — uncertainty 기반 selective automation
- [[consistency-vs-accuracy]] — 세분화가 높아지면 accuracy와 coverage 모두 하락
