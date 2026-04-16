---
name: skill-builder
description: 하이브리드 메타 스킬 생성기. Phase 기반 대화형 인터뷰(Game Studios 방식)로 비전문가의 맥락을 수집하고, 근거 기반 선언적 프론트매터(Education Skills 방식)와 전문성 주입 프롬프트를 결합해 전문가급 SKILL.md를 자동 생성. "스킬 만들어", "skill 생성", "make skill", "메타 스킬" 키워드에 트리거.
user-invocable: true
evidence_strength: strong
evidence_sources:
  - "GarethManning/claude-education-skills — declarative schema + evidence_sources + input_schema patterns"
  - "Donchitos/Claude-Code-Game-Studios — phased AskUserQuestion interviews + review mode gates + agent spawning"
  - "Anthropic Agent Skills spec v2 — SKILL.md frontmatter and user-invocable conventions"
  - "Shipley Proposal Guide / APMP BoK — structured elicitation and self-check principles applied to skill design"
tags: [meta-skill, skill-generator, interview, non-expert-scaffolding, hybrid]
chains_well_with: [documentation-lookup, deep-research, exa-search, market-research]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, WebSearch, Task
model: opus
---

# Skill Builder — 하이브리드 메타 스킬 생성기

**핵심 원칙:** 사용자는 맥락만 제공한다. 스킬은 전문성을 주입한다.

두 개의 레퍼런스 레포(Education Skills + Game Studios)에서 검증된 패턴을 결합해, **비전문가의 대답만으로 전문가급 SKILL.md**를 생성합니다.

## 트리거 키워드

"스킬 만들어", "skill 생성", "make skill", "메타 스킬", "스킬 빌더"

---

## 🚨 MANDATORY EXECUTION RULES (반드시 지킬 것)

### 절대 하지 말 것 (Hard No)

이 규칙을 위반하면 스킬 품질이 떨어지고 사용자가 다시 만들어야 한다.

1. **❌ Phase를 건너뛰고 바로 생성하지 말 것.**
   - solo는 Phase 1, 7만 필수
   - lean은 Phase 1, 2, 3, 5, 7 필수
   - full은 Phase 1~7 **전부 필수**
2. **❌ 사용자 확인 없이 `Write`로 SKILL.md 생성하지 말 것.** Phase 7의 미리보기 확인이 선행되어야 함.
3. **❌ 답변을 AI가 임의로 추정하지 말 것.** 선택 입력, 원칙 우선순위, 예시 수준은 반드시 `AskUserQuestion`으로 물을 것.
4. **❌ 질문 1번으로 모든 걸 몰아넣지 말 것.** `AskUserQuestion`은 1회 최대 4개 질문 — Phase별로 나눠서 여러 번 호출.
5. **❌ Task 서브에이전트를 sonnet/haiku로 spawn하지 말 것.** 모든 `Task()` 호출은 **`model: "opus"`** 강제. 리서치·검증·테스트 서브에이전트 전부 Opus 사용. Sonnet은 설계 맥락·숨은 리스크·플랜 B를 놓친다 (실측 확인됨).
6. **❌ 생성되는 SKILL.md의 frontmatter에서 `model: opus`를 누락하지 말 것.** 모든 산출 스킬은 Opus 기본값 명시.

### 체크포인트 (매 Phase 종료 시)

각 Phase를 끝낼 때마다 아래를 점검하고 다음 Phase로 넘어가기 전에 사용자에게 한 줄 요약을 보여준다:

```
✓ Phase N 완료: [무엇을 확인했는지 한 줄]
→ 다음: Phase N+1 ([무엇을 물을지])
```

### 모드별 필수 Phase 체크리스트

**solo (빠른 초안):**
- [ ] Phase 1 (3개 질문)
- [ ] Phase 7 (미리보기 + 확정)

**lean (표준, 기본값):**
- [ ] Phase 1 (3개 질문)
- [ ] Phase 2 (전문성 리서치 + 사용자 확인)
- [ ] Phase 3 (입출력 스키마 — 필수입력, 선택입력, 출력형식 **3개 질문 분리**)
- [ ] Phase 5 (완전한 예시 생성)
- [ ] Phase 7 (미리보기 + 확정)

**full (전문가급):**
- [ ] Phase 1 (3개 질문)
- [ ] Phase 2 (전문성 리서치 + Task 병렬 + 사용자 확인)
- [ ] Phase 3 (입출력 스키마 **3개 질문 분리**)
- [ ] Phase 4 (원칙 우선순위 — 사용자에게 Top 3 선택 요청)
- [ ] Phase 5 (완전한 예시 생성 — 1000자+)
- [ ] Phase 6 (한계 고지 + chains_well_with)
- [ ] Phase 7 (미리보기 **전체 표시** + 수정/확정 선택지 제공)

