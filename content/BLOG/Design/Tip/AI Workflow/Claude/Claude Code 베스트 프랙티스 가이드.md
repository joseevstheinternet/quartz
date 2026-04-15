
공식 문서가 아니라 실제로 Claude Code를 쓰면서 커뮤니티가 직접 삽질하며 쌓은 실전 가이드 저장소. Claude Code 창시자인 Boris Cherny도 인용한 바 있다.

저장소를 클론해서 예제를 직접 실행해 보는 게 가장 빠른 학습 방법이다. `/weather-orchestrator` 커맨드를 실행해보면 Command → Agent → Skill 패턴이 어떻게 돌아가는지 바로 이해된다.

https://github.com/shanraisshan/claude-code-best-practice

---

## 핵심 아키텍처: Command → Agent → Skill

Claude Code의 구성 요소들이 어떤 역할을 하는지, 그리고 어떻게 연결되는지를 이해하는 것이 이 저장소의 핵심이다.

<svg xmlns="http://www.w3.org/2000/svg" width="100%" viewBox="0 0 680 260"> <defs> <marker id="a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"> <path d="M2 1L8 5L2 9" fill="none" stroke="#888" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/> </marker> </defs> <rect x="40" y="30" width="160" height="64" rx="8" fill="#EEEDFE" stroke="#534AB7" stroke-width="0.5"/> <text x="120" y="53" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#26215C" text-anchor="middle" dominant-baseline="central">Command</text> <text x="120" y="71" font-family="system-ui,sans-serif" font-size="10" fill="#534AB7" text-anchor="middle" dominant-baseline="central">사용자가 직접 호출하는 진입점</text> <line x1="200" y1="62" x2="238" y2="62" stroke="#888" stroke-width="1" marker-end="url(#a)"/> <rect x="240" y="30" width="160" height="64" rx="8" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/> <text x="320" y="53" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#04342C" text-anchor="middle" dominant-baseline="central">Agent</text> <text x="320" y="71" font-family="system-ui,sans-serif" font-size="10" fill="#0F6E56" text-anchor="middle" dominant-baseline="central">독립 컨텍스트에서 자율 실행</text> <line x1="400" y1="62" x2="438" y2="62" stroke="#888" stroke-width="1" marker-end="url(#a)"/> <rect x="440" y="30" width="200" height="64" rx="8" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/> <text x="540" y="53" font-family="system-ui,sans-serif" font-size="13" font-weight="500" fill="#412402" text-anchor="middle" dominant-baseline="central">Skill</text> <text x="540" y="71" font-family="system-ui,sans-serif" font-size="10" fill="#854F0B" text-anchor="middle" dominant-baseline="central">컨텍스트에 주입되는 지식 단위</text> <rect x="40" y="130" width="600" height="100" rx="8" fill="#F8F8F8" stroke="#ddd" stroke-width="0.5"/> <text x="340" y="155" font-family="system-ui,sans-serif" font-size="11" fill="#555" text-anchor="middle">모든 워크플로우의 공통 패턴</text> <rect x="68" y="168" width="96" height="32" rx="6" fill="#F1EFE8" stroke="#888780" stroke-width="0.5"/> <text x="116" y="184" font-family="system-ui,sans-serif" font-size="11" fill="#444" text-anchor="middle" dominant-baseline="central">Research</text> <line x1="164" y1="184" x2="176" y2="184" stroke="#aaa" stroke-width="1" marker-end="url(#a)"/> <rect x="178" y="168" width="80" height="32" rx="6" fill="#F1EFE8" stroke="#888780" stroke-width="0.5"/> <text x="218" y="184" font-family="system-ui,sans-serif" font-size="11" fill="#444" text-anchor="middle" dominant-baseline="central">Plan</text> <line x1="258" y1="184" x2="270" y2="184" stroke="#aaa" stroke-width="1" marker-end="url(#a)"/> <rect x="272" y="168" width="88" height="32" rx="6" fill="#F1EFE8" stroke="#888780" stroke-width="0.5"/> <text x="316" y="184" font-family="system-ui,sans-serif" font-size="11" fill="#444" text-anchor="middle" dominant-baseline="central">Execute</text> <line x1="360" y1="184" x2="372" y2="184" stroke="#aaa" stroke-width="1" marker-end="url(#a)"/> <rect x="374" y="168" width="84" height="32" rx="6" fill="#F1EFE8" stroke="#888780" stroke-width="0.5"/> <text x="416" y="184" font-family="system-ui,sans-serif" font-size="11" fill="#444" text-anchor="middle" dominant-baseline="central">Review</text> <line x1="458" y1="184" x2="470" y2="184" stroke="#aaa" stroke-width="1" marker-end="url(#a)"/> <rect x="472" y="168" width="80" height="32" rx="6" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/> <text x="512" y="184" font-family="system-ui,sans-serif" font-size="11" fill="#04342C" text-anchor="middle" dominant-baseline="central">Ship</text> </svg>

