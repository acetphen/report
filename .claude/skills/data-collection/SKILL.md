---
name: data-collection
description: 증시 데이터 수집 방법을 정의하는 스킬. market-data-collector와 news-analyst 에이전트가 참조한다. 신뢰할 수 있는 금융 데이터 출처와 WebSearch/WebFetch 활용 방법을 안내한다.
---

## 데이터 수집 원칙

정확성이 생명이다. 금융 보고서의 수치 오류는 독자의 신뢰를 잃는다. 수치는 반드시 1차 출처에서 확인한다.

## 신뢰할 수 있는 데이터 출처

### 국내 지수 / 주가
- 한국거래소 정보데이터시스템: data.krx.co.kr
- 네이버 금융: finance.naver.com
- 인포스탁: infostock.co.kr

### 해외 지수
- Investing.com (한국어 지원)
- Yahoo Finance
- Bloomberg Markets

### 환율
- 서울외국환중개: smbs.co.kr
- 네이버 금융 → 환율 메뉴
- xe.com (실시간 참조용)

### 원자재
- Investing.com → 원자재
- CME Group

### 뉴스
- 연합뉴스 경제: yna.co.kr
- 한국경제: hankyung.com
- 매일경제: mk.co.kr
- 이데일리: edaily.co.kr
- Reuters (국제): reuters.com
- Bloomberg (국제): bloomberg.com

## WebSearch 검색 전략

### 지수 검색
```
"KOSPI 종가 {날짜}" 또는 "코스피 마감 {날짜}"
"S&P 500 close {날짜}"
```

### 뉴스 검색
```
"증시 마감 {날짜}" — 당일 종합 뉴스
"{섹터명} 주가 오늘" — 섹터별 이슈
"Fed {날짜} 발언" — 해외 정책 이슈
```

### WebFetch 활용
WebSearch로 URL을 찾은 후, 숫자가 중요한 경우 WebFetch로 원문 페이지를 직접 확인한다. 검색 스니펫의 수치는 맥락이 잘릴 수 있으므로 신뢰하지 않는다.

## 데이터 품질 기준

| 항목 | 기준 |
|------|------|
| 지수 데이터 | 장 마감(15:30) 이후 → 종가 사용. 장중 → 현재가 + 시각 명시 |
| 해외 데이터 | 전일 종가 기준 (시차로 인해 당일 데이터 불가 시 명시) |
| 환율 | 서울 외환시장 오후 3시 30분 고시 환율 우선 |
| 수집 실패 | 2회 재시도 후 실패 시 "수집 실패 - {이유}" 표기 |

## 수집 시 주의사항

장 마감 전 수집하는 경우 종가가 아닌 현재가임을 반드시 명시한다. 보고서 독자는 수치가 언제 기준인지 알아야 한다.
