---
name: market-report-orchestrator
description: 증시보고서 작성 전체 워크플로우를 조율하는 오케스트레이터. "증시보고서", "시장 분석", "주식 시장 현황", "오늘 증시", "주간 증시", "월간 증시", "시장 리포트", "증시 현황 보고서", "주가 동향 보고서" 등의 요청 시 반드시 이 스킬을 사용한다. 데이터 수집(병렬) → 섹터 분석 → 보고서 작성 → 편집까지 전체 파이프라인을 실행한다. "다시 실행", "재실행", "업데이트", "수정", "보완", "이전 보고서 기반으로", "오늘 것만 다시", "섹터 분석만 다시" 같은 후속 요청도 이 스킬이 처리한다.
---

**실행 모드:** 하이브리드
- Phase 1 (데이터 수집): 서브 에이전트 병렬 실행
- Phase 2~4 (분석·작성·편집): 서브 에이전트 순차 실행

## Phase 0: 컨텍스트 확인

실행 시작 전 기존 작업 상태를 확인하여 실행 모드를 결정한다.

```
_workspace/ 디렉토리 존재 여부 확인:
├── 없음 → 초기 실행 (Phase 1부터 전체 진행)
├── 있음 + 사용자가 "부분 수정" 요청
│   └── 부분 재실행 (해당 Phase만 재호출)
└── 있음 + 새 날짜/유형 요청
    └── 새 실행 (_workspace/를 _workspace_prev/로 이동 후 Phase 1 전체 진행)
```

사용자에게 현재 실행 모드를 간략히 알린다 (예: "오늘 일간 보고서를 새로 작성합니다").

## Phase 1: 데이터 수집 (병렬)

**실행 모드:** 서브 에이전트 2개 동시 실행

`market-data-collector`와 `news-analyst`를 `run_in_background: true`로 동시에 호출한다.

에이전트 호출 시 전달할 정보:
- 보고서 기준 날짜 (예: "2026-06-26")
- 보고서 유형 (일간 / 주간 / 월간)

두 에이전트가 모두 완료되면 Phase 2로 진행한다.

**에러 처리:**
- 한 에이전트 실패 시: 성공한 에이전트의 결과로 Phase 2 진행, 실패 항목은 보고서에 명시
- 두 에이전트 모두 실패 시: 사용자에게 알리고 중단

## Phase 2: 섹터 분석 (순차)

**실행 모드:** 서브 에이전트 순차 실행

Phase 1 완료 확인 후 `sector-analyst`를 호출한다.

입력 전달: `_workspace/01_market-data.md`와 `_workspace/01_news-analysis.md` 파일 경로

**에러 처리:**
- 선행 파일 없을 시: sector-analyst가 직접 데이터 수집 후 진행

## Phase 3: 보고서 초안 작성 (순차)

**실행 모드:** 서브 에이전트 순차 실행

Phase 2 완료 확인 후 `report-writer`를 호출한다.

입력 전달:
- `_workspace/` 내 모든 파일 경로
- 보고서 유형 및 기준 날짜

**에러 처리:**
- 일부 데이터 없을 시: 가용 데이터로 작성, 누락 섹션 명시

## Phase 4: 최종 편집 (순차)

**실행 모드:** 서브 에이전트 순차 실행

Phase 3 완료 확인 후 `report-editor`를 호출한다.

입력 전달:
- `_workspace/03_report-draft.md`
- `_workspace/01_market-data.md` (교차 검증용)

최종 산출물: `market_report_{YYYY-MM-DD}.md` (프로젝트 루트)

## 데이터 흐름

```
오케스트레이터
├── [병렬] market-data-collector → _workspace/01_market-data.md
├── [병렬] news-analyst          → _workspace/01_news-analysis.md
│
├── [순차] sector-analyst        → _workspace/02_sector-analysis.md
│         (위 두 파일 참조)
│
├── [순차] report-writer         → _workspace/03_report-draft.md
│         (위 세 파일 참조)
│
└── [순차] report-editor         → market_report_{date}.md (최종)
          (draft + market-data 참조)
```

## 에이전트 호출 규칙

모든 Agent 도구 호출 시:
- `model: "opus"` 파라미터를 명시한다
- 에이전트 정의 파일을 읽어 프롬프트에 포함한다 (`.claude/agents/{name}.md`)
- 에이전트의 스킬 파일 경로도 함께 전달한다

## 완료 후 사용자에게 보고

```
✅ 증시보고서 작성 완료
- 보고서 파일: market_report_{date}.md
- 기준 날짜: {date}
- 유형: {일간/주간/월간}
- 수집 데이터: {항목 수}개 지표, {뉴스 수}개 이슈
⚠️ 주의사항: {있을 경우 — 수집 실패 항목, 검증 필요 수치 등}
```

## 테스트 시나리오

### 정상 흐름
```
사용자: "오늘 일간 증시보고서 작성해줘"
→ Phase 0: _workspace/ 없음 → 초기 실행
→ Phase 1: market-data-collector + news-analyst 병렬 실행
→ Phase 2: sector-analyst 실행
→ Phase 3: report-writer 실행
→ Phase 4: report-editor 실행
→ market_report_2026-06-26.md 생성
```

### 부분 재실행 흐름
```
사용자: "섹터 분석 부분만 다시 써줘"
→ Phase 0: _workspace/ 존재 확인 → 부분 재실행
→ Phase 2: sector-analyst만 재실행
→ Phase 3: report-writer 재실행 (섹터 결과 반영)
→ Phase 4: report-editor 재실행
→ market_report_2026-06-26.md 갱신
```

### 에러 흐름
```
Phase 1에서 market-data-collector 실패
→ news-analyst 결과만으로 Phase 2 진행
→ 보고서에 "시장 데이터 미수집" 섹션 명시
→ report-editor가 "(검증 필요)" 표기
```
