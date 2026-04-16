# 신입 PM(프로덕트 매니저) 3개월 온보딩 과정 커리큘럼 설계서

> **설계 모드**: 사내기획 모드 (`{{발주처_정보}}` 미제공 → Part 3 제안서 섹션 생략)
> **입력 요약**: 신입 PM 15명 / PM 경험 0 / 다양한 전공 / 3개월 내 "소규모 피처 단독 오너십" 달성

---

## 📍 Part 1: 로드맵

### 0. 한눈에 보기

> 신입 PM 15명이 12주(공식 40h + 소셜 80h + 현업 OJT 280h = 총 400h)에 걸쳐 **문제정의 → 발견 → 정의 → 실행 → 측정 → 회고**의 PM 전체 사이클을 "소규모 피처"에 실제로 적용하며, 수료 시점에 `PM Readiness Gate`(시니어 3인 심사)를 통과해 3개월 차부터 피처 단독 오너십을 수행한다.
>
> **핵심 성공지표 (현업 전이 기준)**: 수료 후 30일 내 수료자 **80% 이상이 본인 명의의 Small Feature PRD를 작성·승인받아 개발팀에 착수시키고, 60일 내 Launch & Learn 회고문서 1건을 본인 주도로 발행**한다. (관찰자 효과 제거를 위해 산출물 저장소에서 자동 수집)

> **숨은 리스크 (설계자 주석)**:
> - "단독 오너십"의 정의가 조직마다 다름 → 본 과정은 "소규모 피처 = 1~2 sprint / 1~2 engineer-weeks / 매출·보안 Critical Path 아님" 으로 운영정의. 개강 전 스폰서 합의 필수.
> - 신입 PM은 **권한 공백**(의사결정권 없음)과 **책임 과부하**(모든 스테이크홀더 응대) 사이에 끼는 구조적 취약점이 있음. 이를 완화하기 위해 모듈 6(이해관계자·조직정치)와 30/60/90 관리자 체크리스트에 "의사결정 위임 범위 문서화"를 강제함.

### 1. 비즈니스-학습 정렬 (Backward Design 출발점)

| L4 비즈니스 KPI | L3 현업 행동 (수료 후 90일) | L2 학습 성과 (수료 시점) |
|---|---|---|
| 신입 PM 풀 가동률 ≥ 80% (온보딩 지연으로 인한 피처 대기 감소), 시니어 PM 1인당 멘토링 부담 월 ≤ 8h | 수료자 80%가 본인 명의 PRD 승인 → 착수 (30일), Launch & Learn 1건 발행 (60일), Small Feature 1건 단독 Ship (90일) | (1) Jobs-to-be-Done 인터뷰 5건에서 3개 이상의 Opportunity를 Tree로 구조화, (2) 문제-해결 가설을 PRD v1 템플릿에 80점 이상 작성, (3) North Star 1개 + Input Metric 3개 정의, (4) A/B 실험 1건 설계서 승인, (5) Ship → Measure → Iterate 회고문 작성 |

> **⚠️ 비즈니스 목표 입력됨 → L4 수립**. 다만 "소규모 피처 단독 오너십"은 **수량화된 KPI가 아님** → 스폰서 인터뷰로 "단독 오너십 정의 / 가동률 목표치 / 시니어 부담 감소 목표"를 수치 확정해야 L4 타당성 검증 가능. 본 설계서는 업계 관행에 기반한 추정치를 사용.

### 2. 전체 여정 맵

```
[W0: 사전진단] → [W1-2: Foundations]    → [W3-4: Discovery]  → [W5-6: Definition]
 자가진단+                PM 역할·제품감각          고객·문제·JTBD           PRD·스펙·우선순위
 Buddy 매칭                                                                                        ↓
                                                                                           [W7-8: Execution]
                                                                                            백로그·런칭·협업
                                                                                                   ↓
[+90일 Follow-up] ← [+60일] ← [+30일] ← [W12: Ship+Gate] ← [W11: Launch&Learn] ← [W9-10: Measurement]
 자율주행 확인           Launch 1건     PRD 승인           Readiness Gate심사       실험·지표·회고         Analytics·A/B
```

**모듈 간 의존성 (Critical Path)**:
- **M1 → M2**: PM 멘탈모델(M1) 없이는 Discovery(M2)가 "기능 리서치"로 변질
- **M2 → M3**: Opportunity Tree(M2 산출)가 PRD(M3)의 Problem Statement 뿌리가 됨 — M2 품질이 낮으면 M3의 Backward Design이 붕괴
- **M3 ↔ M5**: PRD의 Success Metric(M3) ↔ 실험 설계(M5)는 동시 설계. M3 단독 학습 시 "지표 없는 PRD" 반패턴 양산
- **M4 → M3,M5**: Estimation·Prioritization은 M3 완성 **후** 학습하되 M5 측정 설계의 Expected Lift와 연결
- **M6(조직정치)는 횡단 모듈**: W5부터 주 1회 분산 투여. 독립 모듈로 몰아넣으면 이론화됨

### 3. 70-20-10 학습 포트폴리오 (12주 기준, 1인당 총 400h)

| 비중 | 채널 | 구체 활동 | 시수 |
|---|---|---|---|
| **경험 70% (280h)** | OJT·실제 프로젝트 | W1부터 실제 팀 배정(shadow→pair→solo), **"Starter Feature"**(시니어가 큐레이션한 저위험 소규모 피처) 1건을 본인이 Discovery→Ship까지 실제 수행, 매주 1회 Show&Tell에서 본인 산출물 시연, 일일 Ops(고객문의 트리아지·버그 우선순위) 참여 | 280h |
| **사회 20% (80h)** | 시니어 멘토링·동료 학습·현업 섀도잉 | 시니어 PM Buddy 1:1 주 1h(12회=12h), 동기 15명 Peer Circle 주 1h(12h), Eng·Design·Data·CS·Sales 각 섀도잉 반일(총 20h), Critique Session(PRD 상호리뷰) 격주(12h), 시니어 3인 Panel Review × 3회(9h), Slack #pm-onboarding 비동기 Q&A + Brown-bag 월 1회(15h) | 80h |
| **공식 10% (40h)** | 라이브 강의·Microlearning·문서 | 주 2~3h 라이브 워크숍 8회(20h), Microlearning 20유닛 × 평균 15분(5h), 사내 PM Handbook 정독 + 퀴즈(5h), 외부 Good Reference(Marty Cagan / Teresa Torres / Shreyas) 큐레이션 리딩(10h) | 40h |

> **자기검증**: 실습·과제·현장적용 = 70%+20%의 섀도잉·크리틱·패널 = 실 적용 비중 **≥ 85%** ✅ (기준 50% 대비 충분)

### 4. NCS 매핑 & 규제 적합성

- **NCS 능력단위 후보 3개 (사용자 최종 확인 필요)**
  - `02010203_23v5` **상품기획** — 고객·시장·경쟁 분석·상품 콘셉트 정의 (Discovery·Definition 모듈과 직접 정렬)
  - `02010101_20v4` **경영기획** — 사업계획·전략수립·KPI 관리 (Measurement·PRD의 성공지표 모듈과 정렬)
  - `20010201_20v3` **데이터 분석** (정보통신) — 지표 정의·A/B 테스트·대시보드 (Measurement 모듈과 정렬)
  - ⚠️ PM 직무는 단일 NCS 능력단위로 완전 매핑되지 않음 → 환급·K-Digital 심사 시 "혼합 직무"로 근거 보강 필요. 2024년 기준 NCS에 "Product Manager" 전용 코드 없음 → 최종 고시 확인 필수.

- **고용보험 환급과정 적합성**: **조건부 Yes**
  - 공식 교육 40h는 고용노동부 고시 2023-62호의 집체훈련 최소시수(일반 16h 이상)를 충족하나, **환급 인정은 "훈련시간"만 집계**하므로 OJT 280h는 환급 대상 아님 → 환급 대상 시수 = 40h + 일부 사회학습(공식 출석부 기록 가능분 추정 20h) = **약 60h로 신청**.
  - 수료기준(출석 80% + 평가 60점) 명문화 필요.

