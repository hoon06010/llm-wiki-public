---
title: "GrepSeek: Training Search Agents for Direct Corpus Interaction"
authors: [Salemi et al.]
year: 2026
tags: [paper, search-agent, retrieval, RL, GRPO, RAG, information-retrieval, shell-commands]
relevance: 중간
added: 2026-06-02
status: draft
---

# GrepSeek: Training Search Agents for Direct Corpus Interaction (Salemi, 2026)

## 한 줄 요약
Index 없이 Unix shell command로 corpus에 직접 접근하는 compact DCI search agent를 학습시켜, 7개 QA benchmark에서 dense retrieval 기반 search agent보다 전반적으로 높은 F1을 달성했다.

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]

## 왜 이 논문이 나왔나

기존 [[RAG]] 기반 agentic search는 pre-computed index에 의존한다. 이 방식은 세 가지 문제가 있다:

1. **Chunking이 고정됨**: 검색 단위가 사전에 결정된 chunk이므로 쿼리에 맞는 granularity로 정보를 추출하기 어렵다.
2. **Semantic conflation**: Dense embedding은 비슷한 entity를 하나의 벡터 공간에 뭉개버려 multi-hop reasoning에서 entity disambiguation이 어렵다.
3. **인프라 비용**: 수십~수백 GB의 embedding index 저장 공간 + 수십 A100-hour의 사전 indexing 비용.

동시대 연구(Li et al. 2026, Sen et al. 2026)가 DCI(Direct Corpus Interaction) 개념을 제안했지만, Claude 같은 대형 proprietary model에 inference-time prompting으로 구현해서 쿼리당 최대 1시간이 걸리는 비현실적인 시스템이었다. GrepSeek은 compact model을 학습시켜 DCI를 "learned capability"로 만들고, 병렬 실행 엔진으로 latency를 실용적 수준으로 낮추는 것이 목표다.

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]

## 핵심 기여

1. **Direct Corpus Interaction(DCI) agent 학습**: `rg`, `grep`, `awk`, `head` 등 Unix shell command로 21M document Wikipedia corpus에 직접 접근하는 Qwen3.5-9B 기반 agent를 학습.
2. **2-stage training pipeline**: RL의 불안정성을 해결하기 위해 (i) answer-aware Tutor + answer-blind Planner로 cold-start SFT dataset 생성, (ii) GRPO로 RL fine-tuning.
3. **Sharded-parallel execution engine**: Corpus를 S개 shard로 분할해 shell pipeline을 병렬 실행. sequential execution과 byte-exact equivalence를 보장하면서 최대 7.6× 속도 향상 (5.39s → 0.71s).

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]

## 방법론

### DCI Agent 구조

[[ReAct]] framework 기반. 매 step에서:
- `<think>` 태그 안에 reasoning trace 생성
- `<tool_call>` 태그로 shell command 발행
- `<tool_response>`로 execution 결과 수신
- 최종 답은 `<answer>` 태그

Action space: `rg, grep, find, sed, awk, head, tail, cat, ls, wc, sort, cut, uniq, tr`. 실제로는 `rg`와 `head`가 대부분. 파이프 가능, redirection/command chaining 불가.

### 2-Stage Training

#### Stage 1: Cold-Start SFT Data Generation

핵심 문제: RL을 처음부터 적용하면 agent가 너무 넓은 command를 쓰거나 엄청난 양의 context를 가져와서 VRAM/RAM OOM이 발생한다 (1024GB RAM 시스템에서도 실패).

**Backward Phase (Tutor가 담당)**:
- Question q와 gold answer y로부터 sub-query chain을 역순으로 구성.
- 각 step에서 Tutor(Qwen3.5-27B)가 현재 target answer를 retrieve하는 shell command를 제안.
- 핵심 제약: **answer-leak rule** — command에 target entity나 alias를 검색어로 쓰면 안 됨. Inference time에 agent는 답을 모르므로 realistic한 search behavior를 학습시키기 위함.
- 최대 M=5번 refinement. 매번 command 실행 후 retrieved doc이 answer를 entail하는지 검증.
- Bridge entity extraction: 현재 step의 retrieved doc에서 이전 sub-query의 답이 될 entity 추출 → 다음 backward hop의 target이 됨.

**Forward Phase (Planner가 담당)**:
- Backward로 검증된 chain을 시간 순으로 뒤집어 forward trajectory로 변환.
- Answer-blind Planner(Qwen3.5-27B)가 지금까지의 interaction history만 보고 reasoning + command 초안 작성.
- Tutor가 초안 reasoning을 verified command ci와 align하도록 편집. 단, causal history에서 도출 불가능한 future information은 절대 leakage 불허.

