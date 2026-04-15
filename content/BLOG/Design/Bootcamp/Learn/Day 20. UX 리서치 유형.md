---
date: 2026-03-26
---
DAY 19까지 UI를 배웠다면, DAY 20부터는 UX를 배울 차례다. UI가 "어떻게 보이게 만들 것인가"의 문제라면, UX는 "사용자가 어떤 경험을 하는가"의 문제다. 그리고 좋은 UX를 만들기 위한 첫 번째 단계가 바로 UX 리서치다.

---

### UX라는 단어의 시작

UX라는 용어를 처음 대중에 알린 사람은 도널드 노먼이다. 그가 자신의 직함을 "User Experience Architect"라고 쓰기 시작하면서 UX라는 개념이 널리 퍼지게 되었다. DAY 6에서 디자인 심리학을 배울 때 나왔던 그 사람이다.
[[Day 06. 디자인 심리학 6가지 법칙]]

---

### UX 리서치란

UX 리서치는 사용자의 행동, 요구, 동기를 조사해서 제품과 서비스를 개선하는 과정이다. 인터뷰, 설문조사, 사용성 평가 같은 방법으로 사람들이 제품과 어떻게 상호작용하는지 이해하고, 디자인이 실제 사용자의 필요를 충족하는지 확인하는 데 쓰인다.

리서치가 필요한 이유는 세 가지다. 사용자 중심의 디자인을 만들어 만족도와 충성도를 높이는 것, 개발 초기 단계에서 실수를 줄이는 것, 감에 의존하지 않고 데이터로 의사결정하는 것.

---

### UX 리서치의 네 가지 유형

리서치 방법은 크게 네 가지로 나뉜다.

<svg width="100%" viewBox="0 0 640 260" xmlns="http://www.w3.org/2000/svg">
  <!-- 정성적 -->
  <rect x="20" y="15" width="290" height="105" rx="8" fill="#EEEDFE" stroke="#7F77DD" stroke-width="1"/>
  <text x="36" y="44" font-size="12" font-weight="600" fill="#3C3489">정성적 리서치 (Qualitative)</text>
  <text x="36" y="64" font-size="11" fill="#534AB7">사용자의 숨겨진 행동과 태도를</text>
  <text x="36" y="80" font-size="11" fill="#534AB7">심층적으로 이해하는 방법</text>
  <text x="36" y="100" font-size="10" fill="#7F77DD">심층 인터뷰 · 포커스 그룹 · 관찰</text>
  <text x="36" y="114" font-size="10" fill="#888780">→ "왜 그렇게 느끼는가"</text>

  <!-- 정량적 -->
  <rect x="330" y="15" width="290" height="105" rx="8" fill="#E6F1FB" stroke="#378ADD" stroke-width="1"/>
  <text x="346" y="44" font-size="12" font-weight="600" fill="#0C447C">정량적 리서치 (Quantitative)</text>
  <text x="346" y="64" font-size="11" fill="#185FA5">사용자 행동의 패턴과 추세를</text>
  <text x="346" y="80" font-size="11" fill="#185FA5">수치로 분석하는 방법</text>
  <text x="346" y="100" font-size="10" fill="#378ADD">설문조사 · 웹 분석 · A/B 테스트</text>
  <text x="346" y="114" font-size="10" fill="#888780">→ "얼마나 많은 사람이 그러는가"</text>

  <!-- 행동적 -->
  <rect x="20" y="140" width="290" height="105" rx="8" fill="#EAF3DE" stroke="#639922" stroke-width="1"/>
  <text x="36" y="169" font-size="12" font-weight="600" fill="#27500A">행동적 리서치 (Behavioral)</text>
  <text x="36" y="189" font-size="11" fill="#3B6D11">사용자의 실제 행동을 관찰해</text>
  <text x="36" y="205" font-size="11" fill="#3B6D11">데이터를 수집하는 방법</text>
  <text x="36" y="225" font-size="10" fill="#639922">사용성 테스트 · 현장 관찰</text>
  <text x="36" y="239" font-size="10" fill="#888780">→ "실제로 어떻게 행동하는가"</text>

  <!-- 태도적 -->
  <rect x="330" y="140" width="290" height="105" rx="8" fill="#FAEEDA" stroke="#BA7517" stroke-width="1"/>
  <text x="346" y="169" font-size="12" font-weight="600" fill="#412402">태도적 리서치 (Attitudinal)</text>
  <text x="346" y="189" font-size="11" fill="#633806">사용자의 생각이나 느낌을</text>
  <text x="346" y="205" font-size="11" fill="#633806">파악하는 방법</text>
  <text x="346" y="225" font-size="10" fill="#BA7517">설문조사 · 인터뷰</text>
  <text x="346" y="239" font-size="10" fill="#888780">→ "어떻게 생각하고 느끼는가"</text>