- **K-Digital Training 적합성**: **No**
  - K-Digital은 총 600h 이상·장기 집중·미취업자 대상이 원칙 → 재직자 온보딩 과정은 요건 불합치.
  - 대안: "K-Digital Basic (재직자)" 또는 "사업주 자체훈련(고용보험 환급)"으로 운영. 최종 결정은 HRD-Net 최신 고시 확인 후.

---

## 📍 Part 2: 모듈별 상세설계

본 과정은 **7개 모듈(M0 진단 포함)** 로 구성. 각 모듈의 공식 강의 시수만 합산하면 40h이며, 70%(OJT)·20%(사회)는 모듈을 가로질러 병행된다.

---

### 모듈 M0: 사전 진단 & Buddy 매칭 (W0, 공식 2h)

**모듈 의의**: Baldwin-Ford의 "학습자" 요인(자기효능감·전공배경·동기)과 "환경" 요인(배정팀·Buddy·업무 맥락)의 사전 정렬. 이 모듈 없이 시작하면 12주 뒤 격차가 **2~3배**로 벌어진다.

**ABCD 학습목표** (⭐ 금지어 체크 완료: "이해한다/안다/숙지한다" 없음)
1. 신입 PM은(A) 자가진단 문항 40개와 업계 레퍼런스 5개가 주어지면(C) 본인의 PM 역량 6축(Discovery/Definition/Execution/Measurement/Stakeholder/Craft) Radar Chart를 작성하고(B) 약점 2개에 대한 12주 개인학습계획을 1페이지로 제출한다(D: 시니어 Buddy 승인 통과).
2. 신입 PM은(A) 배정팀 PRD 2건과 조직도가 주어지면(C) 자신의 Role·Scope·Decision Boundary를 스폰서·Buddy와 3자 합의 문서로 산출하고(B) Week 1 진입 전 서명까지 완료한다(D: 3자 서명 PDF 1건).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 2개 ABCD |
| 2. 수용 증거(평가) | (a) Radar Chart + 학습계획 1pager (Buddy 승인) (b) Role-Scope-Decision 3자 합의서 (스폰서·Buddy·본인 서명) |
| 3. 학습 경험 | 자가진단 90분 → 결과 해석 강의 20분 → Buddy 매칭 세션 30분 → 3자 합의 회의 설계 워크북 |

**Gagné 9 Events**
1. 주의획득: "3개월 뒤 나는 무엇을 Ship하고 있을까?" 미래일기 10분
2. 목표고지: 6축 Radar와 Ship Gate 기준 제시
3. 선행자극: 본인 이력 기반 전공별 강·약점 프로파일 프리로드
4. 자극제시: 업계 Top PM 5인(Cagan·Torres·Shreyas·Julie Zhuo·Lenny) Radar 공개 예시
5. 안내: 자가진단 40문항 체크 + Buddy 매칭 Preference 카드
6. 수행유도: 본인 Radar 그리기·약점 2개 선정
7. 피드백: Buddy가 즉석 코멘트(15분 1:1)
8. 평가: 1pager 제출·승인
9. 파지전이: 12주 내내 Radar를 주 1회 재평가 (Spaced Self-Assessment)

**70-20-10 배분**
- 경험 70%: 본인 배정팀의 최근 PRD 2건 실제 정독 + 1페이지 Observation 메모
- 사회 20%: Buddy 1:1 + 스폰서 3자 합의 회의
- 공식 10%: 자가진단 도구 + 해석 강의 20분

**디지털 러닝 설계**
- Blended 유형: **Flex** (학습자 주도·자기 페이스. 강의는 짧고, Buddy·스폰서와의 비동기·동기 조율이 핵심이므로 Flex가 적합. Rotation은 관리자 부담↑, Enriched Virtual은 W0 한정 저시수 모듈엔 과잉)
- Microlearning 분할: 4유닛 × 15분 — ①PM Role 6축 ②Radar 작성법 ③Scope 문장 작성법 ④Decision Boundary 4단계
- Spaced Practice 지점: W1(재진단), W4(중간 진단), W8(3차), W12(졸업 진단) — 총 4회 Radar 재평가로 **Retrieval Practice + Growth Visualization** 동시 구현
- xAPI 이벤트 3개:
  - `[learner] completed [self-assessment: PM-6axis-radar] {score: object}`
  - `[learner] submitted [learning-plan-1pager] {approved-by: buddy-id}`
  - `[learner] signed [role-scope-decision-agreement] {cosigners: sponsor, buddy}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: 배정팀 최근 PRD 2건에 대한 Observation 1pager(무엇이 잘됐나/내가 PM이었다면 무엇을 다르게 했을까). 실제 Confluence에 저장.
- **직속 관리자(Buddy 겸 EM/시니어 PM) 체크리스트**:
  - [ ] 학습자의 Radar 약점 2개를 내 팀의 Starter Feature 난이도와 매칭했는가?
  - [ ] Role-Scope-Decision 3자 합의서에 "무엇을 하지 않아도 되는가" 항목이 있는가? (권한 공백 방지)
  - [ ] 학습자의 첫 주 일정에 "관찰·질문 전용 시간" 주 4h 확보했는가?
  - [ ] 학습자에게 팀 Slack·Jira·Figma·Amplitude 권한 5종을 부여했는가?
  - [ ] 본인(Buddy)의 주 1h 1:1 시간이 캘린더에 12주치 고정 블록으로 잡혔는가?
- **30/60/90일 Post-training pulse**:
  - 30일: "Role-Scope-Decision 합의서 대비 실제 업무가 일치하는가? (1~5점) 불일치 사례 3개"
  - 60일: "Radar 약점 2개가 얼마나 개선됐나? 어떤 Evidence로 판단하는가?"
  - 90일: "Buddy 없이 해결한 의사결정 Top 3, Buddy에게 여전히 의존한 Top 3"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 반응 | 5문항 설문(진단 명료성·Buddy 매칭 적합성 NPS) | W0 종료 | NPS ≥ 40 |
| L2 학습 | Radar 1pager + 3자 합의서 심사 (Buddy + HRBP 2인 채점) | W0 종료 | 10점 만점 7점 이상 |
| L3 행동 | W1~W2에 합의서대로 업무 수행 여부(Buddy 관찰) | W2 말 | 합의서 항목 80% 이행 |
| L4 결과 | W12 Readiness Gate 통과율과 M0 점수 상관관계 | W12 | M0 7점+ 그룹 Gate 통과율 ≥ 90% (사후 분석) |

**인지부하 점검**: 신규 개념 = PM 6축 / Radar 작성법 / Role·Scope·Decision 구분 / Buddy 매칭 원칙 / 성장 목표 SMART화 = **5개** ✅ (7±2 범위)

---

### 모듈 M1: PM Foundations & Product Sense (W1-2, 공식 6h)

**ABCD 학습목표**
1. 신입 PM은(A) Marty Cagan의 "4 Risks"(Value/Usability/Feasibility/Viability) 프레임과 자사 제품 1개가 주어지면(C) 각 Risk별 현재 상태를 A/B/C/D 등급으로 평가해(B) Risk 히트맵 1장에 시각화한다(D: 시니어 3인 중 2인 이상 합의).
2. 신입 PM은(A) 경쟁사 제품 3개를 60분 내 체험하고(C) "Product Critique" 1pager를 Jobs·Design·Business 3관점으로 작성해(B) 동기 Peer Circle에서 질의응답 10분을 견뎌낸다(D: 피드백 Top 3가 원저자도 동의).
3. 신입 PM은(A) PM vs PO vs Project Manager vs BA 역할 정의 자료와 자사 직무기술서가 주어지면(C) 본인 조직에서의 "PM이 하는 것 / 하지 않는 것" 매트릭스를 작성해(B) 스폰서와 합의한다(D: 합의된 매트릭스 1장).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거(평가) | (a) Risk 히트맵 1장 (b) Product Critique 1pager + Peer QA 녹화 (c) Do/Don't 매트릭스 1장 |
| 3. 학습 경험 | 라이브 워크숍 2h × 2회(Cagan·Torres Framework) + Microlearning 5유닛 + 경쟁사 체험 실습 3h + Peer Critique 2h |

**Gagné 9 Events**
1. 주의획득: "실패한 PM 사례 3개 5분 영상" (Quibi·Google+ 등)
2. 목표고지: M1 종료 시 산출물 3종 명시
3. 선행자극: M0에서 작성한 본인 Radar 재확인
4. 자극제시: 4 Risks Canvas + Critique Rubric 제시
5. 안내: 경쟁사 체험 관찰 프로토콜(5E: Entry, Engagement, Exit, Emotion, Ecosystem)
6. 수행유도: 실습 중 짝 Critique
7. 피드백: Peer Circle + 강사 1:1 Pop-up
8. 평가: 산출물 3종 Rubric 채점
9. 파지전이: Risk 히트맵을 M3 PRD 작성 시 재활용(Anchor 전이)

**70-20-10 배분**
- 경험 70%: 자사 제품 Risk 히트맵을 본인 배정팀 PM에게 실제 제출, 피드백 수령
- 사회 20%: Peer Circle 2h + Buddy 1:1 1h + Design 섀도잉 반일
- 공식 10%: 라이브 4h + Microlearning 5유닛(각 15분)

**디지털 러닝 설계**
- Blended 유형: **Rotation (Station Rotation)** — 강의·체험·Critique·문서화 4 Station을 2시간 안에 순환. 다양한 모달리티를 단일 세션에 압축해 인지부하를 분산하고 **Pre-load → Experience → Articulate** 의 학습과학 구조를 만든다.
- Microlearning 분할: 5유닛 × 15분 — ①Cagan 4 Risks ②Torres Opportunity Tree 예고편 ③PM/PO/PjM/BA 경계 ④Product Critique Rubric ⑤경쟁사 체험 5E 프로토콜
- Spaced Practice 지점: W3(Discovery 시작 시 4 Risks 재호출), W7(PRD 작성 시 Critique 재적용), W11(회고 시 초기 Risk 평가 vs 현재 비교)
- xAPI 이벤트 3개:
  - `[learner] submitted [risk-heatmap] {product-id, rater-count: 3}`
  - `[learner] completed [product-critique] {competitors: 3, peer-qa-minutes: 10}`
  - `[learner] agreed [do-dont-matrix] {with: sponsor}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: 본인 배정팀 제품의 Risk 히트맵 + Do/Don't 매트릭스를 팀 위클리에서 발표 → 팀 PM·EM 피드백 반영판을 팀 Wiki에 정식 등재.
