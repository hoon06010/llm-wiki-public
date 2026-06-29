---
title: "SciAtlas: A Large-Scale Knowledge Graph for Automated Scientific Research"
authors: [Qiao et al.]
year: 2026
tags: [paper, knowledge-graph, scientific-search, neuro-symbolic, retrieval, automated-research]
relevance: 중간
added: 2026-06-02
status: draft
---

# SciAtlas: A Large-Scale Knowledge Graph for Automated Scientific Research (Qiao et al., 2026)

## 한 줄 요약
43M+ 논문을 포함한 대규모 heterogeneous academic knowledge graph SciAtlas를 구축하고, tri-path collaborative recall + graph reranking 기반의 neuro-symbolic retrieval 알고리즘으로 semantic matching을 넘어 topological reasoning을 가능하게 함.

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

## 왜 이 논문이 나왔나

기존 학술 검색 도구들은 두 가지 근본적인 문제를 갖는다.

1. **Knowledge island 문제**: 연구 성과들이 인터넷에 비구조화된 형태로 산재해 있어 학제 간 연결고리가 잠재적으로 숨겨져 있음. AI agent와 신진 연구자 모두 global topological structure를 파악하기 어려움.

2. **Retrieval paradigm의 한계**: 기존 도구들은 keyword matching이나 vector-space semantic retrieval에 의존 — 이는 근본적으로 "flattened feature comparison"이며 진정한 topological reasoning을 지원하지 못함. Deep research agentic frameworks는 iterative LLM 호출로 높은 computational cost를 유발하고, deterministic cognitive map 없이 complex trajectory를 탐색하다 logical hallucination에 취약함.

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

## 핵심 기여

1. **SciAtlas KG 구축**: 26개 학문 분야, 43.30M papers, 157M entities, 3B triplets를 포함하는 large-scale heterogeneous academic KG. 9종 entity node + 12종 relational edge로 구성된 panoramic scientific evolution network.

2. **Neuro-symbolic retrieval 알고리즘**: Lexical matching + vector retrieval + graph propagation(Random Walk with Restart)을 통합한 tri-path collaborative recall과 graph reranking. LLM의 반복 호출 없이 deterministic deep association discovery 가능.

3. **Downstream application 방향 제시**: Literature review, idea grounding/evaluation, idea generation, research trend predicting, related author retrieval, researcher background review 등 automated scientific research 전 주기를 커버하는 "cognitive map" 역할.

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

## 방법론

### KG Schema

9종 entity: Paper, Author, Institution, Keyword, Source, Topic, Subfield, Field, Domain

12종 relation:
- Semantic level: `CITES`, `RELATED_TO`
- Conceptual level: `HAS_KEYWORD`, `COOCCUR` (keyword co-occurrence)
- Direction level: `HAS_TOPIC`, `SUBFIELD_OF`, `FIELD_OF`, `DOMAIN_OF`
- Social level: `AUTHORED`, `COAUTHOR`, `AFFILIATED_WITH`, `PUBLISHED_IN`

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

### KG 구축 파이프라인

**Data source**: OpenAlex (480M+ publications, 오픈소스)

**Keyword extraction**: OpenAlex의 Concept entity가 너무 sparse(65K)하고 macroscopic해서 직접 구축. `Qwen3-30B-A3B-Instruct-2507`으로 abstract에서 3-8개 core keyword 추출. 논문 고유 시스템명이나 마케팅 표현 제외 — "hierarchical dual-path adaptive learning framework" 같은 건 bad keyword, "protein structure prediction" 같은 general reusable concept이 good keyword.

**Semantic embedding**: `bge-large-en-v1.5`로 paper title, abstract, keyword를 embed해 pre-computed vector를 KG attribute로 저장. Retrieval 속도를 위한 사전 계산.

**Storage**: Neo4j로 배포. RANGE index + FULLTEXT index + vector index(COSINE similarity, 1024 dimensions) 구성.

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

### Neuro-Symbolic Retrieval 알고리즘

#### 3-path Node Matching