</svg>
<svg width="100%" viewBox="0 0 640 130" xmlns="http://www.w3.org/2000/svg"> <defs> <marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"> <path d="M2 1L8 5L2 9" fill="none" stroke="#888780" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/> </marker> </defs> <!-- 축 --> <line x1="320" y1="15" x2="320" y2="115" stroke="#D3D1C7" stroke-width="1" stroke-dasharray="4 3"/> <line x1="60" y1="65" x2="580" y2="65" stroke="#D3D1C7" stroke-width="1" stroke-dasharray="4 3"/> <text x="320" y="12" text-anchor="middle" font-size="9" fill="#888780">태도적</text> <text x="320" y="125" text-anchor="middle" font-size="9" fill="#888780">행동적</text> <text x="36" y="68" text-anchor="middle" font-size="9" fill="#888780">정성적</text> <text x="604" y="68" text-anchor="middle" font-size="9" fill="#888780">정량적</text> <!-- 4분면 레이블 -->

<text x="170" y="42" text-anchor="middle" font-size="10" font-weight="600" fill="`#3C3489`">인터뷰</text> <text x="170" y="56" text-anchor="middle" font-size="9" fill="`#534AB7`">포커스 그룹</text>

<text x="470" y="42" text-anchor="middle" font-size="10" font-weight="600" fill="`#0C447C`">설문조사</text> <text x="470" y="56" text-anchor="middle" font-size="9" fill="`#185FA5`">A/B 테스트</text>

<text x="170" y="90" text-anchor="middle" font-size="10" font-weight="600" fill="`#27500A`">현장 관찰</text> <text x="170" y="104" text-anchor="middle" font-size="9" fill="`#3B6D11`">사용성 테스트</text>

<text x="470" y="90" text-anchor="middle" font-size="10" font-weight="600" fill="`#412402`">웹 분석</text> <text x="470" y="104" text-anchor="middle" font-size="9" fill="`#633806`">클릭 히트맵</text> </svg>

---

**정성적 리서치**: 숨겨진 이유를 파는 방법

"왜 그렇게 느끼는가"를 깊이 파고드는 게 목적이다.