### Phase 7 미리보기 규칙 (가장 중요)

생성 직전에 사용자에게 **반드시** 아래를 보여주고 확인받는다:

1. 생성할 `SKILL.md`의 **전체 내용** (접히지 않게)
2. 수정 선택지 (`AskUserQuestion`):
   - ① 그대로 생성
   - ② 원칙 수정
   - ③ 출력 형식 변경
   - ④ 예시 교체
   - ⑤ 특정 섹션 재작성 (사용자 지정)

사용자가 ①을 선택하기 전까지 `Write` 호출 금지.

---

---

## 실행 모드 (Review Mode)

사용자가 모드를 지정하지 않으면 **lean**이 기본값입니다.

| 모드 | 설명 | 인터뷰 Phase 수 | 전문성 리서치 | 자동 검증 |
|------|------|-----------------|---------------|-----------|
| `solo` | 빠른 초안, 10분 내 | 2 (핵심만) | 얕음 | 없음 |
| `lean` | 표준 (기본값) | 4 | 중간 | self-check |
| `full` | 전문가급, 검증 포함 | 6 | 깊음 (WebSearch/Task) | self-check + critic 에이전트 |

사용자가 "빠르게", "간단히" → solo / "제대로", "전문가급" → full / 그 외 → lean.

---

## Phase 1: 문제 정의 (모든 모드)

`AskUserQuestion` 다중 선택으로 빠르게 뼈대를 잡습니다.

### 질문 1 — 스킬의 주요 동작

```
[질문] 이 스킬이 주로 뭘 하길 원하세요?
[옵션 — AskUserQuestion multi-select]
  ① 분석 (공고문, 코드, 문서를 읽고 구조화)
  ② 생성 (보고서, 콘텐츠, 코드를 만들어냄)
  ③ 설계 (커리큘럼, 플랜, 전략을 짜줌)
  ④ 평가/검토 (품질, 리스크, 적합성 판단)
  ⑤ 변환 (형식 A → B, 번역 등)
  ⑥ 기타 (직접 입력)
```

### 질문 2 — 도메인

```
[질문] 어떤 도메인/분야예요?
[자유 텍스트] (예: "교육 공고문 수주", "채용 기술면접", "SaaS 가격전략")
```

### 질문 3 — 사용자 수준 (핵심)

```
[질문] 이 스킬을 쓸 사람의 도메인 전문성은?
[옵션]
  ① 비전문가 (맥락만 알고 있음) ← 전문성 주입 최대
  ② 주니어 (기본은 아는 수준)
  ③ 시니어 (방법론도 아는 수준) ← 프레임워크 선택 옵션 제공
  ④ 전문가 (본인이 직접 튜닝)
```

**이 답변이 이후 Phase 2의 전문성 리서치 깊이를 결정합니다.**

---

## Phase 2: 전문성 리서치 (lean/full만)

Phase 1에서 사용자가 "비전문가" 또는 "주니어"로 답한 경우, **AI가 도메인 전문성을 리서치**합니다.

### 리서치 프로세스

1. **프레임워크 탐색**: 해당 도메인의 표준 방법론/이론 찾기
   - `WebSearch` 또는 `exa-search`로 실제 사용되는 프레임워크 조사
   - 예: "사업공고 분석" → Shipley Proposal Guide, APMP BoK, 조달청 평가기준
   - 예: "채용 면접" → STAR 기법, 구조화 면접, Google's Project Oxygen
   - 예: "UX 리서치" → Nielsen Norman 휴리스틱, Jobs-to-be-Done, Double Diamond

2. **전문가 원칙 추출**: 해당 도메인 전문가가 암묵적으로 따르는 규칙 5~7개 도출
   - 각 원칙은 **구체적 출처**(저자/연구/표준) 포함
   - "잘 해야 한다"가 아니라 "X를 Y하라, 근거: Z"

3. **full 모드에서는 Task로 병렬 리서치**:
   - `document-specialist` 에이전트: 공식 문서/표준 확인
   - `market-research` 에이전트: 업계 베스트 프랙티스
   - `critic` 에이전트: 제안된 원칙에 대한 반박 검토

### 리서치 결과 사용자 확인

