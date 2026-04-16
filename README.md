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

## 실증 테스트 결과 (`test-results/`)

동일 Opus 모델 · 동일 입력에서 스킬 유무만 비교한 A/B 테스트.

| 파일 | 내용 |
|------|------|
| `01-without-skill-opus.md` | Opus만 사용 (스킬 없음) 결과 — 22KB, 457줄 |
| `02-with-skill-opus.md` | Opus + hrd-curriculum-designer 스킬 적용 결과 — 53KB, 681줄 |
| `03-comparison.md` | 정량·정성 비교 보고서 |

### 핵심 발견

같은 Opus 모델인데 스킬 유무가 산출물 **"용도 자체"**를 바꿈:

| 차원 | 스킬 없음 | 스킬 적용 |
|------|----------|-----------|
| 학습설계 전문성 | 3.0 / 10 | **9.5 / 10** |
| 현장 전이 설계 | 4.0 / 10 | **9.5 / 10** |
| 한국 규제 적합성 | 0.0 / 10 | **8.5 / 10** |
| 복제·표준화 | 3.0 / 10 | **9.0 / 10** |
| **종합** | **3.8 / 10** | **9.0 / 10** |

- ABCD 학습목표 준수율: 0% → **100%**
- Kirkpatrick L1-L4 설계: 없음 → **모든 모듈**
- 30/60/90일 전이 추적 문항: 0개 → **72개**
- 학술 프레임워크 능동 인용: 0개 → **15개+**

**본질적 통찰**: Opus는 PM 도메인 지식은 안다. 하지만 HRD 전문가의 운영 프레임(ABCD/Backward/Kirkpatrick/NCS)은 스킬 없이는 체계적으로 발동하지 않는다. **스킬은 "도메인 지식"이 아니라 "운영 프레임의 강제"를 공급한다.**

## 참고 레퍼런스

- [GarethManning/claude-education-skills](https://github.com/GarethManning/claude-education-skills) — 선언적 스키마 + evidence_sources 패턴
- [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) — Phase 기반 대화형 인터뷰 패턴