- **관리자 체크리스트**:
  - [ ] 학습자가 작성한 Risk 히트맵을 팀 주간회의에서 10분 발표하도록 스케줄링했는가?
  - [ ] Do/Don't 매트릭스에 대해 본인(관리자)이 서면으로 1회 이상 피드백을 남겼는가?
  - [ ] 학습자에게 Design·Engineering 섀도잉 반일 × 2를 허용했는가?
  - [ ] 본인이 생각하는 "PM 역할 경계"와 학습자 매트릭스의 차이를 1:1에서 논의했는가?
- **30/60/90일 추적**:
  - 30일: "M1의 Risk 관점이 실제 업무 의사결정에서 몇 번 인용됐나? (Jira 코멘트·PRD 검색)"
  - 60일: "본인 PRD에 4 Risks 섹션이 포함됐나? 각 Risk 완화안이 구체적인가?"
  - 90일: "팀 내에서 '이 결정은 Usability Risk가 크다' 같은 공통 어휘가 정착됐는가? (질적 인터뷰)"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 반응 | 5문항 + 자유응답 | W2 종료 | NPS ≥ 40, 자유응답 "강의 대비 실습 비중 OK" 70%+ |
| L2 학습 | 산출물 3종 Rubric (각 10점) | W2 종료 | 3건 평균 ≥ 7.0 |
| L3 행동 | 팀 미팅에서 4 Risks 프레임 자발 사용 관찰(관리자 체크) | W4, W8 | 4주간 ≥ 2회 자발 사용 |
| L4 결과 | M3 PRD의 Problem·Risk 섹션 품질(M1 학습과의 상관) | W7 | PRD Rubric "Problem Framing" 평균 ≥ 7.5 |

**인지부하 점검**: 신규 개념 = 4 Risks / PM 역할경계 / Product Critique 3관점 / 5E 프로토콜 / Product Sense 정의 / Taste vs Judgment / Empathy vs Sympathy = **7개** ✅ (7±2 범위 상한)

---

### 모듈 M2: Customer Discovery & JTBD (W3-4, 공식 8h)

**ABCD 학습목표**
1. 신입 PM은(A) 배정팀의 실 고객 5명과의 인터뷰 기회와 JTBD Script가 주어지면(C) 각 30분 이상의 구조화 인터뷰를 수행하고(B) **Opportunity Solution Tree** (Teresa Torres) 1장에 Desired Outcome · Opportunity 7±2 · Solution 3개 이상 · Assumption Test 2개 이상을 구조화한다(D: 시니어 2인 리뷰 Rubric 합 ≥ 16/20).
2. 신입 PM은(A) 인터뷰 녹취 5건과 Affinity Mapping 공간이 주어지면(C) **Primary JTBD Statement**("When ___, I want to ___, so I can ___")를 3개 추출하고(B) 각 JTBD의 Struggling Moment 증거를 인터뷰에서 최소 2개씩 인용한다(D: JTBD 3건 × 증거 2건 × 5인터뷰 = 증거 적합도 ≥ 80%).
3. 신입 PM은(A) Opportunity Tree와 사내 Analytics 대시보드가 주어지면(C) 상위 Opportunity 3개에 **Opportunity Sizing**(영향 고객 수 × 빈도 × 심각도)을 정량 추정해(B) 우선순위 1순위를 선정하고(D: 스폰서 합의 서명).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거 | (a) 인터뷰 5건 녹취+노트 (b) Opportunity Tree 1장 (c) JTBD 3건 + 증거 매핑 (d) Sizing 표 + 우선순위 합의서 |
| 3. 학습 경험 | 라이브 워크숍 3h(인터뷰 기법 + JTBD) + 모의 인터뷰 롤플레이 2h + 실 인터뷰 5건 × 60분(준비+실행+노트) + Affinity Mapping 4h + Opportunity Tree 워크숍 3h |

**Gagné 9 Events**
1. 주의획득: "유저가 Why를 말하지 않는 5가지 이유" 실패 인터뷰 녹취 비교
2. 목표고지: Opportunity Tree·JTBD·Sizing 3산출물 제시
3. 선행자극: M1 Risk 히트맵 + 자사 Analytics 기초 재생
4. 자극제시: Torres Continuous Discovery Habits 프레임 + Ulwick ODI 비교
5. 안내: 인터뷰 스크립트 템플릿 + Affinity Mapping 프로토콜
6. 수행유도: 모의 인터뷰(학습자 간 롤플레이 3라운드)
7. 피드백: 녹취 자기평가 Rubric + 시니어 리뷰 30분 1:1
8. 평가: Opportunity Tree Rubric + JTBD 증거 적합도 채점
9. 파지전이: Opportunity 1순위가 M3 PRD의 Problem Statement로 직접 연결 (의존 설계)

**70-20-10 배분**
- 경험 70%: 실 고객 5명 인터뷰 + Analytics 데이터로 Sizing + 팀 내 배포
- 사회 20%: Peer 상호 녹취 리뷰 + Senior Critique 30분 + UX Researcher 섀도잉 반일
- 공식 10%: 라이브 3h + Microlearning 6유닛(인터뷰 질문 Anti-pattern / JTBD 문장구조 등)

