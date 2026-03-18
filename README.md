# US ETF Screener v1

미국 ETF를 수익률/수수료/거래대금/AUM 기준으로 비교하는 웹 앱입니다.

## 주요 기능

- ETF 테이블: 검색, 정렬, 필터
- 종합점수: 수익률(40) + 수수료(25) + 유동성(20) + AUM(15)
- 시뮬레이션 추천: 자본금/기간 입력 시 기대값/중간값/보수적/낙관적 각각 최적 ETF 비중과 5년 결과 표시
- 운용 제안: 시뮬레이션 하방폭 기준으로 구매시기/일괄·분할/리밸런싱 주기 자동 제안
- 극단값 완화: 5~95 백분위 클리핑
- 결측치 처리: `insufficient_data`
- 상세 비교: 최대 3개 ETF
- API:
  - `GET /api/etfs/latest`
  - `GET /api/etfs/compare?isin=...&isin=...`

## 최신값 자동갱신 (Yahoo Finance)

### 1) 파이프라인 의존성 설치

```bash
pip install -r scripts/requirements-pipeline.txt
```

### 2) 최신 데이터 수집 실행

```bash
npm run pipeline:daily
```

디버그 모드:

```bash
npm run pipeline:debug
```

429 완화/속도 튜닝(선택):

```bash
YF_CACHE_TTL_SEC=43200 YF_MAX_RETRIES=2 npm run pipeline:daily
```

- `YF_CACHE_TTL_SEC`: Yahoo 차트 응답 캐시 TTL(초)
- `YF_MAX_RETRIES`: 429/네트워크 오류 시 재시도 횟수

실행 결과:
- `data/etfs.latest.json` 갱신
- 기준 종목 목록: `data/us_etf_universe.json`
- 보조 메타(수동): `data/etfs.manual.json`

주의:
- 내부 필드명(`avgDailyTradingValueMkrw`, `aumBkrw`)은 기존 스키마 호환을 위해 유지했습니다.
- 미국 버전에서는 단위가 각각 `백만 USD`입니다.
- 백테스트(5년 월별)는 요청 안정성을 위해 `종합점수 상위 10개(+카테고리 보완)` 종목에만 수행합니다.

## 웹 실행

```bash
npm install
npm run dev
```

브라우저: `http://localhost:3000`

## 정적 대안 실행 (Node 제약 시)

```bash
python -m http.server 8080
```

브라우저: `http://localhost:8080/static-app/`

## Vercel 배포 (링크 공유)

1. GitHub에 이 프로젝트를 push
2. Vercel에서 해당 repo import
3. `Deploy` 실행

기본 설정은 `vercel.json`에 포함되어 있습니다.

데이터 최신화 반영:
- 로컬에서 `npm run pipeline:daily` 실행
- `data/etfs.latest.json` 커밋/푸시
- Vercel 자동 재배포