<svg width="100%" viewBox="0 0 640 190" xmlns="http://www.w3.org/2000/svg"> <rect x="20" y="10" width="600" height="170" rx="8" fill="#EEEDFE" stroke="#7F77DD" stroke-width="1"/> <!-- 심층 인터뷰 --> <rect x="40" y="30" width="170" height="130" rx="6" fill="#fff" stroke="#AFA9EC" stroke-width="0.8"/> <text x="125" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#3C3489">심층 인터뷰</text> <text x="125" y="74" text-anchor="middle" font-size="10" fill="#534AB7">1:1로 깊이 대화</text> <text x="125" y="92" text-anchor="middle" font-size="10" fill="#534AB7">60~90분 진행</text> <text x="55" y="115" font-size="9" fill="#7F77DD">예: "배달 앱을 쓸 때</text> <text x="55" y="129" font-size="9" fill="#7F77DD">가장 불편한 점이</text> <text x="55" y="143" font-size="9" fill="#7F77DD">뭔가요?"</text> <!-- 포커스 그룹 --> <rect x="230" y="30" width="170" height="130" rx="6" fill="#fff" stroke="#AFA9EC" stroke-width="0.8"/> <text x="315" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#3C3489">포커스 그룹</text> <text x="315" y="74" text-anchor="middle" font-size="10" fill="#534AB7">5~8명이 함께 토론</text> <text x="315" y="92" text-anchor="middle" font-size="10" fill="#534AB7">서로의 의견에 반응</text> <text x="245" y="115" font-size="9" fill="#7F77DD">예: 새 앱 기능에 대해</text> <text x="245" y="129" font-size="9" fill="#7F77DD">여러 사용자가 함께</text> <text x="245" y="143" font-size="9" fill="#7F77DD">의견을 나누는 자리</text> <!-- 관찰 --> <rect x="420" y="30" width="170" height="130" rx="6" fill="#fff" stroke="#AFA9EC" stroke-width="0.8"/> <text x="505" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#3C3489">관찰 (섀도잉)</text> <text x="505" y="74" text-anchor="middle" font-size="10" fill="#534AB7">사용자 옆에서</text> <text x="505" y="92" text-anchor="middle" font-size="10" fill="#534AB7">조용히 지켜보기</text> <text x="435" y="115" font-size="9" fill="#7F77DD">예: 사용자가 앱을</text> <text x="435" y="129" font-size="9" fill="#7F77DD">실제로 쓰는 모습을</text> <text x="435" y="143" font-size="9" fill="#7F77DD">그대로 관찰</text> </svg>

---

**정량적 리서치**: 얼마나 많은지를 세는 방법

숫자로 패턴을 찾는 리서치다. "몇 명이, 얼마나 자주, 어디서 막히는가"를 파악하는 게 목적이다.

<svg width="100%" viewBox="0 0 640 190" xmlns="http://www.w3.org/2000/svg"> <rect x="20" y="10" width="600" height="170" rx="8" fill="#E6F1FB" stroke="#378ADD" stroke-width="1"/> <!-- 설문조사 --> <rect x="40" y="30" width="170" height="130" rx="6" fill="#fff" stroke="#85B7EB" stroke-width="0.8"/> <text x="125" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#0C447C">설문조사</text> <text x="125" y="74" text-anchor="middle" font-size="10" fill="#185FA5">많은 사람에게</text> <text x="125" y="90" text-anchor="middle" font-size="10" fill="#185FA5">같은 질문을 던짐</text> <text x="55" y="113" font-size="9" fill="#378ADD">예: "이 기능에 만족하십니까?</text> <text x="55" y="127" font-size="9" fill="#378ADD">1~5점으로 답해 주세요"</text> <text x="55" y="141" font-size="9" fill="#888780">→ 수백 명의 데이터를</text> <text x="55" y="153" font-size="9" fill="#888780">한꺼번에 수집</text> <!-- 웹 분석 --> <rect x="230" y="30" width="170" height="130" rx="6" fill="#fff" stroke="#85B7EB" stroke-width="0.8"/> <text x="315" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#0C447C">웹/앱 분석</text> <text x="315" y="74" text-anchor="middle" font-size="10" fill="#185FA5">실제 사용 데이터를</text> <text x="315" y="90" text-anchor="middle" font-size="10" fill="#185FA5">자동으로 수집</text> <text x="245" y="113" font-size="9" fill="#378ADD">예: 이 화면에서 몇 %가</text> <text x="245" y="127" font-size="9" fill="#378ADD">이탈하는지, 어떤 버튼을</text> <text x="245" y="141" font-size="9" fill="#888780">가장 많이 누르는지</text> <text x="245" y="153" font-size="9" fill="#888780">GA, Amplitude 등</text> <!-- A/B 테스트 --> <rect x="420" y="30" width="170" height="130" rx="6" fill="#fff" stroke="#85B7EB" stroke-width="0.8"/> <text x="505" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#0C447C">A/B 테스트</text> <text x="505" y="74" text-anchor="middle" font-size="10" fill="#185FA5">두 가지 버전을 동시에</text> <text x="505" y="90" text-anchor="middle" font-size="10" fill="#185FA5">사용자에게 보여줌</text> <text x="435" y="113" font-size="9" fill="#378ADD">예: 버튼 색이 파란색일 때</text> <text x="435" y="127" font-size="9" fill="#378ADD">vs 초록색일 때</text> <text x="435" y="141" font-size="9" fill="#888780">→ 클릭률이 더 높은</text> <text x="435" y="153" font-size="9" fill="#888780">버전을 채택</text> </svg>