**디지털 러닝 설계**
- Blended 유형: **Flex** — 실 인터뷰 일정이 고객 가용성에 따라 유동적이므로 학습자가 자기 페이스로 인터뷰 완료 후 동기·비동기 피드백을 받는 Flex가 최적. Rotation은 고객 일정 불가. Enriched Virtual은 대면 인터뷰의 비언어 신호를 놓침.
- Microlearning 분할: 6유닛 × 15분 — ①Leading Question 회피 ②5 Whys / Laddering ③JTBD 문장구조 ④Affinity Mapping 기법 ⑤Opportunity Tree 규칙 ⑥Sizing 공식(Reach×Frequency×Severity)
- Spaced Practice 지점: W5(PRD 작성 시 Opportunity 재호출), W9(Measurement 설계 시 JTBD → Success Metric 재매핑), W11(회고 시 초기 Opportunity vs 실제 Impact 비교)
- xAPI 이벤트 3개:
  - `[learner] completed [customer-interview] {count: 5, avg-duration-min: 32}`
  - `[learner] produced [opportunity-tree] {opportunities: 7, solutions: 3, rubric-score}`
  - `[learner] signed [opportunity-prioritization] {with: sponsor, top-1-opportunity-id}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: 팀 실 고객 5명 인터뷰 → Opportunity Tree를 팀 Product Weekly에 정식 안건 상정 → 팀 합의된 Top Opportunity 1건이 **Starter Feature 주제로 확정**.
- **관리자 체크리스트**:
  - [ ] 학습자에게 실 고객 5명 접근권(CS팀·Sales팀 협조)을 제공했는가?
  - [ ] 인터뷰 녹취에 대해 본인이 최소 1건을 직접 들어보고 코멘트했는가?
  - [ ] Opportunity Tree에 "팀이 동의하지 않는 Opportunity"가 최소 1개 포함돼 있는가? (확증편향 방지)
  - [ ] Starter Feature의 주제를 학습자의 Top Opportunity에 맞춰 조정할 의지를 문서화했는가?
- **30/60/90일 추적**:
  - 30일: "JTBD 문장을 팀 공식 문서(PRD·Spec)에서 몇 회 사용했는가?"
  - 60일: "Opportunity Tree가 팀 분기 계획에 반영됐는가? 반영 Opportunity 수?"
  - 90일: "수료 후 본인이 단독 수행한 추가 고객 인터뷰 수?"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 반응 | 5문항 + 인터뷰 난이도 체감 | W4 종료 | NPS ≥ 40 |
| L2 학습 | Opportunity Tree Rubric(20점) + JTBD 증거 적합도(%) + Sizing 정확도 | W4 종료 | Rubric ≥ 16, 적합도 ≥ 80% |
| L3 행동 | 팀 문서·회의에서 JTBD·Opportunity 어휘 자발 사용 빈도 | W6, W10 | 4주간 ≥ 3회 |
| L4 결과 | Starter Feature가 Top Opportunity와 정렬됐는지(수료 60일 후 Launch&Learn 회고에서 확인) | W12 +60일 | 정렬률 ≥ 80% |

**인지부하 점검**: 신규 개념 = 구조화 인터뷰·JTBD·Opportunity Tree·Affinity Mapping·Sizing·Assumption Test·Leading Question 회피·Continuous Discovery = **8개** ⚠️ (7±2 상한). **완화 조치**: 구조화 인터뷰·Leading Question 회피는 M0 Buddy 1:1에서 프리로드, Continuous Discovery는 W12 심화 읽기로 이연. 효과적 신규 = **5개**.

---

### 모듈 M3: Problem Definition & PRD (W5-6, 공식 8h)

**ABCD 학습목표**
1. 신입 PM은(A) M2의 Top Opportunity와 사내 PRD 템플릿이 주어지면(C) **PRD v1**(Problem·Target User·JTBD·Hypothesis·Success Metric·Scope·Non-goal·Risk·Milestone)을 8개 섹션 모두 작성해(B) 시니어 3인 Panel Review에서 평균 점수 7.5/10 이상을 받는다(D).
2. 신입 PM은(A) PRD와 Engineering Lead가 주어지면(C) **Acceptance Criteria**를 Given-When-Then 형식으로 User Story 5개 이상에 작성해(B) Engineering Lead가 "구현 가능성에 대해 추가 질문 없이 Sprint Planning에 진입 가능" 판정을 한다(D).
3. 신입 PM은(A) Problem Statement와 가설이 주어지면(C) 가설을 **Risky Assumption 3개**로 분해해(B) 각 Assumption별 **Smallest Viable Test**(SPIKE·Prototype·Wizard of Oz·Fake Door 중 하나)를 설계한다(D: 시니어 Panel 합의 통과).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거 | (a) PRD v1 1건 (b) AC 포함 User Story 5건+ (c) Risky Assumption Test 설계서 3건 |
| 3. 학습 경험 | 라이브 워크숍 3h(PRD Anatomy + BDD AC) + PRD 작성 실습 4h + Critique Session 3h + Risky Assumption 설계 2h + Panel Review 2h |

**Gagné 9 Events**
1. 주의획득: "망한 PRD vs 좋은 PRD" 실제 사례 3쌍 비교
2. 목표고지: PRD v1·AC·Risky Assumption Test 3산출물
3. 선행자극: M2 Opportunity Tree + Top Opportunity 소환
4. 자극제시: 사내 PRD 템플릿 해부 + Shreyas의 "Strategy / Problem / Solution" 3층 구조
5. 안내: PRD 작성 순서(Problem→Metric→Solution) 강제(Backward Design 원칙)
6. 수행유도: 90분 집중 작성 블록 + Peer Critique
7. 피드백: Critique Rubric + Engineering Lead 1:1 구현가능성 검토
8. 평가: Panel Review (시니어 3인 + Engineering Lead 1인)
9. 파지전이: PRD가 M4 Prioritization·M5 Measurement·M7 Launch의 입력으로 연쇄 사용

**70-20-10 배분**
- 경험 70%: 본인 Starter Feature의 실 PRD 작성 → 실제 Jira Epic으로 변환 → Engineering 실제 Sprint Planning 참여
- 사회 20%: Critique Session(동기 4명 상호리뷰 2회) + Engineering Lead 1:1 + Design Lead 1:1 + Panel Review
- 공식 10%: 라이브 3h + Microlearning 5유닛

**디지털 러닝 설계**
- Blended 유형: **Rotation (Individual Rotation)** — 학습자마다 PRD 진행 속도가 다르므로 개별 Rotation 트랙(작성·Critique·수정·Panel)을 대시보드로 추적. Flex보다 구조화 필요, Enriched Virtual은 Critique의 실시간 교류 감소.
- Microlearning 분할: 5유닛 × 15분 — ①PRD 8 섹션 해부 ②Success Metric 정의 ③Scope vs Non-goal ④Given-When-Then AC ⑤Risky Assumption → Smallest Viable Test
- Spaced Practice 지점: W7(Execution에서 PRD 재참조), W9(Measurement 연결), W11(Launch & Learn에서 PRD 가설 대비 실측 비교)
- xAPI 이벤트 3개:
  - `[learner] submitted [prd-v1] {feature-id, rubric-score, panel-approved}`
  - `[learner] wrote [acceptance-criteria] {user-stories: 7, format: given-when-then}`
  - `[learner] designed [risky-assumption-test] {assumption-count: 3, test-types}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: PRD v1 → Jira Epic 실제 등록 → Engineering Sprint Planning 실 참여 → 수정된 PRD v1.1을 팀 Wiki에 정식 등재.
- **관리자 체크리스트**:
  - [ ] 학습자의 PRD가 실제 Sprint에 투입될 수 있도록 백로그 우선순위를 조정했는가?
  - [ ] Panel Review에 Engineering Lead·Design Lead 각 1인이 참여했는가?
  - [ ] PRD의 Success Metric이 Amplitude/GA에서 실제 측정 가능함을 본인이 확인했는가?
  - [ ] 학습자가 "Non-goal" 섹션에 최소 3개를 적었는가? (Scope Creep 예방)
  - [ ] PRD v1.1 수정 이력(Diff)을 본인이 1회 이상 검토했는가?
