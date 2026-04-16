# share_skills

Claude Code용 커스텀 스킬 모음.

## 포함된 스킬

### 1. `skill-builder/`
전문가급 SKILL.md를 생성하는 **메타 스킬**. 비전문가가 맥락만 설명하면 7단계 Phase 인터뷰(Game Studios 방식) + 근거 기반 프론트매터(Education Skills 방식)를 결합해 전문가 수준의 스킬을 자동 설계.

- **모드**: `solo` / `lean` / `full`
- **트리거**: "스킬 만들어", "skill 생성", "make skill"

### 2. `hrd-curriculum-designer/`
기업 HRD 커리큘럼을 **현장 전이 중심**으로 설계하는 스킬. 발주처 정보를 함께 주면 **제안서 심사 통과용 7개 섹션**까지 자동 추가.

- **CRITICAL 원칙**: ABCD 학습목표 · Baldwin-Ford 전이 · 70-20-10 비율
- **내장 근거**: Mager, UbD, Kirkpatrick, Gagné, CLT, Shipley, NCS, K-Digital 등 13개
- **트리거**: "HRD 커리큘럼", "기업 교육과정", "교육 제안서"

## 사용 방법

### Claude Code 프로젝트에 설치

```bash
# 글로벌 설치
cp -r skill-builder ~/.claude/skills/
cp -r hrd-curriculum-designer ~/.claude/skills/

# 또는 프로젝트 전용
cp -r skill-builder {project}/.claude/skills/
cp -r hrd-curriculum-designer {project}/.claude/skills/
```

### 트리거

Claude Code에서 트리거 키워드를 포함한 메시지를 보내면 자동 로드됩니다.

```
스킬 만들어줘 제대로 - [도메인]
HRD 커리큘럼 설계해줘 - [과정명]
```

## 스킬 구조

각 스킬은 `{skill-name}/SKILL.md` 형식의 Markdown 파일입니다.

- `frontmatter`: name, description, user-invocable, evidence_sources, tags, chains_well_with
- `본문`: 전문성 기반 프롬프트 + 출력 형식 + 자기검증 + 예시 + 한계

## 참고 레퍼런스

- [GarethManning/claude-education-skills](https://github.com/GarethManning/claude-education-skills) — 선언적 스키마 + evidence_sources 패턴
- [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — Phase 기반 대화형 인터뷰 패턴