**Path 1: Keyword matching**
- LLM으로 query에서 keyword 추출 + importance score 부여
- Exact text match: `score_exact(k_i, g) = s^llm_i`
- Vector match: `score_vec(k_i, g) = s^llm_i · sim(k_i, g)`, threshold θ_kw = 0.7, top-3 per keyword
- 동일 node가 여러 keyword에 매칭되면 max score 사용 → seed set K_seed

**Path 2: Semantic matching**
- Query abstract를 embed → title/abstract 각각 top-60 retrieve → `bge-reranker-large`로 rerank → top-15
- Weighted combination: `s^emb_p = (0.4·s^title + 0.6·s^abs) / (0.4·𝟙[title] + 0.6·𝟙[abs])`

**Path 3: Title matching** (query가 논문/idea인 경우)
- GROBID으로 title 추출 → LLM으로 confidence score 부여 → top-10 titles
- Fuzzy similarity: `m(t_j, p) = 0.65·seq(t_j, p) + 0.35·token_overlap(t_j, p)` (LCS 기반)
- Threshold θ_title = 0.88

Paper seed score 통합:
```
s^pre_p = λ_emb·ẽ^emb_p + λ_title·ẽ^title_p + b^pre_p
```
- exact title hit: +0.35 bonus
- fuzzy title hit: +0.10 bonus
- λ_emb = 0.3, λ_title = 0.8

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

#### Random Walk with Restart (RWR)

K_seed + P_seed에서 2-hop subgraph 확장 (각 entity type당 최대 500 nodes/hop).

각 paper의 citation-based importance:
```
imp(p) = min(1, log(1 + c_p) / log(1 + max(1, C)))
```

Seed weight: `w^seed_p = s^pre_p · (1 + γ·imp(p))`, γ = 0.5

Edge weight 정의 (주요):
| Edge | Base weight | 특이사항 |
|------|------------|---------|
| HAS_KEYWORD | β_hk = 1.20 | keyword가 seed면 w^kw_g, 아니면 ε_kw = 0.25 |
| CITES | β_cite = 1.00 | - |
| RELATED_TO | β_rel = 0.90 | - |
| AUTHORED | β_auth = 0.80 | - |
| COAUTHOR | β_coauth = 0.60 | log smoothing, cap = 2.0 |
| COOCCUR | β_cooc = 0.60 | log smoothing, cap = 2.0 |

RWR iteration:
```
r^(t+1)_v = α·s_v + (1-α)·Σ_u r^(t)_u · P(v|u)
```
수렴 조건: ||r^(t+1) - r^(t)||_1 < ε = 1e-6, 또는 T_max = 50회

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

#### Final Ranking

Graph support factor (distant node over-promotion 방지):
```
g_p = max(0.25, s̃^pre_p)
```
→ semantic relevance가 0인 paper가 순수 topology만으로 상위권 점령하는 걸 막음.

최종 score:
```
s^final_p = min(1, λ_pre·s̃^pre_p + λ_graph·s̃^graph_p·g_p + λ_imp·imp_final(p))
```
- λ_pre = 0.35, λ_graph = 0.45, λ_imp = 0.20

Top-20 논문 반환 + score breakdown + path-based explanation. 전체 과정 2분 이내 완료.

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

### Downstream Applications

- **Literature review**: venue/author/institution authority를 edge weight에 반영해 커스터마이징
- **Idea grounding**: 아이디어를 query로 사용, multi-dimensional claim 추출 → paragraph-level evidence 매칭
- **Idea generation**: "Knowledge Editing" → "Federated and Privacy-Preserving Knowledge Editing" 같은 interdisciplinary idea 생성. Eq.17의 distant node constraint를 완화해 다양성 증가.
- **Research trend predicting**: citation importance 강화, 논문 수 확대, 시계열 정렬 후 LLM summarization
- **Related author retrieval**: paper score 대신 author node score `r_a` 사용
- **Researcher background review**: 저자 전체 논문 수집 → clustering → per-cluster summarization → unified report

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

## 실험 결과