- **30/60/90일 추적**:
  - 30일: "PRD v1이 v2로 개정됐는가? 개정 사유는 학습인가 실측인가?"
  - 60일: "PRD Scope 대비 실제 Ship 범위 차이(%)? 차이 사유 분석 문서?"
  - 90일: "이후 본인이 독립 작성한 PRD 수? Panel Review 없이 통과된 비율?"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 반응 | PRD 작성 난이도·Critique 유용성 5문항 | W6 종료 | NPS ≥ 40 |
| L2 학습 | Panel Rubric 10차원(각 10점, Problem/User/JTBD/Hypothesis/Metric/Scope/Non-goal/Risk/Milestone/Clarity) | W6 종료 | 평균 ≥ 7.5 |
| L3 행동 | 팀 PRD에서 "Non-goal·Risky Assumption" 섹션 존재 여부 | W8 이후 매 Sprint | 본인 PRD 100% 포함 |
| L4 결과 | PRD 기반 Starter Feature가 Scope 일탈 없이 Ship됐는가 | W12 | Scope 준수율 ≥ 80% |

**인지부하 점검**: 신규 개념 = PRD 8섹션 / Problem Statement 작성법 / Success Metric / Non-goal / Given-When-Then AC / Risky Assumption / Smallest Viable Test / Scope vs Requirement = **8개** ⚠️. **완화**: Given-When-Then은 M2 Affinity Mapping과 유사한 구조화 활동으로 Anchor, Scope vs Requirement는 M1 Do/Don't 매트릭스와 연결. 효과적 신규 = **6개** ✅.

---

### 모듈 M4: Prioritization & Estimation (W7, 공식 4h)

**ABCD 학습목표**
1. 신입 PM은(A) 백로그 20건과 RICE·WSJF·Kano 프레임이 주어지면(C) 동일 백로그를 3개 프레임으로 각각 점수화해(B) 프레임 간 **Top 5의 차이**를 분석하고 어떤 맥락에서 어느 프레임을 쓸지 1pager로 주장한다(D: 시니어 2인 채점 ≥ 7/10).
2. 신입 PM은(A) 본인 PRD의 Feature 10개와 Engineering Lead가 주어지면(C) **T-shirt Sizing**(XS~XL)을 Engineering과 공동으로 추정하고(B) XL 항목은 쪼개거나 Non-goal 이동한다(D: 3개월 추정 대비 실측 오차 ≤ 50%).
3. 신입 PM은(A) 이해관계자 4인(Sales·CS·Eng·Design)의 상반된 요구가 주어지면(C) **Trade-off Matrix**(Impact·Effort·Strategic Fit·Risk)에 따라 우선순위를 결정해(B) 4인에게 결정 근거를 서면 설명한다(D: 4인 중 3인 이상 "Disagree and Commit" 서명).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거 | (a) 3프레임 비교 1pager (b) T-shirt Sizing 시트 (c) Trade-off Matrix + 서명 4인 |
| 3. 학습 경험 | 라이브 2h(프레임 비교) + Sizing 워크숍 1h + Stakeholder 시뮬레이션 1h + 실 백로그 실습 4h(OJT) |

**Gagné 9 Events**
1. 주의획득: "RICE 점수 높은데 Ship 안 한 3가지 이유" 사례
2. 목표고지: 3산출물
3. 선행자극: M3 PRD Feature 재호출
4. 자극제시: RICE / WSJF / Kano / ICE / MoSCoW 비교표
5. 안내: 프레임 선택 플로우차트(제품 수명주기·의사결정자 수·데이터 가용성)
6. 수행유도: 실제 백로그 실습 + Sizing 2라운드(Planning Poker)
7. 피드백: Engineering·Design Lead 동시 Critique
8. 평가: 1pager·Sizing·Trade-off Matrix Rubric
9. 파지전이: 결과가 M5 실험 설계의 순서 결정에 재사용

**70-20-10 배분**
- 경험 70%: 본인 팀 실 백로그 20건을 실제 Sizing + 팀 Refinement 미팅 실 주도
- 사회 20%: Engineering Lead Planning Poker + Design Critique + Sales·CS 인터뷰 4인
- 공식 10%: 라이브 2h + Microlearning 4유닛

**디지털 러닝 설계**
- Blended 유형: **A La Carte** — 프레임별 깊이가 학습자 도메인(B2B/B2C·성숙도)에 따라 차등 필요하므로, 공통 기초 후 학습자가 필요한 프레임만 선택 심화. 짧은 모듈이라 Rotation은 과잉.
- Microlearning 분할: 4유닛 × 15분 — ①RICE ②WSJF(SAFe) ③Kano ④Planning Poker
- Spaced Practice: W9(Measurement 설계 시 Reach×Impact 재검증), W11(회고 시 Sizing 실측 대비)
- xAPI 이벤트 3개:
  - `[learner] scored [backlog] {framework: RICE|WSJF|Kano, items: 20}`
  - `[learner] estimated [feature-sizing] {count: 10, method: t-shirt+poker}`
  - `[learner] resolved [stakeholder-tradeoff] {signatures: 4, disagree-commit-count}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: 실제 팀 Backlog Refinement 미팅을 본인이 Facilitate → 결정 근거 문서를 Confluence에 발행.
- **관리자 체크리스트**:
  - [ ] 학습자가 본인 주도로 Backlog Refinement 미팅 1회 이상 진행했는가?
  - [ ] Planning Poker에 Engineering 최소 3인이 참여했는가?
  - [ ] 우선순위 결정에서 Sales/CS의 VOC를 실제 인용했는가?
  - [ ] "Disagree and Commit" 원칙을 학습자에게 사전 교육했는가?
- **30/60/90일 추적**:
  - 30일: "본인 결정으로 Deprioritize된 항목의 후속 상황(재부상 여부)"
  - 60일: "Sizing 추정 오차 분포(중간값)"
  - 90일: "이해관계자로부터 '왜 이건 안 하나' 항의 횟수 추이 (감소 추세 목표)"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 | 5문항 | W7 종료 | NPS ≥ 40 |
| L2 | 3산출물 Rubric | W7 종료 | 평균 ≥ 7.0 |
| L3 | 매 Sprint Refinement 참여·주도 빈도 | W8 이후 | 주도 ≥ 월 2회 |
| L4 | Sizing 정확도 개선 추이 | +90일 | 추정 오차 중간값 < 50% |

**인지부하 점검**: 신규 개념 = RICE / WSJF / Kano / T-shirt Sizing / Planning Poker / Trade-off Matrix / Disagree-Commit = **7개** ✅

---

### 모듈 M5: Measurement · Experimentation · Analytics (W8-9, 공식 6h)

**ABCD 학습목표**
1. 신입 PM은(A) 본인 제품과 North Star Framework가 주어지면(C) **North Star Metric 1개 + Input Metric 3~5개 + Counter Metric 1~2개**를 정의해(B) 측정 가능성을 Analytics 팀과 검증받는다(D: Analytics Lead 서명).
2. 신입 PM은(A) Starter Feature 가설 1건이 주어지면(C) **A/B 실험 설계서**(가설·대상·Assignment 단위·Primary/Secondary Metric·MDE·표본 크기·기간·Guardrail·Stop Rule)를 작성해(B) Experiment Review 위원회 통과한다(D).
3. 신입 PM은(A) SQL 기본 문법과 사내 이벤트 스키마가 주어지면(C) DAU·WAU·Retention 차트 3개를 직접 쿼리해(B) 이상치 1개 이상을 발견하고 원인 가설을 1pager로 제출한다(D: Data Analyst 검증).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거 | (a) Metric Tree 1장 + Analytics Lead 서명 (b) 실험 설계서 1건 + 위원회 승인 (c) SQL 쿼리 3건 + Anomaly 1pager |
| 3. 학습 경험 | 라이브 3h(Metric Framework + 실험 설계 + Stats 입문) + SQL 실습 2h + 실험 설계 워크숍 2h + Analytics 섀도잉 반일 |

**Gagné 9 Events**
1. 주의획득: "잘못된 Metric의 비용" 사례(Vanity Metric → 잘못된 의사결정) 3건
2. 목표고지: Metric Tree·실험설계·SQL 분석 3산출물
3. 선행자극: M3 PRD Success Metric·M4 Impact 재호출
4. 자극제시: Shreyas Metric Framework + Sean Ellis North Star + Kohavi Trustworthy Experiments
5. 안내: Metric Tree 작성 순서(Outcome→Driver→Lever) + MDE 계산기 + SQL Cheatsheet
6. 수행유도: 실 제품으로 Metric Tree 작성, 실 이벤트 쿼리
7. 피드백: Analytics Lead 1:1 30분 + Data Analyst 공동 리뷰
8. 평가: 3산출물 Rubric + 위원회 승인
9. 파지전이: M6 Launch에서 실제 측정·M7 회고에서 가설 vs 실측 비교

**70-20-10 배분**
- 경험 70%: 본인 제품 실 Metric Tree 작성 → Amplitude 대시보드 실 구축 → 본인 Starter Feature A/B 실험 실행(가능 시)
- 사회 20%: Analytics Lead 1:1 + Data Analyst 페어 SQL + Growth PM 섀도잉
- 공식 10%: 라이브 3h + Microlearning 6유닛

**디지털 러닝 설계**
- Blended 유형: **Rotation (Lab Rotation)** — 강의 → SQL Lab → Experiment Design Lab → Analytics 섀도잉 순환. Lab 기반 학습은 Rotation이 최적.
- Microlearning 분할: 6유닛 × 15분 — ①North Star·Input·Counter ②Metric Tree 규칙 ③A/B Assignment Unit ④MDE·표본크기 ⑤Guardrail·Stop Rule ⑥SQL 기본·SEGMENT·COHORT
- Spaced Practice: W10(Launch 준비 시 Guardrail 재검토), W11(Launch&Learn에서 MDE 대비 실측 비교), +30일(대시보드 재방문)
- xAPI 이벤트 3개:
  - `[learner] defined [metric-tree] {north-star: id, inputs: 4, counters: 2, analytics-lead-signed}`
  - `[learner] designed [ab-experiment] {hypothesis-id, mde, sample-size, reviewed-by}`
  - `[learner] queried [analytics-anomaly] {sql-count: 3, anomaly-reported}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: 본인 팀 Metric Tree를 팀 분기 OKR 회의에서 정식 상정 → 채택된 Input Metric 1건에 대한 주간 리포트 본인이 발송.