---

**행동적 리서치**: 말이 아니라 행동을 보는 방법

사람들은 "불편하지 않아요"라고 말하면서도 실제로는 헤매는 경우가 많다. 행동적 리서치는 말이 아니라 실제 행동을 데이터로 수집한다.

<svg width="100%" viewBox="0 0 640 190" xmlns="http://www.w3.org/2000/svg"> <rect x="20" y="10" width="600" height="170" rx="8" fill="#EAF3DE" stroke="#639922" stroke-width="1"/> <!-- 사용성 테스트 --> <rect x="40" y="30" width="265" height="130" rx="6" fill="#fff" stroke="#94C95A" stroke-width="0.8"/> <text x="172" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#27500A">사용성 테스트 (UT)</text> <text x="172" y="74" text-anchor="middle" font-size="10" fill="#3B6D11">사용자에게 특정 과제를 주고</text> <text x="172" y="90" text-anchor="middle" font-size="10" fill="#3B6D11">수행하는 과정을 관찰</text> <text x="55" y="113" font-size="9" fill="#639922">예: "장바구니에 상품을 담고</text> <text x="55" y="127" font-size="9" fill="#639922">결제까지 해보세요"</text> <text x="55" y="141" font-size="9" fill="#888780">→ 어디서 멈추는지, 어디서</text> <text x="55" y="153" font-size="9" fill="#888780">헷갈려 하는지 직접 확인</text> <!-- 현장 관찰 --> <rect x="325" y="30" width="275" height="130" rx="6" fill="#fff" stroke="#94C95A" stroke-width="0.8"/> <text x="462" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#27500A">현장 관찰 (Contextual)</text> <text x="462" y="74" text-anchor="middle" font-size="10" fill="#3B6D11">사용자의 실제 환경에서</text> <text x="462" y="90" text-anchor="middle" font-size="10" fill="#3B6D11">자연스러운 행동을 관찰</text> <text x="340" y="113" font-size="9" fill="#639922">예: 카페에서 실제로 앱을</text> <text x="340" y="127" font-size="9" fill="#639922">쓰는 모습을 옆에서 관찰</text> <text x="340" y="141" font-size="9" fill="#888780">→ 실험실이 아닌 실제</text> <text x="340" y="153" font-size="9" fill="#888780">맥락에서의 행동 파악</text> </svg>

---

**태도적 리서치** — 생각과 감정을 파악하는 방법

실제 행동과 다를 수 있지만, 사용자가 무엇을 원하고 어떻게 느끼는지 파악하는 데 필요하다.

<svg width="100%" viewBox="0 0 640 190" xmlns="http://www.w3.org/2000/svg"> <rect x="20" y="10" width="600" height="170" rx="8" fill="#FAEEDA" stroke="#BA7517" stroke-width="1"/> <!-- 설문조사 --> <rect x="40" y="30" width="265" height="130" rx="6" fill="#fff" stroke="#EFB04A" stroke-width="0.8"/> <text x="172" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#412402">설문조사 (태도 측정)</text> <text x="172" y="74" text-anchor="middle" font-size="10" fill="#633806">만족도·선호도·감정을</text> <text x="172" y="90" text-anchor="middle" font-size="10" fill="#633806">수치로 물어보는 방법</text> <text x="55" y="113" font-size="9" fill="#BA7517">예: NPS 설문</text> <text x="55" y="127" font-size="9" fill="#BA7517">"이 앱을 친구에게 추천하겠습니까?</text> <text x="55" y="141" font-size="9" fill="#BA7517">0~10점으로 답해 주세요"</text> <text x="55" y="155" font-size="9" fill="#888780">→ 만족도를 수치로 추적</text> <!-- 인터뷰 --> <rect x="325" y="30" width="275" height="130" rx="6" fill="#fff" stroke="#EFB04A" stroke-width="0.8"/> <text x="462" y="54" text-anchor="middle" font-size="11" font-weight="600" fill="#412402">인터뷰 (태도 파악)</text> <text x="462" y="74" text-anchor="middle" font-size="10" fill="#633806">사용자의 감정과 생각을</text> <text x="462" y="90" text-anchor="middle" font-size="10" fill="#633806">직접 말로 들어보는 방법</text> <text x="340" y="113" font-size="9" fill="#BA7517">예: "이 디자인을 봤을 때</text> <text x="340" y="127" font-size="9" fill="#BA7517">어떤 느낌이 드셨어요?"</text> <text x="340" y="141" font-size="9" fill="#888780">→ 숫자로 잡히지 않는</text> <text x="340" y="155" font-size="9" fill="#888780">감정과 인상을 파악</text> </svg>

