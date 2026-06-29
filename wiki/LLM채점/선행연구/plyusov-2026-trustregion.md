---
title: "Trust-Region Behavior Blending for On-Policy Distillation"
authors: Plyusov et al.
year: 2026
tags: [paper, distillation, on-policy, knowledge-distillation, llm, rl, trust-region, math-reasoning]
relevance: 중간
added: 2026-06-02
status: draft
---

# Trust-Region Behavior Blending for On-Policy Distillation (Plyusov et al., 2026)

## 한 줄 요약
On-policy distillation(OPD) 초반에 poor student rollout 문제를 해결하기 위해, student-centered KL trust region 안에서 teacher에 가장 가까운 behavior policy를 구해 warmup 동안만 사용하는 TRB를 제안—두 math reasoning 세팅에서 비교 방법들 중 평균 최고 성능.

[source: sources/Plyusov 등 - 2026 - Trust-Region Behavior Blending for On-Policy Distillation.pdf]

## 왜 이 논문이 나왔나

[[knowledge-distillation]]에서 offline KD는 training 시 teacher-forced prefix를 쓰지만 inference 시에는 student 자신의 rollout을 쓰므로 distribution mismatch(exposure bias)가 생긴다. OPD([[on-policy-distillation]])는 student가 직접 생성한 prefix에 teacher supervision을 얹어 이 문제를 해결하지만, 새로운 문제가 생긴다: **초반 student rollout이 너무 나빠서** teacher signal이 쓸모없는 prefix 위에 얹히게 된다.

기존 대응책들(Veto, Entropy-Aware OPD, TIP 등)은 이미 방문된 prefix 위에서 learning signal을 개선하는 방식인데, TRB는 한 단계 앞으로 가서 **prefix distribution 자체를 바꾼다** — 단, per-prefix reverse-KL OPD loss는 그대로 유지.

[source: sources/Plyusov 등 - 2026 - Trust-Region Behavior Blending for On-Policy Distillation.pdf]

## 핵심 기여

1. **TRB 알고리즘**: student-centered KL trust region(DKL(µ ∥πS) ≤ε) 안에서 teacher에 가장 가까운 behavior policy µ\*를 구해 rollout 시 사용. OPD loss 자체는 변경 없음.
2. **Closed-form solution + bisection**: µβ(a) ∝ πS(a)^(1−β) · πT(a)^β 꼴의 geometric interpolation이 analytic solution임을 유도. β\*는 bisection으로 찾음(DKL(µβ ∥πS)이 β에 대해 monotone nondecreasing이므로 유효).
3. **Annealed warmup**: ε를 선형 감소시켜 warmup 끝나면 pure student rollout으로 복귀. teacher guidance가 초반에만 필요하다는 직관과 맞음.

[source: sources/Plyusov 등 - 2026 - Trust-Region Behavior Blending for On-Policy Distillation.pdf]

## 방법론

### OPD Objective (고정)

$$\mathcal{L}_\text{OPD}(\theta) = \mathbb{E}_{h \sim P_{\pi_S}}[D_\text{KL}(\pi_\theta(\cdot|h) \| \pi_T(\cdot|h))]$$

reverse-KL을 student 자신이 방문한 prefix h에 대해 계산. top-k support(k=16)에서 추정하는 Li et al.(2026) 방식 사용.

### Per-Prefix Behavior Policy (TRB의 핵심)

$$\mu^*(\cdot|h) = \arg\min_\mu D_\text{KL}(\mu \| \pi_T) \quad \text{s.t.} \quad D_\text{KL}(\mu \| \pi_S) \leq \varepsilon$$

→ Lagrangian 풀면 closed-form:

$$\mu_\beta(a|h) = \frac{\pi_S(a|h)^{1-\beta} \cdot \pi_T(a|h)^\beta}{Z_\beta(h)}$$

- β=0이면 µ=πS (pure student)
- β=1이면 µ=πT (pure teacher), 단 teacher가 trust region 밖이면 binary search로 β\* 찾음
- DKL(µβ ∥πS)는 β에 monotone nondecreasing (proof: d/dβ = β · Var[r] ≥ 0, where r=log q/p) → bisection 가능

### 왜 trust region이 효율적인가 (Appendix F)

소 budget ε에서 teacher KL 감소는 √ε order, student KL 비용은 ε order. 즉 초반 작은 deviation으로 큰 teacher-closeness 개선을 얻을 수 있음.

### Annealed Warmup Schedule

$$\varepsilon_k = \varepsilon_0 \left(1 - \frac{k}{K}\right), \quad k \leq K$$

하이퍼파라미터: initial budget ε₀ ∈ {0.001, 0.005, 0.01, 0.02, 0.05}, warmup horizon K ∈ {15, 25, 50}.

### 비용 구조

- TRB는 student와 teacher를 동시에 메모리에 올려야 하고 online teacher decoding 필요
- teacher forward pass는 standard OPD와 FLOP 수 유사하지만 batched → sequential로 바뀌어 wall-clock 느릴 수 있음
- warmup 이후엔 student-only 프로파일로 복귀

[source: sources/Plyusov 등 - 2026 - Trust-Region Behavior Blending for On-Policy Distillation.pdf]

## 실험 결과