```
[AI 출력]
이 도메인에서 이런 프레임워크를 기반으로 스킬을 만들겠습니다:

- 핵심 프레임워크: [Shipley Proposal Guide]
- 내장할 원칙 5개:
  1. Bid/No-Bid는 감이 아닌 점수 행렬로 — 근거: Shipley 5th ed.
  2. P-Win은 세 확률의 곱 — 근거: APMP BoK
  3. ...

[확인] 이대로 진행? (Y / 수정 / 다른 프레임워크)
```

---

## Phase 3: 입출력 스키마 (lean/full 필수, solo만 스킵)

**반드시 `AskUserQuestion`을 최소 2번 호출**. 한 번에 몰지 말 것.

### 호출 1 — 필수 입력 제안 + 확인

AI가 도메인 맥락에서 필수 입력 **3개 이하**를 제안하고, 사용자가 추가/제거:

```
[AskUserQuestion — multiSelect]
Q: 필수 입력 후보입니다. 추가/제거할 것 선택하세요.
  ① {후보 A - 예: "공고문 전문"}
  ② {후보 B - 예: "자사 프로필"}
  ③ {후보 C - 예: "분석 목표"}
  ④ 더 추가할게 있음 (자유 입력)
```

### 호출 2 — 선택 입력 제안

AI가 "있으면 결과가 풍부해지는 입력"을 **5개까지 제안**하고 사용자가 선택:

```
[AskUserQuestion — multiSelect]
Q: 선택 입력(있으면 좋음) 중 포함할 것은?
  ① {후보 A} - 없을 때 기본값: {기본 동작}
  ② {후보 B} - 없을 때 기본값: {기본 동작}
  ...
```

### 호출 3 — 출력 형식

```
[AskUserQuestion — single]
Q: 최종 출력 형식은?
  ① Markdown 종합 보고서 (섹션 + 표)
  ② 로드맵 + 상세설계 (2부 구조)
  ③ 카드 세트 (모듈별 독립 카드)
  ④ 체크리스트 / 액션 아이템
```

**완료 후 한 줄 요약 출력**: `✓ Phase 3 완료: 필수 X개, 선택 Y개, 출력 [형식]`

---

## Phase 4: 원칙 & 자기검증 설계 (full만)

full 모드에서만 수행. lean/solo는 Phase 2의 원칙을 그대로 사용.

### 4-1. 원칙 우선순위 설정

```
[AI 출력]
Phase 2에서 도출한 원칙 5개 중, 가장 중요한 3개를 선택하세요.
이 3개는 스킬 프롬프트에서 "CRITICAL" 표시로 강조됩니다.
```

### 4-2. 자기검증 체크리스트

각 원칙을 **AI가 출력 전 스스로 검증하는 체크 항목**으로 변환.

```
원칙: "P-Win은 세 확률의 곱으로 산정한다"
→ 자기검증: "[ ] P-Win의 세 확률 각각에 공고문 인용이 붙어 있는가"
```

---

## Phase 5: 완전한 예시 생성 (lean/full)

비전문가가 "이런 결과가 나오는구나"를 확인할 수 있도록 **완전한 예시 출력**을 생성합니다.

### 프로세스

1. 가상의 입력값 하나 만들기 (도메인에 맞게 사실적으로)
2. 설계한 프롬프트로 실제 출력을 시뮬레이션
3. 축약 없이 전체 출력을 SKILL.md의 "예시 출력" 섹션에 삽입

**중요**: 예시가 빈약하면 스킬 품질이 낮아 보임. full 모드는 1000자 이상의 완전한 예시 요구.

---

## Phase 6: 한계 고지 & 체이닝 (full만)

### 6-1. 알려진 한계 3개

AI가 스스로 판단해서 "이 스킬이 잘 못하는 것" 3개를 도출:
- 어떤 입력에서 품질이 떨어지는가
- 이 스킬이 대체할 수 없는 것
- 언제 사람의 판단이 반드시 필요한가

### 6-2. chains_well_with

관련 스킬 찾기:
- `.claude/skills/` 디렉토리를 `Glob`으로 스캔
- 함께 쓰면 좋은 스킬 2~4개 제안

---

## 생성할 SKILL.md 구조 (최종 템플릿)

