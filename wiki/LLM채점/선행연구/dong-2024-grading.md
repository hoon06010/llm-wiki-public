---
title: "Grading Programming Assignments by Summarization"
authors: [Dong, Liang]
year: 2024
tags: [paper, automated-grading, code-summarization, CodeBERT, semantic-similarity, programming-education]
relevance: 높음
added: 2026-05-28
status: draft
---

# Grading Programming Assignments by Summarization (Dong, 2024)

## 한 줄 요약
CodeBERT로 학생 코드를 NL summarization으로 변환 후 assignment description과 semantic similarity를 비교해 5점 척도 자동 채점하는 시스템 — validation에서 accuracy 92% 달성.

[source: sources/Dong 및 Liang - 2024 - Grading Programming Assignments by Summarization.pdf]

## 왜 이 논문이 나왔나
기존 Online Judge(OJ) 시스템은 black-box test 방식이라 "pass / fail" 이진 판단만 가능하다. 부분 정답, incomplete program, 또는 컴파일은 안 되지만 로직이 맞는 코드에 partial credit을 줄 수 없다는 근본적 한계가 있다. 교수자가 직접 채점하면 Ebbinghaus forgetting curve 관점에서 피드백이 너무 느리고, 채점 일관성도 떨어진다. 이 논문은 "코드 자체를 비교하지 말고, 코드가 무엇을 하는지 NL로 요약한 뒤 문제 설명과 semantic similarity를 재라"는 아이디어로 이 gap을 메우려 한다.

[source: sources/Dong 및 Liang - 2024 - Grading Programming Assignments by Summarization.pdf]

## 핵심 기여
1. **코드 → NL summarization 파이프라인**: CodeBERT(encoder) + Transformer decoder 조합으로 source code를 NL 요약문으로 변환.
2. **Semantic similarity 기반 채점**: 요약문과 assignment description을 MiniLM-L6로 cosine similarity 계산 → 5점 척도(A–E) 매핑.
3. **Partial credit 지원**: 컴파일 실패·incomplete code도 채점 가능. 기존 OJ가 0점 주는 케이스에 partial grade 부여.

[source: sources/Dong 및 Liang - 2024 - Grading Programming Assignments by Summarization.pdf]

## 방법론

### 전체 파이프라인
```
[Student source code S]
       ↓ CodeBERT encoder
[feature matrix f = [h_CLS, h1, ..., h_n, h_SEP]]
       ↓ Transformer decoder
[NL summarization D(s, p)]
       ↓ MiniLM-L6 (cosine similarity)
[similarity score vs. assignment description P]
       ↓ threshold mapping
[Grade A–E]
```

### Summarization Module (Encoder-Decoder)
- **Encoder**: CodeBERT — Microsoft의 bimodal pre-trained model. programming language + NL 동시 처리. AST representation을 sequence로 변환, mask attention matrix + prefix adapter 사용.
  - Input: `X = [x_CLS, x1, x2, ..., x_n, x_SEP]`
  - Output feature matrix: `f = [h_CLS, h1, ..., h_n, h_SEP]`
- **Decoder**: multi-head self-attention 기반 Transformer. long dependency 처리에 강점. 이전 partial summarization `Y = [y_SOS, y1, ..., y_x]`를 받아 다음 토큰 예측.
- **Loss**: categorical cross-entropy
  - `H(p,q) = -Σ p(x_i) log q(x_i)`
- **Training data**: CodeSearchNet Java split (train: 164,923 / validate: 5,183 / test: 10,955)
  - 복잡한 배경지식 필요한 문제(체스 나이트 등) 제거, 수학 문제(Fibonacci 등) 유지.

### Semantic Similarity Module
- **MiniLM-L6**: 6-layer Transformer. knowledge distillation으로 CodeBERT 같은 대형 모델에서 압축. learning rate warmup + dynamic adjustment으로 fine-tuning.
- cosine similarity로 D(s,p)와 P 비교.