**Quality Filtering**:
- Planner가 생성한 최종 답의 token-level F1 > 0 확인.
- Trajectory coherence judge가 4가지 check 수행: (1) reasoning leak, (2) command leak, (3) reasoning과 action 불일치, (4) 최종 답이 history로 지지되지 않음.

#### Stage 2: GRPO

SFT 이후 [[GRPO]](Group Relative Policy Optimization, Shao et al. 2024)로 RL.

- 각 query마다 n=5개 trajectory 샘플링.
- Reward: R(τ) = ϕ(τ) × Rans(τ)
  - ϕ: binary format indicator (구조 유효성)
  - Rans: token-level F1 (max over reference answers)
- Advantage normalization:
  ```
  A(i) = (R(τ(i)) - mean(R)) / (std(R) + ε)
  ```
- KL penalty 없음(coefficient=0), PPO clip ratio=0.2.

### Efficient Corpus Interaction

**Sharded-Parallel Execution**:

Shell pipeline을 파싱해서 5가지 merge strategy 중 하나로 분류:
- `CONCAT`: 완전히 stateless pipeline → shard 결과 그냥 concat
- `HEAD`: `head -n K`로 끝나는 경우 → 각 shard에서 top-K 후 concat, 다시 global top-K
- `COUNT`: `wc -l`로 끝나는 경우 → 각 shard count 합산
- `SORTHEAD`: `sort [| uniq] | head -n K` → k-way merge 후 top-K
- `SEQUENTIAL`: 위 패턴에 맞지 않으면 안전하게 sequential 실행

분류는 conservative하게 동작 — unsafe flag(-n, -c, -A/-B/-C, sed -i 등)나 cross-line state가 있으면 즉시 sequential fallback.

**Persistent Daemon**: corpus와 shard를 RAM(/dev/shm)에 올려두고 Unix socket으로 통신. Process startup/corpus loading 오버헤드 제거.

### 학습 설정 요약

| Phase | 설정 |
|-------|------|
| 모델 | Qwen3.5-9B (policy), Qwen3.5-27B (Tutor/Planner) |
| SFT 데이터 | 10k trajectories (NQ 5k + HotpotQA 5k) |
| SFT epochs | 1 |
| GRPO steps | 200 |
| Group size | 5 |
| Max turns | 6 |
| Max seq len | 16,384 tokens |
| Hardware | 4× A100 80GB |

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]

## 실험 결과

### Main Results (token-level F1)

| Method | NQ | TriviaQA | PopQA | HotpotQA | 2Wiki | MuSiQue | Bamboogle | Avg |
|--------|-----|---------|-------|---------|-------|---------|-----------|-----|
| Search-R1 (Qwen3-4B) | 0.507 | 0.769 | 0.510 | 0.559 | 0.430 | 0.288 | 0.699 | 0.544 |
| **GrepSeek** | **0.522**↑ | 0.767 | 0.486↓ | **0.623**↑ | **0.518**↑ | **0.301** | 0.621 | **0.569**↑ |

- NQ, HotpotQA, 2Wiki, MuSiQue: statistically significant 개선 (student t-test, p<0.05)
- TriviaQA, Bamboogle: 비유의적 소폭 하락
- PopQA: statistically significant 하락 (long-tail entity, diacritic 문제)
- 전체 micro-average: 0.5691 (best baseline 0.5441 대비 유의미한 개선)

### Latency vs. Dense Retrieval

| 시스템 | 쿼리당 지연 | RAM | 사전 indexing |
|--------|-----------|-----|--------------|
| GrepSeek | 8.67s | 14GB | ~1분 |
| Search-R1 (E5) | 4.77s | 70GB | 3.2 A100-hrs |
| Search-R1 (Qwen3-4B) | 6.07s | 221GB | 62.4 A100-hrs |

E2E latency는 더 길지만 (긴 reasoning trace와 LLM decoding 7.86s), tool execution은 0.81s로 낮다. Indexing 비용이 제로에 가깝고 RAM 요구량이 훨씬 적다.

### Shard 수에 따른 speedup

| Shards | Latency |
|--------|---------|
| 1 | 5.39s |
| 8 | 1.22s |
| 32 | 0.71s (7.6×↑) |

### Ablation

| Variant | NQ | HotpotQA | 2Wiki | Avg |
|---------|-----|---------|-------|-----|
| GrepSeek (full) | 0.522 | 0.623 | 0.518 | 0.569 |
| w/o GRPO | 0.388 | 0.474 | 0.207 | 0.425 |
| w/o SFT | 0.290 | 0.371 | 0.184 | 0.331 |

SFT 없으면 RL 자체가 붕괴. SFT가 command generation의 structural primitive를 확립하고, RL이 그 위에서 high-level search strategy를 refine하는 구조.

### Training Dynamics (RL 200 steps 동안)

