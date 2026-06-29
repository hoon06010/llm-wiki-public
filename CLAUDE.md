# LLM Wiki Schema

## 구조 (주제 우선)

- `sources/`: 원본 자료 (논문 PDF, 아티클, 코드). 절대 수정 금지. 읽기 전용.
- `wiki/`: 지식 베이스. **주제 폴더가 최상위**, 그 안에 7개 카테고리.

```
wiki/
  LLM채점/
    선행연구/        # 논문 페이지 (저자-연도-키워드.md)
    연구진행/
      01_연구계획/
      02_수행기록/
      03_보고서/
      04_PPT/
    코드에러/        # 수동 작성만, 자동 캡처 없음
    일정/
    회의록/
    참고자료/
      concepts/      # 개념 페이지
      architectures/ # 모델 아키텍처
      synthesis/     # 여러 출처 종합
    아이디어/
    status.md        # status.py가 생성. 직접 수정 금지
    log.md            # ingest.py가 생성하는 ingest 로그
  개인프로젝트/
    (LLM채점과 동일한 7개 카테고리)
  이력서/
    (연구 주제가 아니므로 7개 카테고리 미적용. 자체 구조 사용)
    원본/           # 경력.md, 학력.md, 스킬.md — 지원서 작성용 raw 정보
    자기소개서/      # 회사명-직무.md, 지원처별 맞춤 초안
    지원기록.md      # 지원 날짜/회사/직무/상태 기록
```

연구 주제(LLM채점, 개인프로젝트류)는 위 7개 카테고리 구조를 따르고, 연구가 아닌 주제(이력서 등)는 그 주제에 맞는 자체 하위구조를 쓴다. 두 경우 모두 주제 폴더 경계를 넘는 wikilink/관련성 연결은 금지.

새 주제 폴더를 추가할 때도 이 7개 카테고리 구조를 그대로 따른다. 주제 폴더 경계를 넘어서 wikilink/관련성 연결을 만들지 않는다 — 관련성 판단은 항상 같은 주제 폴더 내부로 한정한다.

## 페이지 규칙

1. **Wikilink로 연결**: `[[concept-name]]` 형식. 다른 페이지 언급 시 항상 사용.
2. **Source attribution**: 각 주장 끝에 `[source: papers/[파일명]]` 또는 `[source: sources/[원본파일]]`
3. **YAML frontmatter** (선택): tags, status (stub/draft/mature)
4. **deadline 필드** (선택): `deadline: YYYY-MM-DD`. 컨퍼런스 마감, 미팅 등 외부 일정이 걸린 페이지에 추가. `status.py`가 주제별로 이 필드를 모아 날짜순으로 보여줌.

## 논문 자동 ingest

`ingest.py`로 다양한 형식 → `wiki/[주제]/선행연구/` MD 파일 자동 생성. `--topic` 필수.

```bash
cd ~/Documents/llm-wiki

# 로컬 파일 (.pdf .docx .pptx .xlsx .html .txt .csv .md)
python3 ingest.py path/to/paper.pdf --topic LLM채점

# arXiv URL
python3 ingest.py https://arxiv.org/abs/1706.03762 --topic LLM채점

# 일반 웹 URL (블로그, 아티클 등)
python3 ingest.py https://some-blog.com/article --topic 개인프로젝트
```

- `--topic`은 `LLM채점` 또는 `개인프로젝트` 중 하나 (필수, 기본값 없음 — 잘못된 주제에 쌓이는 것을 막기 위함)
- 로컬 파일: `sources/`에 자동 복사 (주제 무관 공용)
- PDF: PyMuPDF(fitz)로 파싱 (수식 추출 정확도 우선)
- 그 외 파일/URL: markitdown으로 변환
- arXiv URL: ar5iv.org HTML 버전 스크래핑 (실패 시 PDF fallback)
- 논문 전문을 Claude에 넘겨 분석 → 30초~2분 소요
- 파일명: `저자-연도-키워드.md`
- 처리 로그: `wiki/[주제]/log.md`

생성 후 `내 연구 관련성` 섹션은 직접 작성 필요.

## 새 source 수동 ingest 워크플로우

ingest.py 사용 불가한 자료 (블로그, 강의 노트 등):

1. 자료를 읽고 핵심 내용 파악
2. 어느 주제 폴더(LLM채점/개인프로젝트)에 속하는지 먼저 판단
3. 해당 주제의 참고자료/concepts, architectures, synthesis 등에 이미 관련 페이지가 있는지 확인
4. 있으면: 해당 페이지를 업데이트 (새 정보 통합, 모순되면 명시)
5. 없으면: 새 페이지 생성
6. 같은 주제 폴더 내 다른 페이지와 wikilink 연결 추가
7. 변경 사항을 사용자에게 간략히 보고

