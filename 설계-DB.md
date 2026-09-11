# 설계 — DB · API · 기술 상세

## 서비스 흐름
```
[뉴스 축]  뉴스 수집 → 감정·종목 매핑 → AI 요약·시장의미 → 저장 → 화면
[지표 축]  지표 수집 → 주가와 대조 → 과거 통계 집계 → 저장 → 시각화
매일 스케줄러가 자동 수집
```

---

## DB 설계 (관계형)
```
users            사용자
news             뉴스 (제목·출처·발행일·요약·감정)
stocks           종목 (티커·이름·업종)
news_stocks      뉴스↔종목 연결 (news_id + stock_id + 관련도)   ← N:M 다대다
indicators       경제지표 발표 (이름·발표일·예상치·실제치)
prices           주가 시계열 (stock_id + date + 종가·변동률)
```

### 관계
```
news ──< news_stocks >── stocks     (뉴스 N : 종목 N)
stocks ──< prices                   (종목 → 주가 시계열)
indicators(발표) ↔ prices(그날 반응) 를 날짜로 연결·집계
```

> `news_stocks` 다대다 + `prices` 시계열 = 관계형 DB 의 핵심 요소를 모두 사용.

---

## 예상 API
```
GET  /api/news                오늘의 뉴스 (요약·감정·관련 종목)
GET  /api/news/{id}           뉴스 상세 (시장 의미)
GET  /api/indicators          지표 목록·발표 일정
GET  /api/indicators/{name}   지표 상세 (예상치·실제치·주가 반응)
GET  /api/indicators/{name}/stats   과거 발표 통계
GET  /api/stocks/{ticker}     종목 상세 (주가·관련 뉴스)
```

> FastAPI `/docs` 로 API 문서 자동 생성 → 프론트와 규격 공유.

---

## 데이터 소스 (전부 무료)
| 종류 | 소스 | 비고 |
|---|---|---|
| 뉴스 | Alpha Vantage NEWS_SENTIMENT | 뉴스 + 감정 + 관련 종목·관련도 제공 |
| 경제지표 | FRED API | CPI·금리·실업률 등 (미국) |
| 주가 | yfinance | 야후 파이낸스 |

---

## 기술 스택
```
프론트엔드    React · 차트(recharts 등)
백엔드       Python · FastAPI · pandas
AI          LLM API (요약·시장 의미 문장화)
DB          SQLite → PostgreSQL
스케줄러      cron / systemd timer (매일 자동 수집)
인프라       맥 미니(RHEL) · Tailscale · nginx · 24시간 · 백업
```
