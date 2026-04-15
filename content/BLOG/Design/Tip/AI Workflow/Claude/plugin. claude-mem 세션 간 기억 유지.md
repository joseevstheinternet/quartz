---
tags:
  - "#claude-code"
  - "#dev/tools"
date: 2026-04-13
---
# claude-mem: 세션 간 기억 유지

Claude Code는 기본적으로 매 세션이 끝나면 대화 내용을 기억하지 못한다. 프로젝트를 다시 열 때마다 "지난번에 어디까지 했더라"를 다시 설명해야 하는 이유다.

`claude-mem`은 이 문제를 해결한다. 세션 중 Claude가 한 결정을 자동으로 캡처하고, 세션이 끝날 때 AI가 압축해서 저장한다. 다음 세션 시작 시 관련 기억을 자동으로 주입해 준다.
<svg xmlns="http://www.w3.org/2000/svg" width="100%" viewBox="0 0 680 220"> <defs> <marker id="arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"> <path d="M2 1L8 5L2 9" fill="none" stroke="#888" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/> </marker> </defs> <rect x="40" y="80" width="110" height="56" rx="8" fill="#F1EFE8" stroke="#888780" stroke-width="0.5"/> <text x="95" y="101" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#2C2C2A" text-anchor="middle" dominant-baseline="central">세션 시작</text> <text x="95" y="119" font-family="system-ui,sans-serif" font-size="11" fill="#5F5E5A" text-anchor="middle" dominant-baseline="central">기억 자동 주입</text> <line x1="150" y1="108" x2="198" y2="108" stroke="#888" stroke-width="1" marker-end="url(#arrow)"/> <rect x="200" y="80" width="130" height="56" rx="8" fill="#EEEDFE" stroke="#534AB7" stroke-width="0.5"/> <text x="265" y="101" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#26215C" text-anchor="middle" dominant-baseline="central">작업 진행</text> <text x="265" y="119" font-family="system-ui,sans-serif" font-size="11" fill="#534AB7" text-anchor="middle" dominant-baseline="central">결정 자동 캡처</text> <line x1="330" y1="108" x2="378" y2="108" stroke="#888" stroke-width="1" marker-end="url(#arrow)"/> <rect x="380" y="80" width="130" height="56" rx="8" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/> <text x="445" y="101" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#04342C" text-anchor="middle" dominant-baseline="central">세션 종료</text> <text x="445" y="119" font-family="system-ui,sans-serif" font-size="11" fill="#0F6E56" text-anchor="middle" dominant-baseline="central">AI 압축 저장</text> <line x1="510" y1="108" x2="558" y2="108" stroke="#888" stroke-width="1" marker-end="url(#arrow)"/> <rect x="560" y="80" width="82" height="56" rx="8" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/> <text x="601" y="101" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#412402" text-anchor="middle" dominant-baseline="central">메모리</text> <text x="601" y="119" font-family="system-ui,sans-serif" font-size="11" fill="#854F0B" text-anchor="middle" dominant-baseline="central">파일 저장</text> <path d="M601 136 Q601 180 95 180 L95 136" fill="none" stroke="#aaa" stroke-width="0.5" stroke-dasharray="4 3" marker-end="url(#arrow)"/> <text x="340" y="174" font-family="system-ui,sans-serif" font-size="11" fill="#888" text-anchor="middle">다음 세션에 자동 재사용</text> </svg>

효과:
- 매 세션 토큰 소비 대폭 감소
- 컨텍스트 제한에 덜 부딪힘
- 지난 결정들을 다음 세션에 이어서 활용

## 사용 방법

Claude Code에서 아래 코드를 각각 입력하면 된다.

```shell
/plugin marketplace add thedotmack/claude-mem

/plugin install claude-mem
```

https://github.com/thedotmack/claude-mem