## ingest 시 추구할 패턴 (학습된 것)

- 단순한 코드 paraphrase X vs "왜 이렇게 했는가"의 디자인 원칙 O
- 일반적 통념 받아쓰기 X vs 통념과 다른 진짜 이유 명시 O
  - 예: weight-tying은 "파라미터 절약"이 아니라 "이론적 정합성"
- 각 페이지에 Open Questions 섹션 (확신 없는 부분 명시)
- 선행연구 페이지는 hub 역할 (다른 concept들의 entry point)

## 톤

- 학술 논문이 아닌 "내 노트" 톤. 1인칭 가능
- 정확성 > 간결함. 정확한 표현 인용은 ""로 표시
- 모순되는 정보는 양쪽 다 기록 + 어느 쪽이 더 신뢰할 만한지 의견
- **수학/ML 전문용어는 영어 원어 그대로 사용** (variance, std, residual, attention, gradient 등). 굳이 한국어로 번역하지 말 것. 한국어 문장 안에 영어 텀을 그대로 박는 자연스러운 공대생 노트 스타일.

## 관련 논문 찾기 요청 시 (예: "X에 대한 논문 찾아줘")

키워드/제목 매칭으로 후보를 찾고, 각 결과마다 **왜 X와 관련 있는지**를 1~2문장으로 설명한 뒤 링크한다. 설명 없는 단순 링크 나열은 금지.

## 자동 인덱싱 (post-commit hook)

Mac에서만 동작. `git commit` 시 `.git/hooks/post-commit` → `scripts/auto-index.sh` 실행:

- 이번 커밋에서 변경된 `wiki/` 파일들을 스캔
- `claude -p --allowedTools "Write,Edit"`로 헤드리스 호출
- **각 카테고리 폴더의 `_index.md`만 생성/수정**. 원본 노트 `.md` 파일은 절대 건드리지 않음 — "원본 노트 내용 불변" 원칙
- 관련성 연결은 같은 주제 폴더 내부로 한정
- 변경된 `_index.md`만 `git add` 후 `chore: auto-update wiki index`로 별도 자동 커밋
- 마커 커밋 메시지를 감지해 재귀 루프 방지

`.git/hooks/`는 git이 추적하지 않으므로 새로 clone한 머신에서는 다시 설치해야 함:

```bash
sh scripts/install-hooks.sh
```

연구실 리눅스는 pull-only이므로 이 hook을 설치하지 않는다.

## 연구 파이프라인 (단계 게이트)

`연구진행/01_연구계획 → 02_수행기록 → 03_보고서 → 04_PPT` 순서. 단계 전환은 **항상 사용자 수동 승인** 필요 — Claude는 다음 단계로 자동 진행하지 않고 제안만 한다.

## Zotero 연동

전체/컬렉션 동기화 없음. 사용자가 특정 논문을 요청할 때만 `mcp__zotero__*` 도구로 온디맨드 조회.

## Lint

`lint.py`로 wiki 상태를 점검할 수 있다. 모든 주제 폴더를 재귀적으로 스캔한다.

```bash
cd ~/Documents/llm-wiki

# 체크만
python3 lint.py

# broken wikilink 자동 수정 (링크 해제, 텍스트 보존)
python3 lint.py --fix
```

네 가지 체크:

1. **Broken wikilinks**: `[[target]]` 가리키는 파일 없는 것
2. **Orphaned pages**: 아무도 링크 안 하는 고립된 페이지 (선행연구/ 폴더는 hub 역할이라 제외)
3. **Missing source files**: `[source: sources/...]` 참조 중 실제 파일 없는 것
4. **Unprocessed papers**: 모든 주제의 선행연구/ 중 `내 연구 관련성`이 아직 placeholder인 것

broken wikilink는 주로 아직 ingest 안 된 논문/개념 참조. `--fix`는 `[[slug]]` → `slug` 텍스트로 바꿔준다.

## 절대 금지

- sources/ 디렉토리 수정/삭제 금지
- 기존 wiki 페이지 무단 삭제 금지 (수정 OK, 삭제는 사용자 확인 필요)
- 출처 없이 새로운 사실 주장 금지
- 주제 폴더 경계를 넘는 wikilink/관련성 연결 금지
- 코드에러/ 폴더에 자동으로 에러 기록 금지 (사용자가 명시적으로 요청할 때만 작성)
- post-commit hook이 원본 노트(.md, `_index.md` 제외) 내용을 수정하는 것 금지