---

### 데스크 리서치

데스크 리서치는 직접 사용자를 만나지 않고, 이미 존재하는 자료를 수집해서 인사이트를 얻는 방법이다. 문헌 조사, 통계 데이터 분석, 시장 보고서 검토 같은 것들이 포함된다.
시간과 비용이 적게 들고 광범위한 정보를 얻을 수 있어서 리서치 초기 단계에서 방향을 잡을 때 특히 유용하다.

리서치 목표를 설정 → 신뢰할 수 있는 출처에서 데이터를 수집 → 수집한 데이터를 분류해 인사이트 도출 → 그 결과를 디자인과 기획에 반영

자주 쓰이는 데스크 리서치 출처:

| 출처                                                                        | 용도              |
| ------------------------------------------------------------------------- | --------------- |
| [KOSIS 국가통계포털](https://kosis.kr/index/index.do)                           | 국내 통계 데이터       |
| [네이버 데이터랩](https://datalab.naver.com/)                                    | 검색 트렌드, 쇼핑 인사이트 |
| [구글 트렌드](https://trends.google.com/trends/)                               | 글로벌 검색 트렌드      |
| [오픈서베이](https://opensurvey.io/ko)                                         | 소비자 리서치 보고서     |
| [KDI](https://www.kdi.re.kr/)                                             | 경제 연구 자료        |
| [The VC](https://thevc.kr/)                                               | 스타트업 투자 데이터     |
| [한국IR협의회](https://kair.kr/) / [한국금융연구원](https://www.kif.re.kr/kif4/main/) | 산업·금융 분석 자료     |
| [네이버 증권](https://stock.naver.com)                                         | 기업 및 시장 데이터     |

---

### 문제 정의

리서치에서 가장 중요한 것은 올바른 문제를 정의하는 것이다. 잘못된 문제를 풀면 아무리 좋은 솔루션을 만들어도 소용이 없다.

문제 정의를 위한 대표적인 세 가지 방법이 있다.

**사용자 페르소나**: 주요 사용자 그룹의 특징과 요구를 구체적인 인물로 만들어 파악하는 방법

**사용자 여정 지도**(User Journey): 사용자가 서비스를 이용하는 전체 과정을 시각화해서 어느 지점에서 불편함이 생기는지 찾아내는 방법

**5 Whys 기법**: "왜"를 다섯 번 반복해서 문제의 근본 원인을 찾아내는 방법이다. 예를 들면 이렇다.

<svg width="100%" viewBox="0 0 640 230" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M2 1L8 5L2 9" fill="none" stroke="#888780" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
    </marker>
  </defs>

  <rect x="20" y="10" width="600" height="34" rx="6" fill="#FAECE7" stroke="#D85A30" stroke-width="1"/>
  <text x="36" y="32" font-size="11" font-weight="600" fill="#4A1B0C">문제: 사용자들이 앱을 설치하고 3일 안에 삭제한다</text>
  <line x1="320" y1="44" x2="320" y2="58" stroke="#B4B2A9" stroke-width="1" marker-end="url(#arr)"/>

  <rect x="20" y="58" width="600" height="28" rx="6" fill="#FAEEDA" stroke="#BA7517" stroke-width="0.8"/>
  <text x="36" y="77" font-size="10" fill="#412402">왜? → 앱이 복잡하고 뭘 해야 할지 모르겠다</text>
  <line x1="320" y1="86" x2="320" y2="100" stroke="#B4B2A9" stroke-width="1" marker-end="url(#arr)"/>

  <rect x="20" y="100" width="600" height="28" rx="6" fill="#FAEEDA" stroke="#BA7517" stroke-width="0.8"/>
  <text x="36" y="119" font-size="10" fill="#412402">왜? → 온보딩 화면이 없어서 기능 설명을 못 받았다</text>
  <line x1="320" y1="128" x2="320" y2="142" stroke="#B4B2A9" stroke-width="1" marker-end="url(#arr)"/>

  <rect x="20" y="142" width="600" height="28" rx="6" fill="#FAEEDA" stroke="#BA7517" stroke-width="0.8"/>
  <text x="36" y="161" font-size="10" fill="#412402">왜? → 기획 단계에서 첫 사용자 경험을 고려하지 않았다</text>
  <line x1="320" y1="170" x2="320" y2="184" stroke="#B4B2A9" stroke-width="1" marker-end="url(#arr)"/>

  <rect x="20" y="184" width="600" height="28" rx="6" fill="#EAF3DE" stroke="#639922" stroke-width="1"/>
  <text x="36" y="203" font-size="10" font-weight="600" fill="#27500A">근본 원인: 사용자 관점이 아니라 기능 중심으로 설계했다</text>
</svg>

---

### Double Diamond Process

문제 정의와 솔루션 도출을 구조적으로 접근하는 방법론이다. 두 개의 다이아몬드 모양으로 이루어져 있고, 각각 발산과 수렴을 반복한다.

<svg width="100%" viewBox="0 0 640 130" xmlns="http://www.w3.org/2000/svg">
  <!-- 첫 번째 다이아몬드 -->
  <polygon points="20,65 160,20 300,65 160,110" fill="#E6F1FB" stroke="#378ADD" stroke-width="1"/>
  <text x="160" y="60" text-anchor="middle" font-size="11" font-weight="600" fill="#0C447C">Discover</text>
  <text x="160" y="76" text-anchor="middle" font-size="10" fill="#185FA5">문제 발견</text>

  <!-- 두 번째 다이아몬드 -->
  <polygon points="300,65 440,20 580,65 440,110" fill="#EAF3DE" stroke="#639922" stroke-width="1"/>
  <text x="440" y="60" text-anchor="middle" font-size="11" font-weight="600" fill="#27500A">Develop</text>
  <text x="440" y="76" text-anchor="middle" font-size="10" fill="#3B6D11">솔루션 개발</text>

  <!-- 레이블 -->
  <text x="90" y="18" text-anchor="middle" font-size="9" fill="#888780">발산</text>
  <text x="230" y="18" text-anchor="middle" font-size="9" fill="#888780">수렴</text>
  <text x="370" y="18" text-anchor="middle" font-size="9" fill="#888780">발산</text>
  <text x="510" y="18" text-anchor="middle" font-size="9" fill="#888780">수렴</text>

  <text x="160" y="125" text-anchor="middle" font-size="9" fill="#378ADD">Define (문제 정의)</text>
  <text x="440" y="125" text-anchor="middle" font-size="9" fill="#639922">Deliver (전달)</text>
</svg>

첫 번째 다이아몬드에서는 리서치로 문제를 넓게 탐색하고(Discover), 그중 핵심 문제를 좁혀 정의한다(Define). 두 번째 다이아몬드에서는 다양한 솔루션을 발산하고(Develop), 최선의 것을 골라 전달한다(Deliver).

---

> [!tip]
> 좋은 솔루션보다 올바른 문제 정의가 먼저다. 잘못된 문제를 풀면 아무리 잘 만들어도 사용자에게 닿지 않는다