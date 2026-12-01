# 05. 심사 기준

출처: Official Rules §12. 각 단계 점수는 **다음 단계로 이월되지 않고** 매 단계 최신 자료로 재평가됨.
심사에 자동화 도구(AI 요약 등)가 보조로 쓰일 수 있으나 진출 결정에는 사람 심사 포함.

## Stage 1 — 신청서 채점 (상위 30팀 진출)

### Student Startup 채점표 (100점) ← 우리 팀

| 항목 | 배점 | 평가 내용 |
|---|---|---|
| Business & Startup Profile | 25 | 프로젝트 단계, 예정 비즈니스 모델, 투자 현황 |
| **Product & Technical Approach** | **40** | **고객 검증, 기술 진척도, 클라우드·AI 서비스 활용, Azure 프로덕션 성숙도** |
| Team & Execution Potential | 20 | 창업팀 구성, 스타트업에 대한 헌신도 |
| Problem & Market Opportunity | 15 | 사용자/고객 보유 여부, 문제와 타깃 고객 정의의 명확성 |

※ PDF 표 레이아웃이 깨져 있어 항목-설명 매칭은 내용상 추정. 배점 순서(25/40/20/15)는 원문 그대로.

→ **가장 큰 배점은 "실제로 Azure에서 돌아가는 제품 + 고객 검증"**. 아이디어만으로는 불리.

### 참고: 일반 카테고리 채점표 (Startup 100 + Category 100 = 200점)

- Startup Criterion: Business & Startup Profile 40 (단계·투자·**유료 고객 수**) / Product & Technical 30 (클라우드, AI 사용 여부, 사용 모델) / Problem & Market 20 / Team 10
- Category Criterion: Business Profile 25 (투자자·누적 투자금) / Product Deployment 35 (배포 확장성, Azure 상용 준비도, 예상 클라우드·AI 소비) / Market & Commercial 40 (예상 ARR, 계약 규모, 영업 효율)

## Stage 2 — 전문가 심사 (상위 10팀 진출, 100점)

| 기준 | 자료 | 배점 |
|---|---|---|
| Business readiness | 피치덱 | 20 |
| Business readiness | 데모 영상 (2~3분) | 15 |
| Technical excellence | Azure 아키텍처 다이어그램/기술 개요 | 20 |
| Technical excellence | 프로덕션 아키텍처 답변 | 20 |
| Customer value | 고객 차별화 답변 | 10 |
| Customer value | Microsoft 성장 연계 답변 | 15 |

## Stage 3 — 라이브 인터뷰 (채점 없음)

- 피치 + 제품 시연 + 질의응답, **영어**, 녹화
- 패널: 산업·엔터프라이즈 영업·기술·투자 관계자
- 질문은 Stage 4 기준 주제(아래)에서 나옴 → 녹화본이 Stage 4 채점 자료

## Stage 4 — 최종 심사 (100점, 4개 기준 × 25점)

**Student Startup 팀도 동일 기준으로 채점됨** (학생상 = Student Startup 중 Stage 4 최고점).

| 기준 (각 25점) | 세부 항목 (각 6~7점) |
|---|---|
| **Enterprise customer validation** | 도입 가능성(첫 접촉→프로덕션 도입 경로, 구매 결정자), 측정 가능한 성과(도입 전후 지표), 고객 레퍼런스(연락 가능한 실제 고객), 리텐션(최근 12개월 NRR, 이탈 사례) |
| **Investability** | 시장 기회(bottom-up 3년 SOM), 트랙션(최근 6개월 월별 핵심 지표), 투자 준비도(필요 자금·사용처·마일스톤·런웨이), 확장성·방어력(경쟁사가 따라해도 남는 우위, 유닛 이코노믹스) |
| **Technical excellence** | Azure 프로덕션 워크로드(서비스 구성 근거, 실제 사용량), 신뢰성·운영 성숙도(장애 대응 사례, 복구 시간, SLO), 보안(인증·접근제어·암호화·테넌트 격리·**프롬프트 인젝션 방어**·유해 출력 통제), 확장성·배포(10배 사용자 시 병목, 사용자당 클라우드 비용, 롤백) |
| **Customer value** | 고객 문제와 긴급성(현재 대안·비용·이번 예산 주기에 사야 할 이유), 산업 적합성(사용자·구매자·예산 주인), GTM 적합성(채널, 파일럿→유료 전환율), 엔터프라이즈 영업 가능성(챔피언→결재자 경로) |

동점 시 우선순위 (Top 20 선정): Technical excellence → Customer value → Enterprise customer validation → Investability

## 우리 팀에 주는 시사점

1. **실제 사용자/고객**이 점수의 핵심. 지금부터 파일럿 사용자(가능하면 기관·기업) 확보와 사용 지표 기록 시작
2. Stage 4는 엔터프라이즈·B2B 기준 → 학생 팀이라도 "누가 돈을 내는가(구매자)"를 명확히. B2B/B2B2C 아이템이 유리
3. 월별 지표(사용자 수, 리텐션 등)를 **6개월치** 요구 → 늦어도 1월부터 데이터 축적
4. 기술 심사는 "Azure에 실제 배포된 프로덕션"을 봄: 모니터링, 장애 대응 기록, 보안(특히 LLM 프롬프트 인젝션 대응)을 문서화
5. 모든 주장은 **근거(숫자·날짜·출처)** 와 함께. 추정치와 실측치를 구분해서 표기