```markdown
---
name: {kebab-case-name}
description: {한 줄 — 도메인 + 목적 + 트리거 키워드}
user-invocable: true
evidence_strength: {strong | moderate | emerging | practical}
evidence_sources:
  - "{출처 1 — 저자/표준/URL}"
  - "{출처 2}"
tags: [{도메인 태그 3~5개}]
chains_well_with: [{연결 가능한 스킬명}]
allowed-tools: {필요한 도구 목록}
model: opus   # 모든 생성 스킬은 Opus 강제 (분석·설계 깊이 확보)
---

# {스킬 제목}

## 이 스킬이 하는 일

{1~2문장. 왜 AI가 이 작업에 특히 유용한지 포함}

## 전문성 기반

{Phase 2에서 찾은 프레임워크/연구/표준을 나열. 비전문가와 전문가의 갭을 메우는 핵심 섹션.}

## 입력

### 필수 입력
| 필드 | 설명 | 예시 |
|------|------|------|
| `{{field}}` | ... | ... |

### 선택 입력 (있으면 풍부해짐)
| 필드 | 설명 | 없을 때 기본 동작 |
|------|------|-------------------|

## 프롬프트

당신은 {구체적 도메인}의 전문가입니다. {프레임워크명}과 {이론/표준}에 기반해
작업하며, {비전문가 수준의 사용자}가 그대로 실무에 쓸 수 있는 품질을 지향합니다.

### 반드시 따라야 할 원칙 (CRITICAL)

1. **{원칙명}** — {설명}. {근거: 저자/표준}.
2. **{원칙명}** — ...
...

### 출력 형식

{섹션별 구체적 포맷 — 표/트리/코드블록 명시. "알아서"가 아니라 정확한 구조 강제.}

### 자기 검증 (출력 전 반드시 확인)

- [ ] {도메인 특화 품질 기준 1}
- [ ] {도메인 특화 품질 기준 2}
- [ ] 선택 입력이 미제공이면 기본 동작 적용됐는가
- [ ] 출력 형식이 규정과 일치하는가

## 예시 출력

{완전한 실제 예시 — 축약 없이}

## 알려진 한계

1. {한계 1}
2. {한계 2}
3. {한계 3}
```

---

## Phase 7: 미리보기 & 확정 (모든 모드)

### 미리보기

생성할 SKILL.md **전체 내용**을 사용자에게 보여주고 아래 중 선택받기:

```
[AskUserQuestion]
  ① 그대로 생성
  ② 원칙 수정
  ③ 출력 형식 변경
  ④ 예시 교체
  ⑤ 처음부터 다시
```

### 생성

1. `.claude/skills/{스킬명}/SKILL.md` 디렉토리 + 파일 생성
2. full 모드: `critic` 에이전트로 최종 검증 → 지적사항 있으면 자동 수정 후 재확인
3. 완료 안내:
   ```
   ✅ 생성 완료
   📁 위치: .claude/skills/{name}/SKILL.md
   🎯 트리거: "{트리거 키워드}"
   🔧 커스터마이즈: SKILL.md의 "반드시 따라야 할 원칙" 섹션 수정
   🔗 함께 쓰면 좋은 스킬: {chains_well_with 목록}
   ```

---

## 품질 체크리스트 (최종 검증)

생성 전 반드시 확인:

### 프론트매터
- [ ] name: kebab-case
- [ ] description: 트리거 키워드 포함, 150자 이내
- [ ] evidence_sources: 최소 2개 (solo는 1개 이상)
- [ ] evidence_strength: 4단계 중 적절한 것
- [ ] tags: 3~5개

### 본문
- [ ] "전문성 기반" 섹션에 구체적 프레임워크/연구 명시
- [ ] 필수 입력 3개 이하
- [ ] 선택 입력 각각에 "없을 때 기본 동작" 명시
- [ ] CRITICAL 원칙 3~7개, 각각 근거 포함
- [ ] 출력 형식이 표/트리/코드블록으로 구체화됨
- [ ] 자기검증 체크리스트 4개 이상
- [ ] 완전한 예시 출력 (lean 500자+, full 1000자+)
- [ ] 알려진 한계 2~3개

### 메타
- [ ] chains_well_with 검토됨
- [ ] allowed-tools 지정됨 (스킬이 필요로 하는 도구만)

---

## 알려진 한계

1. **리서치 품질은 WebSearch 결과에 의존** — 도메인이 마이너하거나 최신이면 전문성 주입 깊이가 얕아질 수 있음. 이 경우 사용자가 "full 모드 + 구체 프레임워크 지정"으로 보완 필요.

2. **한국어 도메인은 영어 자료 의존도가 있음** — 한국 특수 제도(조달청, NCS 등)는 별도 질문으로 명시 요청하는 것이 안전.

3. **진짜 전문가에게는 제약이 될 수 있음** — 시니어/전문가가 쓸 스킬은 인터뷰를 최소화하고(solo 모드) 직접 편집 여지를 크게 남기는 것이 좋음.