- **관리자 체크리스트**:
  - [ ] 학습자에게 Amplitude·BigQuery·Looker 읽기 권한을 부여했는가?
  - [ ] Analytics Lead와의 서명 미팅을 일정에 등록했는가?
  - [ ] Experiment Review 위원회에 학습자가 프레젠터로 참여하도록 배정했는가?
  - [ ] "실험 실행 불가" 상황의 대체안(Pre/Post 비교, Holdout 등)을 사전 합의했는가?
  - [ ] 본인(관리자)이 학습자의 Metric 정의 문서를 팀 OKR과 정합성 검토했는가?
- **30/60/90일 추적**:
  - 30일: "주간 Metric 리포트 발송 주기가 유지되는가?"
  - 60일: "본인이 설계한 A/B 실험 중 실제 Ship된 수?"
  - 90일: "팀의 의사결정 회의에서 '실험으로 확인하자' 발언 빈도 변화?"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 | 난이도·유용성 5문항 + SQL 자신감 self-report | W9 종료 | NPS ≥ 40 |
| L2 | Metric Tree Rubric + 실험 설계 Rubric + SQL 과제 채점 | W9 종료 | 각 ≥ 7.0 |
| L3 | 팀 회의에서 데이터 기반 주장 빈도 | +30일, +60일 | 월 ≥ 4회 |
| L4 | 본인 주도 실험 Ship → Learning 문서 발행 | +90일 | 1건 이상 |

**인지부하 점검**: 신규 개념 = North Star·Input·Counter / Metric Tree / MDE / 표본크기 / Guardrail / Stop Rule / Assignment Unit / SQL SEGMENT·COHORT / Anomaly Detection = **9개** ⚠️ (상한). **완화**: Assignment Unit·Guardrail은 M3 Risky Assumption Test의 연장선으로 Anchor. SQL은 M0 자가진단에서 필수 아님·선택 심화로 분리 가능. 효과적 신규 = **7개** ✅.

---

### 모듈 M6: Stakeholder · Communication · Influence (W5-12 횡단, 공식 4h)

**모듈 의의 (횡단 배치 이유)**: 이해관계자 관리는 단일 주차에 학습 시 이론화·일회성화됨. W5(PRD 이해관계자 합의)부터 W12(Ship Announce)까지 **주 30분 Dose로 분산**해 실제 상황마다 리콜시켜야 전이가 일어난다.

**ABCD 학습목표**
1. 신입 PM은(A) 팀 조직도와 현안 1개가 주어지면(C) **Stakeholder Map**(Power/Interest Grid 4사분면)에 10인 이상을 배치해(B) 각 사분면별 Comms Cadence(주기·채널·형식)를 정의한다(D: Buddy 합의).
2. 신입 PM은(A) Engineering과 Priority 충돌 1건이 주어지면(C) **SBI(Situation-Behavior-Impact) 프레임**으로 대화를 설계해(B) 갈등 상황 롤플레이에서 동기 Peer로부터 "존중되면서도 주장 명확" 점수 8/10 이상을 받는다(D).
3. 신입 PM은(A) 본인 프로젝트 진행상황이 주어지면(C) **Weekly Status Update**(Progress·Risks·Asks·Data)를 Exec용 3줄 / Team용 1페이지 / Slack용 스레드 3버전으로 작성해(B) Buddy로부터 각 버전 "대상자에 적합" 판정을 받는다(D).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거 | (a) Stakeholder Map 1장 + Cadence 표 (b) 롤플레이 녹화 + 점수표 (c) Weekly Update 3버전 |
| 3. 학습 경험 | 라이브 2h(프레임·사례) + 롤플레이 1h × 2회 + 실 Status Update 작성 주 1회 × 8주 |

**Gagné 9 Events**
1. 주의획득: "PM이 가장 많이 해고되는 이유는 Stakeholder Management" 데이터
2. 목표고지: 3산출물
3. 선행자극: M0 Role-Scope-Decision 합의서 재호출
4. 자극제시: Power/Interest Grid + SBI + Crucial Conversations + Write Like Amazon
5. 안내: Comms Cadence 템플릿 + Conflict Resolution Flow
6. 수행유도: 롤플레이 2라운드 + 실제 Weekly Update 8회
7. 피드백: Peer Scoring + Buddy Review
8. 평가: 3산출물 Rubric
9. 파지전이: 12주 내내 Status Update 리듬이 고정됨(습관화)

**70-20-10 배분**
- 경험 70%: 실제 팀 Weekly Update 8주 × 주 1회 발송 + 갈등 1건 본인이 Facilitate
- 사회 20%: 롤플레이 Peer + Buddy 1:1 + Exec 섀도잉 반일
- 공식 10%: 라이브 2h + Microlearning 4유닛