**구성 요소 역할 정리**

| 요소      | 역할                  | 특징                               |
| ------- | ------------------- | -------------------------------- |
| Command | 사용자가 직접 호출하는 진입점    | `/명령어` 형태, 워크플로우 시작점             |
| Agent   | 독립 컨텍스트에서 자율 실행     | 고유한 툴, 권한, 메모리, 모델 설정 가능         |
| Skill   | 컨텍스트에 주입되는 지식 단위    | 자동 발견, 컨텍스트 포킹, 점진적 공개           |
| Hook    | 에이전트 루프 밖에서 이벤트에 반응 | PreToolUse, PostToolUse, Stop 등  |
| Rules   | 경로 기반 자동 로딩 지침      | `.claude/rules/*.md`, glob 패턴 지원 |

---

## CLAUDE.md 작성 원칙

CLAUDE.md는 세션 시작 시 자동으로 로딩되어 컨텍스트에 주입된다. 길면 길수록 지시 사항이 무시되기 시작한다.

- 150줄 이내로 유지
- 세부 내용은 `@path/to/file` import로 분리
- 도메인 지식은 Skills로, 경로별 지침은 Rules로 이동
- 서로 모순되는 지시 사항 금지 (Claude가 임의로 조율을 시도함)

```markdown
# 좋은 구조 예시
## 프로젝트 개요
@README.md 참고

## 코딩 규칙
@.claude/rules/coding-standards.md
```

---

## 컨텍스트 관리

컨텍스트 창이 가득 찰수록 성능이 저하된다. 이 저장소의 팁 대부분이 결국 컨텍스트를 얼마나 효율적으로 쓰느냐에 대한 얘기다.

- 컨텍스트 50% 도달 시 수동 `/compact` 실행
- 복잡한 작업은 Plan Mode 먼저 → Execute 순서로
- 서브태스크는 컨텍스트 50% 이내에 완료할 수 있는 크기로 쪼개기
- 문제 진단은 `/doctor` 활용
- 장시간 터미널 명령은 백그라운드 태스크로 실행

> [!tip] 
> context 사용량 실시간 확인 [status line](https://github.com/shanraisshan/claude-code-status-line) 플러그인을 설치하면 컨텍스트 사용량을 터미널에서 바로 볼 수 있다

---

## Subagent 사용 시 주의

Subagent는 다른 subagent를 bash 명령어로 호출할 수 없다. 반드시 `Agent()` 툴을 사용해야 한다.

```python
# 잘못된 방법
bash("run subagent-name")

# 올바른 방법
Agent(subagent_type="agent-name", description="...", prompt="...")
```

Subagent 정의 시 툴 사용 방식을 명확하게 써야 한다. "launch" 같은 모호한 동사는 bash 명령으로 오해할 수 있다.

---

## 저장소 활용 방법

1. README를 강의처럼 처음부터 읽기. Commands, Agents, Skills, Hooks가 뭔지 파악한 뒤 쓰기 시작
2. 예제 직접 실행: `/weather-orchestrator`를 실행하면 Command → Agent → Skill 흐름이 눈에 바로 들어온다
3. 자기 프로젝트에 적용: Claude에게 이 저장소를 레퍼런스로 주고 "내 프로젝트에 어떤 베스트 프랙티스를 추가하면 좋을지 제안해줘"라고 물어보면 된다