두 세팅: Qwen3-1.7B-Base ← Qwen3-8B, Qwen3-0.6B-Base ← Qwen3-4B. 8×H100, verl + SGLang.

### Main Table (pass@1, best checkpoint)

| Method | 1.7B←8B Avg | 0.6B←4B Avg |
|---|---|---|
| **TRB (ours)** | **33.2** | **44.4** |
| Temperature warmup | 32.8 | 44.0 |
| SKD (interleaved) | 32.7 | 44.2 |
| Veto | 32.6 | 43.7 |
| Fixed-ε blending | 32.6 | 43.8 |
| Vanilla OPD | 32.3 | 44.0 |
| SFT warmup | 32.2 | 43.4 |

- TRB가 두 세팅 모두에서 평균 1위. 단, 개별 벤치마크(예: AIME24)에선 다른 방법이 이기는 경우 있음.
- Fixed-ε vs TRB: 같은 per-prefix solver를 쓰는데 annealing 유무 차이로 TRB가 우위 → teacher guidance는 초반에만 유용하다는 근거

### Diagnostic: 초반 prefix quality (Figure 4)

TRB prefix를 truncate해서 teacher/student로 continuation → 모든 truncation length에서 vanilla OPD prefix 대비 success rate 높음. TRB가 실제로 "더 좋은 출발점"에 학습을 세팅해줌을 보여줌.

### 정성적 예시 (Figure 8)

첫 warmup step에서 pure student rollout은 문제와 무관한 텍스트 생성(날씨, COVID), TRB(ε=0.01)는 노이즈 있지만 base-b 산술 구조 유지.

[source: sources/Plyusov 등 - 2026 - Trust-Region Behavior Blending for On-Policy Distillation.pdf]

## 한계점 / 비판

- 실험이 Qwen3 math reasoning 두 세팅뿐 — 다른 도메인(코드, 대화), 다른 teacher-student gap에서 일반화 불명확
- TRB warmup 중 student+teacher 동시 메모리 상주 필요 → GPU memory 증가 (ΔM ≈ WQ + KVQ)
- 개선 폭 자체가 작음 (Avg +0.4~0.9 pass@1). 실용적 유의성은 맥락에 따라 다를 수 있음
- warm up horizon K와 ε₀ sweep 필요 — 실제 사용 시 튜닝 비용 존재
- 이론적으로는 token-level trust region이 sequence-level KL bound를 주지만(Appendix G: DKL(Pµ ∥PS) ≤ Tε), T가 크면 bound가 느슨해짐

[source: sources/Plyusov 등 - 2026 - Trust-Region Behavior Blending for On-Policy Distillation.pdf]

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문

- [[gu-2023-minillm]] — MiniLLM: reverse-KL OPD의 원조
- [[agarwal-2024-gkd]] — GKD/OPD: on-policy distillation 프레임워크
- [[xu-2025-skd]] — Speculative Knowledge Distillation: teacher token injection으로 gap 줄이기
- [[li-2026-rethinking-opd]] — OPD trajectory quality 분석, top-k support KL estimation
- [[jang-2026-veto]] — Veto: target distribution 쪽에서 개입
- [[jin-2026-entropy-aware]] — Entropy-Aware OPD: divergence 자체를 바꿈
- [[bengio-2015-scheduled-sampling]] — Scheduled Sampling: annealing warmup의 선조격 아이디어
- [[ross-2011-dagger]] — DAgger: imitation learning에서의 on-policy data collection

## 데이터셋 / 벤치마크

- **MATH500** — Hendrycks et al. 2021, math word problems
- **AIME24, AIME25** — AMC/AIME competition problems
- **AMC** — American Mathematics Competition
- **OlympiadBench** — He et al. 2024, olympiad-level bilingual scientific problems
- **GSM8K** — Cobbe et al. 2021, grade school math
- Training data: OpenThoughts3-1.2M corpus에서 25,600 prompts 샘플링

## 관련 페이지

- [[knowledge-distillation]]
- [[on-policy-distillation]]
- [[reverse-kl-divergence]]
- [[trust-region-methods]]
- [[exposure-bias]]
- [[behavior-cloning]]

## Open Questions

- Annealing schedule이 linear일 필요가 있나? cosine이나 step decay와 비교가 없음
- ε₀와 K의 최적값이 teacher-student gap 크기와 어떤 관계인가? 더 큰 gap(예: 70B→1B)에서 다른 sweep 범위가 필요할 것 같은데
- Sequence-level KL bound DKL(Pµ ∥PS) ≤ Tε에서 T=7168 기준이면 ε₀=0.02라도 bound가 ~143까지 열림 — 이게 실제 rollout divergence랑 얼마나 tight한가?
- Token-level geometric interpolation µβ = πS^(1-β)·πT^β가 logit space에서 linear interpolation과 어떻게 다른가? 실용적 차이가 있는지
- TRB를 RLHF/GRPO처럼 reward-based on-policy 학습에 적용할 수 있을까? 혹은 이미 teacher가 없는 세팅에서 유사 아이디어를 어떻게 쓸 수 있나
- SFT warmup이 두 세팅에서 모두 최하위에 가까운 이유가 뭔가 — offline 데이터로 warmup하면 distribution shift가 오히려 OPD 진입을 방해하는 건지