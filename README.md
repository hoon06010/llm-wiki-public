# LLM Wiki

LLM / Deep Learning 논문과 개념을 정리하는 개인 지식 베이스 (Obsidian).

## 구조 (주제 우선)

```
sources/   # 원본 자료 (논문 PDF, 코드 등) — 읽기 전용
wiki/
  LLM채점/
    선행연구/        # 논문 페이지 (저자-연도-키워드.md)
    연구진행/
      01_연구계획/
      02_수행기록/
      03_보고서/
      04_PPT/
    코드에러/        # 수동 작성만
    일정/
    회의록/
    참고자료/
      concepts/      # 개념 페이지
      architectures/ # 모델 아키텍처
      synthesis/     # 여러 출처 종합
    아이디어/
    status.md        # status.py가 생성
    log.md           # ingest.py가 생성하는 ingest 로그
  개인프로젝트/
    (LLM채점과 동일한 7개 카테고리)
```

자세한 페이지 작성 규칙, ingest 워크플로우, 금지사항은 [CLAUDE.md](CLAUDE.md) 참고.

## 세팅

**1. Python 패키지 설치**
```bash
pip install -r requirements.txt
```

**2. Claude Code CLI 설치**

`ingest.py`와 post-commit auto-index hook은 `claude --print` / `claude -p`를 사용합니다.
설치: https://claude.ai/code

**3. (선택) git hook 설치**

Mac에서만 동작. 커밋 시 변경된 wiki 파일을 스캔해 각 카테고리 폴더의 `_index.md`를 자동 갱신.
새로 clone한 머신에서는 다시 설치해야 함 (`.git/hooks/`는 git이 추적하지 않음).

```bash
sh scripts/install-hooks.sh
```

연구실 리눅스 등 pull-only 환경에서는 설치하지 않는다.

## 논문 ingest

`--topic`은 `LLM채점` 또는 `개인프로젝트` 중 하나, 필수.

```bash
# 로컬 파일 (.pdf .docx .pptx .xlsx .html .txt .csv .md)
python3 ingest.py path/to/paper.pdf --topic LLM채점

# arXiv URL
python3 ingest.py https://arxiv.org/abs/1706.03762 --topic LLM채점

# 일반 웹 URL
python3 ingest.py https://some-blog.com/article --topic 개인프로젝트
```

## Lint

```bash
python3 lint.py        # 상태 체크 (broken wikilink, orphan, missing source, unprocessed paper)
python3 lint.py --fix  # broken wikilink 자동 수정
```

## Status 대시보드

```bash
python3 status.py   # wiki/[주제]/status.md 재생성 (직접 수정 금지)
```
