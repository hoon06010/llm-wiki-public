---
title: "Towards Reliable LLM Grading Through Self-Consistency and Selective Human Review: Higher Accuracy, Less Work"
authors: [Korthals et al.]
year: 2026
tags: [paper, llm-grading, self-consistency, uncertainty-estimation, human-in-the-loop, education, ensemble]
relevance: 높음
added: 2026-05-28
status: draft
---

> ⚠️ **전문 미확보 stub**: 이 페이지는 깨진 ingest 산출물(권한 요청 텍스트 + `[source:]` 누락)을 복구·정리한 것이다. 아래 요약/핵심기여/Open Questions는 이전 ingest가 실제 논문에서 뽑은 내용이고 published abstract와 일치하지만, **방법론·실험결과·한계점 full 섹션은 아직 미작성**이다. MDPI가 연구실 IP에서 자동 fetch를 차단(403)해 이 환경에선 재-ingest 불가 — Mac 등 차단 안 되는 환경에서 `python3 ingest.py "https://www.mdpi.com/2504-4990/8/3/74" --topic LLM채점`로 전문 보강 필요.

**한 줄 요약**: LLM으로 같은 답안을 20번 채점해서 self-consistency 기반 uncertainty를 추정하고, 불확실한 케이스만 human이 재채점하는 SURE 파이프라인 — ensemble + SURE 조합으로 manual grading 대비 40~90% 시간 절감하면서 human-level accuracy 달성.

[source: doi:10.3390/make8030074 (MDPI Machine Learning and Knowledge Extraction 8(3):74, 2026)]

**핵심 기여**:
1. SURE (Selective Uncertainty-based Re-Evaluation) 파이프라인: N번 반복 채점 → majority vote → certainty threshold 이하면 human flag
2. LLM ensemble이 single model보다 훨씬 좋은 certainty calibration 제공 (bimodal distribution)
3. Diversification 전략 비교: temperature/top-p tuning + ensembling만 효과적, rubric shuffling/persona/multilingual은 미효과 또는 해로움
4. gpt-oss-20b (20B reasoning) > llama-3.3-70b (70B non-reasoning) — reasoning capability가 파라미터 수보다 중요

**Open Questions**:
- τ=0.7 threshold의 cross-domain generalizability?
- Reasoning model이 grading을 잘 하는 이유 (rubric following vs task decomposition)?
- gpt-5 수준의 reasoning model이 보편화되면 SURE 없이도 acceptable해지는가?