SFT가 확립하는 것 (RL 동안 안 변함): pipe depth, fixed-string matching(-F 사용), truncation 패턴, cascaded filtering 비율.

RL이 refine하는 것: trajectory당 command 수 감소 (3.06 → 2.56), command당 context 증가 (head -n ~5 → ~10), reasoning token 증가 (4,251 → 6,409). 즉 단순 반복 검색 대신 더 복잡한 multi-stage pipeline으로 한 번에 더 많은 정보를 뽑는 방향으로 진화.

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]

## 한계점 / 비판

- **Surface-form brittleness**: `rg -F`는 exact string match라 diacritic(Édouard vs Edouard), 스펠링 변형에 취약. 해당 page에 접근 못 하면 parametric memory로 fallback해서 틀린 답 생성.
- **Ranking 없음**: Unix 도구는 relevance ranking이 아닌 file order로 결과를 반환. 정답이 나중에 나오면 매몰됨.
- **E2E latency**: 8.67s로 dense retrieval(4.77~6.07s)보다 느림. 긴 reasoning trace와 LLM decoding이 병목.
- **Lexical-only**: semantic similarity 개념이 없어 의미는 같지만 표현이 다른 쿼리에 취약. TriviaQA/Bamboogle에서 소폭 하락.
- **Training 데이터 의존성**: NQ + HotpotQA만으로 훈련. PopQA 같은 long-tail distribution에서 유의미한 성능 저하.
- **콜드스타트 데이터 생성 비용**: Qwen3.5-27B Tutor/Planner로 10k trajectory 생성 필요. 새 도메인 적용 시 비용 재발생.

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]

## 내 연구 관련성

[직접 작성 예정]

## 인용하는 주요 논문

- [[jin-2025-search-r1]] — Search-R1: GRPO로 search agent 학습, 주요 baseline
- [[li-2025-search-o1]] — Search-O1: inference-time prompting 기반 agentic search
- [[lewis-2020-rag]] — RAG 원논문
- [[shao-2024-deepseekmath]] — GRPO 알고리즘 출처
- [[trivedi-2023-ircot]] — IRCoT: chain-of-thought과 retrieval interleaving
- [[yao-2023-react]] — ReAct framework

## 데이터셋 / 벤치마크

**Single-hop**:
- NaturalQuestions (NQ) — Google 실사용 쿼리, Wikipedia 기반
- TriviaQA — trivia 전문가 작성, 복잡한 언어구조
- PopQA — long-tail entity 특화, parametric knowledge 실패 케이스

**Multi-hop**:
- HotpotQA — 2개 이상 Wikipedia 문서 필요
- 2WikiMultihopQA — Wikidata property 기반 compositional 추론
- MuSiQue — shortcut reasoning 방지 설계, 엄격한 multi-hop
- Bamboogle — 표준 검색 엔진을 우회하도록 설계된 소규모 hard benchmark

**Corpus**: 2018 Wikipedia dump, 21M documents, ~14GB

## 관련 페이지

- [[retrieval-augmented-generation]]
- [[GRPO]]
- [[ReAct]]
- [[dense-retrieval]]
- [[BM25]]
- [[agentic-search]]

## Open Questions

- **Hybrid retrieval**: 논문 자체에서 future work으로 언급. DCI + dense retrieval을 어떻게 조합할지 — retrieval을 먼저 하고 DCI로 검증? 아니면 쿼리 타입에 따라 routing?
- **Cold-start data quality vs. quantity**: 5k → 10k 구간에서 성능 plateau. 이게 데이터 다양성의 한계인지, 아니면 RL이 충분히 오래 돌면 극복 가능한지.
- **Fuzzy matching 통합**: `rg --fuzzy` 나 approximate string matching으로 diacritic 문제를 해결하면 PopQA 성능이 올라올까? 그런데 그렇게 하면 false positive가 늘어서 multi-hop에서 오히려 entity disambiguation이 나빠질 수도.
- **Agent가 regex를 활용하지 않는 이유**: 거의 모든 command가 `-F`(fixed string). Regex를 쓰면 표현력이 높아지는데, SFT 데이터에서 `-F`가 주류였기 때문인가? RL이 이걸 바꾸지 않은 게 의도적인지, 아니면 reward signal이 약해서인지.
- **Generalization to non-Wikipedia corpora**: 21M Wikipedia로만 학습. 논문 자체, 코드, 도메인 특화 corpus에서 DCI가 잘 동작할지 — 특히 corpus 구조가 다를 때 system prompt를 어떻게 바꿔야 하나.
- **E2E latency 개선**: reasoning trace가 길어질수록 decoding이 병목. Compact trajectory generation이 실제로 성능 손실 없이 가능한가?

[source: sources/Salemi 등 - 2026 - GrepSeek Training Search Agents for Direct Corpus Interaction.pdf]