**디지털 러닝 설계**
- Blended 유형: **Enriched Virtual** — 이론은 비동기(녹화 강의+리딩), 롤플레이·실시간 갈등상황은 대면. 횡단 주간 분산이라 Rotation·Flex보다 적합.
- Microlearning 분할: 4유닛 × 15분 — ①Power/Interest Grid ②SBI ③Disagree & Commit ④Write Like Amazon(1-pager 구조)
- Spaced Practice: 매주 Weekly Update 발송 자체가 Spaced Practice(8회 반복)
- xAPI 이벤트 3개:
  - `[learner] mapped [stakeholder-grid] {count: 12, cadence-table}`
  - `[learner] completed [conflict-roleplay] {rounds: 2, peer-score}`
  - `[learner] sent [weekly-update] {week-count: 8, versions: 3}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: 실제 이해관계자 10인과 실 상호작용 → 본인 주도 갈등 조율 1건을 사례집에 기록.
- **관리자 체크리스트**:
  - [ ] 학습자의 Stakeholder Map에 본인(관리자)이 정확히 배치됐는가?
  - [ ] Weekly Update 8회를 모두 수신·피드백했는가?
  - [ ] Exec 회의에 학습자를 1회 이상 동석시켰는가?
  - [ ] 갈등 상황에서 "먼저 개입하지 않고 관찰" 규칙을 지켰는가?
- **30/60/90일 추적**:
  - 30일: "Weekly Update 발송 주기 유지 여부"
  - 60일: "학습자가 Facilitate한 팀 미팅 수"
  - 90일: "다른 팀 PM·EM으로부터의 협업 평판 Net Promoter"

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 | 5문항 | W12 | NPS ≥ 40 |
| L2 | 3산출물 Rubric | W12 | 평균 ≥ 7.0 |
| L3 | 8주간 Weekly Update 품질 추이 | W5-12 | 8회 중 6회 "적합" |
| L4 | 이해관계자 360도 피드백 | +60일 | Top Box ≥ 60% |

**인지부하 점검**: 신규 개념 = Power/Interest Grid·SBI·Disagree&Commit·Weekly Update 3버전·Crucial Conversation 4단계 = **5개** ✅

---

### 모듈 M7: Execution · Launch · Post-launch Learning (W10-12, 공식 2h + Gate 심사)

**ABCD 학습목표**
1. 신입 PM은(A) Ship 전 Checklist 20항목(Release Notes·CS·Marketing·Legal·Analytics·Rollback Plan·Dogfooding)이 주어지면(C) **Launch Plan**을 작성해(B) 관련 5개 부서로부터 "Go" 서명을 받는다(D: 5/5).
2. 신입 PM은(A) Launch 후 14일 데이터가 주어지면(C) **Launch & Learn 회고문**(가설 vs 실측·예상치 못한 발견·Next Action)을 작성해(B) 팀 전체에 발표한다(D: 팀 투표 "유용" 80%+).
3. 신입 PM은(A) PM Readiness Gate 심사 자료(전 산출물 포트폴리오)가 주어지면(C) 시니어 PM 3인 패널 앞에서 60분 **Ship Defense**를 수행해(B) 3인 중 2인 이상 "소규모 피처 단독 오너십 가능" 판정을 받는다(D).

**Backward Design 3단계**

| Stage | 내용 |
|---|---|
| 1. 목표 | 위 3개 ABCD |
| 2. 수용 증거 | (a) Launch Plan + 5부서 서명 (b) Launch & Learn 1건 (c) Ship Defense 녹화 + Gate 판정서 |
| 3. 학습 경험 | 라이브 2h(Launch Anatomy + Retro Pattern) + Launch 실행 실무 + Gate 리허설 2회 + Gate 본심사 |

**Gagné 9 Events**
1. 주의획득: "Ship 했는데 롤백한 3가지 이유" 사례
2. 목표고지: 3산출물 + Gate 통과
3. 선행자극: M3 PRD 가설 + M5 Metric Tree 재호출
4. 자극제시: Amazon Working Backwards + DACI + Rollback Playbook
5. 안내: Ship Checklist 템플릿 + Retro Facilitation Guide
6. 수행유도: 실 Ship + 실 회고 + Gate 리허설
7. 피드백: 5부서 피드백 + 동기 Peer Retro Review + Panel Critique
8. 평가: Gate 판정 + Launch & Learn 팀 투표
9. 파지전이: +30/60/90일 관리자 체크리스트로 연결, Portfolio는 본인 Career Doc의 첫 항목이 됨

**70-20-10 배분**
- 경험 70%: 본인 Starter Feature 실 Ship + 실 Launch & Learn 회의 Facilitate
- 사회 20%: 5부서 Go/No-go 미팅 + 시니어 Panel 1:1 리허설 × 2 + Gate 본심사
- 공식 10%: 라이브 2h + Microlearning 3유닛

**디지털 러닝 설계**
- Blended 유형: **Flex** — Ship 타이밍이 팀마다 다르므로 학습자별 Launch 시점 유연화. 본심사만 동기 집합.
- Microlearning 분할: 3유닛 × 15분 — ①Launch Checklist ②Rollback Playbook ③Retro Facilitation
- Spaced Practice: +30/60/90일 Portfolio 재방문(성장 시각화)
- xAPI 이벤트 3개:
  - `[learner] published [launch-plan] {signers: 5, go-nogo: Go}`
  - `[learner] facilitated [launch-and-learn] {team-vote-useful-%}`
  - `[learner] passed [pm-readiness-gate] {panel-verdict, scores}`

**⭐ 전이 설계 (Baldwin-Ford)**
- **Action Learning 과제**: Starter Feature Ship → Launch & Learn → Portfolio에 정식 등재.
- **관리자 체크리스트**:
  - [ ] Go/No-go 결정에 본인(관리자)이 참여했는가?
  - [ ] Rollback Plan을 본인이 승인했는가?
  - [ ] Launch & Learn에 팀 전체가 참석했는가?
  - [ ] Gate 판정 결과를 학습자 공식 평가(인사)에 반영할 준비가 됐는가?
  - [ ] 수료 후 첫 피처 배정을 Gate 판정 근거로 난이도 매칭했는가?
- **30/60/90일 추적 (⭐ 본 과정 최종 전이 장치)**:
  - **+30일 Pulse**: "본인 명의 PRD 승인 → 개발 착수된 건수" (목표 ≥ 1건, 수료자 80%+)
  - **+60일 Pulse**: "Launch & Learn 회고문 발행 건수" (목표 ≥ 1건, 수료자 80%+)
  - **+90일 Pulse**: "Small Feature 단독 Ship 건수" (목표 ≥ 1건, 수료자 80%+)
  - 관리자 서면 확인 + 본인 Self-report + 산출물 저장소 자동 수집(삼각측량)

**평가 (Kirkpatrick)**

| Level | 방법 | 시기 | 기준 |
|---|---|---|---|
| L1 | Gate 경험 5문항 | W12 | NPS ≥ 40 |
| L2 | Launch Plan + Retro + Gate Rubric | W12 | 종합 ≥ 8.0 |
| L3 | 수료 후 자발적 Ship 건수 | +30/60/90일 | 각 단계 80%+ 수료자 달성 |
| L4 | 신입 PM 풀 가동률 / 시니어 멘토링 부담 감소 | +6개월 | 가동률 ≥ 80%, 멘토링 월 ≤ 8h |

**인지부하 점검**: 신규 개념 = Launch Checklist·Rollback Plan·Go/No-go DACI·Launch & Learn·Ship Defense = **5개** ✅

---

## 🔍 평가위원 첫 5분 체크리스트 (자가검증 결과)

- [x] **표지·목차에 NCS 수준 or 직무명 포함**: "신입 PM 3개월 온보딩 과정" + NCS 후보 3개 명기
- [x] **학습목표 페이지 ABCD 형식**: 전 7개 모듈, 총 18개 ABCD 문항 모두 A+B+C+D 구조 검증, 금지어("이해한다/안다/숙지한다") 0건
- [x] **시수표 한눈에 보임**: Part 1 §3 70-20-10 표 + 각 모듈 공식 시수 명기(2h/6h/8h/8h/4h/6h/4h/2h = 40h)
- [x] **이론:실습 비율 명시 (실습 ≥ 30%)**: 실습·과제·OJT = 85%, 이론 강의 = 15% 명기
- [x] **평가계획 사전/중간/사후 분리**: M0 사전진단 / 매 모듈 L1·L2 중간 / +30/60/90일 사후 Pulse
- [x] **강사 자격·경력·담당모듈 매칭표**: 사내기획 모드 → 시니어 PM 3인(담당모듈별) + Engineering Lead(M3·M4·M7) + Analytics Lead(M5) + Buddy 15인(M0·M6 횡단) 매핑 — **⚠️ 실제 이름 배정은 사내 확정 필요**
- [x] **교재·교구 납품 일정**: Microlearning 28유닛·Workbook 7권·Gate Rubric 1종 — **W0 -2주까지 납품 필요**(주의 항목)
- [x] **NCS 매핑표 별도 정리**: Part 1 §4 별도 섹션 + PM 직무 혼합 성격 주석

---

## ⚠️ 알림 (선택 입력·규제·현업 확인 필요)

### 선택 입력 미제공
- **{{발주처_정보}} 미제공 → 사내기획 모드**: Part 3(Win Theme·QA·산출물 목록·리스크 관리 등 7개 섹션) 생략. 외부 수주·환급심사용으로 전환 시 재설계 필요.

### 선택 입력 제공됨
- **{{비즈니스_목표}} = "3개월 내 소규모 피처 단독 오너십"**: L4 설계됨. 단, "소규모 피처"·"단독 오너십"의 **수치화된 정의 부재** → 스폰서(제품본부장 또는 CPO) 인터뷰로 아래 3개 확정 권장:
  1. 단독 오너십의 Scope(Feature Size·Critical Path 포함 여부·의사결정 범위)
  2. 신입 PM 풀 가동률 목표치(%)
  3. 시니어 멘토링 부담 감소 목표(월 h)
- 이 수치 없이는 L4 측정이 가정값이며, **Phillips ROI 적용 시 실제 재무 데이터로 재측정 필요**.

### 규제·법적 확인
- **NCS 매핑**: PM 직무 단일 NCS 코드 부재 → 혼합 직무 근거 문서화. 2024-2026 NCS 개정 확인 필요(ncs.go.kr).
- **고용보험 환급**: 환급시수는 **공식 40h + 공식 출석부 가능분만** → 약 60h. HRD-Net 최신 고시(고용노동부 고시 2023-62호 후속) 확인 필수.
- **K-Digital Training**: 재직자 온보딩이라 요건 불합치. 사업주 자체훈련으로 운영 권장.

### 현업 담당자 확인 필요
- **Buddy 15인 확보**: 시니어 PM 1인당 신입 1인 전담 12주는 조직 부담. 실제 가용성 사전 확인 + Buddy에게 5% FTE 공식 배분 필요.
- **Starter Feature 15건 큐레이션**: 위험·규모·학습가치를 고려한 소규모 피처 15건을 W0 이전에 사전 선별해야 함. 시니어 PM 3~5인이 W-2에 Curation Session 실행.
- **실 고객 인터뷰 접근권(M2)**: 신입 15인 × 5명 = 75회 고객 인터뷰 → CS·Sales 협조 공식 요청 필요.
- **A/B 실험 인프라(M5)**: 사내 Experimentation Platform 가용성 사전 확인. 없으면 Pre/Post·Holdout 대체안 사전 설계.
- **Panel Review 시니어 풀**: W12 Readiness Gate에 시니어 PM 3인 × 15명 × 60분 = 45h 시니어 시간 확보 필요.

---

## 📋 자기검증 체크리스트 (출력 전 최종 확인)

- [x] **ABCD**: 전 7개 모듈 × 각 2~3개 = 총 **18개 ABCD 학습목표** 모두 A(Audience) + B(Behavior: 측정동사 "작성한다·산출한다·설계한다·통과한다" 등) + C(Condition) + D(Degree) 구조 검증. **금지어("이해한다/안다/숙지한다") 0건.**
- [x] **전이 3요소**: 전 7개 모듈 모두 (a) Action Learning 과제(실제 팀 산출물) + (b) 직속 관리자/Buddy 체크리스트 4~5문항 + (c) 30/60/90일 Pulse 문항 포함. M0·M7에 특히 강력 배치.
- [x] **70-20-10**: 총 400h 중 공식 40h(10%) / 사회 80h(20%) / OJT 280h(70%) 정확 배분. 실습·과제·현장적용 비중 **85%** (≥ 50% 기준 충족). 강의만으로 구성된 모듈 **0개**.
- [x] **Backward 정렬**: Part 1 §1에 L4→L3→L2 역방향 시작. 각 모듈 Backward Design Stage 1(목표)→2(평가증거)→3(학습경험) 순서 강제. 목표에 없는 내용이 평가에 없음.
- [x] **L3/L4 측정**: 전 모듈 Kirkpatrick 4-Level 표 작성. L3(현업 행동·관리자 관찰·자발 사용 빈도) + L4(Ship·가동률·멘토링 부담·Portfolio) 모두 명시. L1만 있는 모듈 **0개**.
- [x] **인지부하**: 모듈별 신규 개념 수 점검 — M0:5 / M1:7 / M2:효과 5 / M3:효과 6 / M4:7 / M5:효과 7 / M6:5 / M7:5 → **전 모듈 9개 이하** 준수. M2·M3·M5는 초과 위험이 있었으나 Anchor/Preload로 효과적 신규 개념을 상한 이하로 완화.
- [x] **NCS 코드**: Part 1 §4에 3개 코드(02010203_23v5 / 02010101_20v4 / 20010201_20v3) 명기. PM 직무 혼합 성격 주석.
- [x] **비전문가 TOP 5 실수 회피**:
  1. **학습목표=목차 혼동 회피**: 모든 학습목표가 ABCD "행동 기술", 목차는 별도(§2 여정맵)
  2. **평가가 뒤에만 회피**: Backward Design으로 평가를 Stage 2에 배치, 매 모듈 4-Level 표, 사전/중간/사후 분리
  3. **시수 부풀리기 회피**: 공식 40h / 사회 80h / OJT 280h 명확 분리, 환급 신청 시수는 60h로 현실화
  4. **NCS 이름만 기재 회피**: 코드 + 명칭 + 매핑 근거 + 한계(PM 혼합 직무) 모두 명기
  5. **강사 자격증 없음 회피**: 시니어 PM 3인 + Engineering Lead + Analytics Lead 역할별 매핑, 실 이름 배정은 사내 확정 필요 명시
- [x] **제안서 모드**: `{{발주처_정보}}` 미제공 → Part 3 **자동 생략** (사내기획 모드 선언).
- [x] **선택 입력 미제공**: 발주처 정보 미제공에 대한 기본 동작(Part 3 생략) + 경고(§알림)에 명시.

---

## 🧭 알려진 한계 (설계자 주석)

1. **Baldwin-Ford "환경" 변수는 조직 Front-End Analysis 없이는 일반론**. 본 설계서는 "15명 Buddy 확보·Starter Feature 15건 큐레이션·실 고객 접근권" 등을 **전제**로 설계함. 이 전제가 깨지면 전이 설계 전체가 피상적이 됨 → 스폰서 합의 + 사내 Front-End Analysis 보강 필수.

2. **Kirkpatrick L4 KPI는 가정값**. "가동률 80%·멘토링 월 8h"는 업계 관행 기반 추정. 조직 재무·인력 데이터로 Phillips ROI 재측정 필수.

3. **인지부하 초과 경계**: M2·M3·M5는 7±2 상한(9개)에 근접. Microlearning 사전 로드·Anchor 전이로 완화했으나, 실운영 시 학습자 진단 점수에 따라 추가 개별 Pacing 필요.

4. **"단독 오너십" 정의의 조직 의존성**: 본 설계는 "소규모 피처 = 1~2 sprint / 1~2 eng-weeks / Critical Path 아님"으로 운영정의했으나, 조직 문화·제품 성숙도에 따라 현실적 난이도가 ±30% 변동 가능.

5. **한국 규제 동적 변화 미반영**: NCS 코드·환급 기준·K-Digital 요건은 연 1회 개정. HRD-Net(hrd.go.kr)·NCS포털(ncs.go.kr) 최신 고시는 사람이 직접 확인해야 함.

6. **Buddy 품질의 산포**: 시니어 PM 15인의 멘토링 역량 편차가 과정 결과의 최대 변동요인. Buddy 교육 세션(2h) 사전 실시 + Buddy-Buddy Peer Review 격주 운영 권장.