논문이 technical report 성격이라 정량적 benchmark 비교는 없음. 논문 자체에서 "qualitative analysis level"임을 명시함. 주요 수치는 KG 규모:

| Entity/Relation | 수량 |
|----------------|------|
| Paper | 43.30M |
| Author | 109.70M |
| Keyword | 3.76M |
| (Author, COAUTHOR, Author) | 2.06B |
| (Author, AUTHORED, Paper) | 149.00M |
| (Paper, CITES, Paper) | 213.88M |
| Total entities | 157M |
| Total triplets | ~3B |

분야 분포: Medicine 18.56%, Social Sciences 10.70%, Engineering 9.43%, CS 6.29%.

검색 속도: 전체 retrieval 2분 이내 (LLM-based deep research frameworks 대비 크게 단축).

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

## 한계점 / 비판

- 정량적 benchmark 평가 없음 — qualitative example만 제시. 실제로 기존 방법(Semantic Scholar, OpenScholar 등) 대비 retrieval 성능이 얼마나 좋은지 검증 안 됨.
- Author 중복 제거 미실시 — 이름이 같은 다른 저자들이 동일 node로 처리될 가능성. 논문 자체에서 "name duplication and ambiguity"로 인해 의도적 미실시라고 밝히지만, 이는 author-based retrieval 품질에 영향을 줌.
- KG 업데이트가 주기적 manual execution에 의존 — real-time update는 미래 작업으로 남겨둠.
- Neo4j 접근을 위해 사용자가 Cypher query를 직접 작성해야 함 — CLI 추상화는 아직 미완성.
- OpenAlex 기반이므로 OpenAlex가 포함하지 않는 논문은 커버 안 됨.
- Keyword extraction에 LLM(Qwen3-30B)을 사용 — 43M 논문에 적용하는 건 상당한 compute. 비용/시간에 대한 구체적 수치가 없음.

[source: sources/Qiao 등 - 2026 - SciAtlas A Large-Scale Knowledge Graph for Automated Scientific Research.pdf]

## 내 연구 관련성

[직접 작성 예정]

## 인용하는 주요 논문

- [[tong-2006-random-walk]] — Random Walk with Restart (RWR) 알고리즘의 원 논문
- [[asai-2024-openscholar]] — Scientific literature synthesis with RAG
- [[lu-2024-ai-scientist]] — Automated open-ended scientific discovery
- [[xiao-2024-bge]] — bge-large-en-v1.5, bge-reranker-large embedding/reranker 모델

## 데이터셋 / 벤치마크

- **OpenAlex**: primary data source, 480M+ publications, fully open-source
- **SciAtlas 자체**: 43.30M papers, 26 disciplines, Neo4j로 배포
- 정량 evaluation benchmark 없음 (technical report 성격)

## 관련 페이지

- [[knowledge-graph]]
- [[random-walk-with-restart]]
- [[retrieval-augmented-generation]]
- [[automated-scientific-research]]
- [[neuro-symbolic-ai]]

## Open Questions

- RWR의 restart probability α가 본문에 명시되지 않음 — 실험적으로 결정된 건지, 표준값(보통 0.15) 사용인지?
- Keyword extraction에 사용한 Qwen3-30B를 43M papers 전체에 돌렸다면 compute cost가 어마어마할 텐데, 실제로 얼마나 걸렸는지/비용은 얼마였는지 언급 없음.
- Graph support factor `g_p = max(0.25, s̃^pre_p)`에서 0.25라는 floor 값의 근거가 없음 — ablation 있는지?
- λ_pre, λ_graph, λ_imp (0.35, 0.45, 0.20) 가중치가 어떻게 결정됐는지 불명확. Tuned on held-out set이 있는지?
- Author 중복 미처리 문제 — 같은 이름 다른 저자의 논문이 섞이면 researcher background review가 엉망이 될 수 있는데, 실제로 얼마나 심각한 문제인지?
- OmniScientist와의 비교가 서술적으로만 이뤄짐 — 실제 retrieval recall/precision 비교가 없어서 우월성 주장을 검증하기 어려움.