### Grading Threshold
| Score | Cosine Similarity Range |
|-------|------------------------|
| A | [0.90, 1.00] |
| B | [0.80, 0.89] |
| C | [0.70, 0.79] |
| D | [0.60, 0.69] |
| E | < 0.60 |

(논문에서 B/C 이하 exact threshold는 일부 암시적으로만 언급됨)

[source: sources/Dong 및 Liang - 2024 - Grading Programming Assignments by Summarization.pdf]

## 실험 결과

### Validation Test
- **데이터**: GeeksForGeeks, Edabit에서 Java 문제 N=100개 + 정답 코드 다운로드
- 정답 코드이므로 GT는 전부 'A' → accuracy = M/N (A 나온 비율)

| Grade | 비율 |
|-------|------|
| A | 92% |
| B | 7% |
| C | 1% |

- 동일 문제의 서로 다른 correct solution을 모두 A로 채점하는 사례 확인 (Figure 6).

**주의**: validation set이 "정답 코드만" 사용. 오답·부분 정답에 대한 정량 평가 없음.

[source: sources/Dong 및 Liang - 2024 - Grading Programming Assignments by Summarization.pdf]

## 한계점 / 비판
- **Validation 설계 취약**: 정답 코드 100개만 테스트. 실제로 partial credit이 맞게 부여되는지(오답 코드 채점 정확도) 검증 없음. Accuracy 92%는 "정답 코드가 A 받는 비율"이지 전반적 채점 정확도가 아님.
- **언어 단일**: Java만 실험. 언어 일반화 미검증.
- **Threshold 설정 근거 불명확**: 0.9 이상 = A라는 기준이 empirical calibration 없이 설정된 것으로 보임.
- **Summarization 품질 의존**: code summarizer가 잘못 요약하면 채점 오류가 cascading. summarizer 자체 오류 분석 없음.
- **소규모 실험**: N=100, 단일 데이터 소스, 인터넷에서 다운로드한 "정답" 코드라 실제 학생 코드와 분포 차이 존재.
- **공정성(fairness) 미해결**: 논문 스스로 future work으로 명시.

[source: sources/Dong 및 Liang - 2024 - Grading Programming Assignments by Summarization.pdf]

## 내 연구 관련성
[직접 작성 예정]

## 인용하는 주요 논문
- [[minilm-l6-knowledge-distillation]] — Wang et al. 2020, MiniLM deep self-attention distillation
- [[codesearchnet]] — CodeSearchNet dataset (Java 164k pairs)
- [[codebert]] — Microsoft CodeBERT, bimodal pre-trained model

## 데이터셋 / 벤치마크
- **CodeSearchNet** (Java): 학습용. train 164,923 / validate 5,183 / test 10,955 쌍.
- **GeeksForGeeks + Edabit Java Exercises**: validation용. 100문제 + 정답 코드.

## 관련 페이지
- [[automated-grading]]
- [[code-summarization]]
- [[semantic-similarity]]
- [[codebert]]
- [[transformer]]
- [[knowledge-distillation]]

## Open Questions
- **Threshold calibration**: cosine similarity 0.9 = A 기준이 어떻게 정해졌나? 실제 인간 채점자와 calibration했나? 다른 assignment 도메인에서도 유효한가?
- **오답 코드 처리**: 완전히 틀린 코드, 관계없는 코드를 제출하면 summarizer가 어떤 요약을 내놓는가? similarity가 낮게 나오는가, 아니면 accidentally high한 경우도 있는가?
- **Summarizer hallucination**: CodeBERT+Transformer decoder가 코드와 무관한 요약을 생성하는 경우 downstream 채점에 어떤 영향을 주는가?
- **Assignment description 표현 민감도**: 같은 문제라도 description 표현 방식이 달라지면 similarity 분포가 바뀌는가?
- **Cross-language 일반화**: Python, C++ 등 다른 언어로 CodeBERT fine-tuning 없이 적용 가능한가?
- **Bloom's taxonomy 통합**: 논문이 future work으로 언급한 교육 분류 체계(Bloom's Cognitive Competency Model)와 어떻게 연결할 수 있나?