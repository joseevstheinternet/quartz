---
tags:
  - "#ai/workflow"
  - "#dev/tools"
date: 2026-04-13
---
AI 에이전트에게 컨텍스트를 잘 넘기는 방법

---

## DESIGN.md

에이전트한테 "Linear 느낌으로 만들어줘" 대신, Linear를 직접 분석한 파일을 던져주는 방식.

**Design Extractor** — URL 하나를 넣으면 해당 사이트의 디자인 언어를 분석해 DESIGN.md로 뽑아준다. 갤러리만 봐도 레퍼런스로 쓸 만하다. https://design-extractor.com

DESIGN.md에 포함되는 것들:

- Color Palette (primary, secondary, accent, background)
- Typography (폰트 패밀리, 굵기, 사이즈, 줄 높이)
- Spacing & Shape (패딩, border-radius, 레이아웃 값)
- CSS Variables (바로 쓸 수 있는 커스텀 속성)
- Theme Tags (전체 분위기 키워드)

> [!tip] 개념 정리 
> README.md가 프로젝트를 설명하고, AGENTS.md가 개발 방법을 정의한다면, DESIGN.md는 "어떻게 보여야 하는가"를 정의한다. 인간과 AI 에이전트 모두 읽고 적용할 수 있는 평문 텍스트 기반 디자인 시스템 문서.

---

## MarkItDown

어떤 파일이든 Markdown으로 변환해 주는 Microsoft의 Python 도구. PDF, Word, PPT, Excel, 이미지 전부 지원.

RAG 시스템에 데이터를 먹이는 전처리 작업에 특히 유용하다. 완전 무료, 오픈소스, 상업 이용 가능. https://github.com/microsoft/markitdown