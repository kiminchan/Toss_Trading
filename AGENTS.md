# Toss Invest Open API Agent Notes

이 프로젝트는 토스증권 Open API를 사용해 시세 수집, 시뮬레이션, 주문 전 검증, 자동 주문까지 확장하는 AI 주식 프로그램을 목표로 한다. 모든 구현은 아래 지침을 기본 전제로 삼는다.

투자 정책과 매매 판단 기준은 `TRADING_POLICY.md`를 마스터 문서로 삼는다. 전략, Hard Gate, 점수 산식, 포지션 사이징, 부분매수/부분매도, paper trading 기준을 구현할 때는 이 문서를 먼저 확인한다.

## Project Goal

- 궁극적인 목표는 국내(KR) 및 미국(US) 주식 데이터를 기반으로 전략을 검증하고, 충분히 검증된 전략만 제한된 조건에서 자동 매매로 연결하는 것이다.
- 수익률 예측은 항상 확률적 추정으로 다룬다. 일정 수익을 보장하는 표현이나 구현 가정을 두지 않는다.
- 실제 주문 기능은 기본값을 `paper/simulation` 모드로 두고, 실계좌 주문은 사용자의 명시적 승인과 별도 설정 없이는 활성화하지 않는다.
- 전략 성능은 백테스트, 워크포워드 테스트, 수수료/세금/슬리피지 반영, 최대낙폭, 승률, 손익비, 거래 빈도, 체결 가능성까지 함께 평가한다.

## Official Documentation Sources

- Human docs: `https://developers.tossinvest.com/docs`
- LLM entrypoint: `https://developers.tossinvest.com/llms.txt`
- Overview Markdown: `https://openapi.tossinvest.com/openapi-docs/overview.md`
- API reference Markdown: `https://openapi.tossinvest.com/openapi-docs/latest/api-reference/README.md`
- Canonical OpenAPI JSON: `https://openapi.tossinvest.com/openapi-docs/latest/openapi.json`
- Base API server: `https://openapi.tossinvest.com`
- 확인일: 2026-06-25
- 확인한 OpenAPI version: `1.1.5`

구현 전에는 위 공식 문서를 다시 확인한다. 특히 주문, 인증, rate limit, 에러 코드는 바뀔 수 있으므로 코드 생성 시 OpenAPI JSON을 최종 source of truth로 본다.

## Authentication

- 모든 API는 OAuth 2.0 Client Credentials Grant로 발급받은 access token을 사용한다.
- 토큰 발급:
  - `POST /oauth2/token`
  - `Content-Type: application/x-www-form-urlencoded`
  - body: `grant_type=client_credentials`, `client_id`, `client_secret`
  - token endpoint 자체는 `Authorization` 헤더가 필요 없다.
- 발급받은 토큰은 모든 API 호출에 `Authorization: Bearer {access_token}` 형태로 보낸다.
- refresh token은 제공되지 않는다. 만료 시 같은 endpoint로 재발급한다.
- client당 유효한 access token은 1개다. 새 토큰 발급 시 이전 토큰은 즉시 무효화된다.
- `client_secret`은 서버 측 환경 변수나 안전한 secret store에만 둔다. 로그, 프론트엔드, 저장소에 노출하지 않는다.

## Account Header

계좌, 자산, 주문 관련 API는 access token 외에 `X-Tossinvest-Account` 헤더가 필요하다.

- 먼저 `GET /api/v1/accounts`를 호출해 `accountSeq`를 얻는다.
- `X-Tossinvest-Account: {accountSeq}`를 보낼 API:
  - `GET /api/v1/holdings`
  - `POST /api/v1/orders`
  - `POST /api/v1/orders/{orderId}/modify`
  - `POST /api/v1/orders/{orderId}/cancel`
  - `GET /api/v1/orders`
  - `GET /api/v1/orders/{orderId}`
  - `GET /api/v1/buying-power`
  - `GET /api/v1/sellable-quantity`
  - `GET /api/v1/commissions`

## Endpoint Map

### Auth

| Method | Path | Purpose | Rate group |
| --- | --- | --- | --- |
| `POST` | `/oauth2/token` | OAuth2 access token 발급 | `AUTH` |

### Market Data

토큰만 필요하며 계좌 헤더는 필요 없다.

| Method | Path | Purpose | Notes | Rate group |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/orderbook` | 호가 조회 | `symbol` 필수 | `MARKET_DATA` |
| `GET` | `/api/v1/prices` | 현재가 조회 | `symbols` 최대 200개, comma-separated | `MARKET_DATA` |
| `GET` | `/api/v1/trades` | 당일 최근 체결 조회 | `symbol` 필수, `count` 최대 50 | `MARKET_DATA` |
| `GET` | `/api/v1/price-limits` | 상/하한가 조회 | `symbol` 필수 | `MARKET_DATA` |
| `GET` | `/api/v1/candles` | 캔들 조회 | `interval`은 `1m` 또는 `1d`, `count` 최대 200, `before`로 페이지네이션 | `MARKET_DATA_CHART` |

### Stock Info

토큰만 필요하며 계좌 헤더는 필요 없다.

| Method | Path | Purpose | Notes | Rate group |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/stocks` | 종목 기본 정보 조회 | `symbols` 최대 200개 | `STOCK` |
| `GET` | `/api/v1/stocks/{symbol}/warnings` | 매수 유의사항 조회 | 정리매매, 단기과열, 투자경고/위험, VI, 신주인수권 등 | `STOCK` |

### Market Info

토큰만 필요하며 계좌 헤더는 필요 없다.

| Method | Path | Purpose | Notes | Rate group |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/exchange-rate` | KRW/USD 환율 조회 | 1분 주기 참고용 표시 환율, 실제 주문 환율과 다를 수 있음 | `MARKET_INFO` |
| `GET` | `/api/v1/market-calendar/KR` | 국내 장 운영 정보 | KRX+NXT 통합 모드, KST 기준 | `MARKET_INFO` |
| `GET` | `/api/v1/market-calendar/US` | 미국 장 운영 정보 | day/pre/regular/after market 세션, KST 기준 | `MARKET_INFO` |

### Account And Asset

| Method | Path | Purpose | Notes | Rate group |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/accounts` | 계좌 목록 조회 | 현재는 `BROKERAGE` 계좌만 반환, accountSeq 확보 진입점 | `ACCOUNT` |
| `GET` | `/api/v1/holdings` | 보유 주식 조회 | KR/US 주식만, `symbol`로 선택 필터 가능 | `ASSET` |

### Order

실제 계좌에 영향을 주는 API다. 항상 주문 전 검증과 리스크 체크를 통과해야 한다.

| Method | Path | Purpose | Rate group |
| --- | --- | --- | --- |
| `POST` | `/api/v1/orders` | 주문 생성 | `ORDER` |
| `POST` | `/api/v1/orders/{orderId}/modify` | 주문 정정 | `ORDER` |
| `POST` | `/api/v1/orders/{orderId}/cancel` | 주문 취소 | `ORDER` |

### Order History And Order Info

| Method | Path | Purpose | Notes | Rate group |
| --- | --- | --- | --- | --- |
| `GET` | `/api/v1/orders` | 주문 목록 조회 | `status=OPEN` 또는 `CLOSED`; `OPEN`은 대기 주문 전량 반환 | `ORDER_HISTORY` |
| `GET` | `/api/v1/orders/{orderId}` | 주문 상세 조회 | 모든 상태의 주문 조회 가능 | `ORDER_HISTORY` |
| `GET` | `/api/v1/buying-power` | 매수 가능 금액 조회 | `currency=KRW` 또는 `USD`; 미수 제외 현금 기반 | `ORDER_INFO` |
| `GET` | `/api/v1/sellable-quantity` | 판매 가능 수량 조회 | `symbol` 필수 | `ORDER_INFO` |
| `GET` | `/api/v1/commissions` | 매매 수수료 조회 | 시장별 수수료율 | `ORDER_INFO` |

## Symbols And Markets

- KR 주식 심볼: 6자리 숫자, 예: `005930`.
- US 주식 심볼: 영문 티커, 예: `AAPL`.
- 심볼 파라미터는 영문 대/소문자, 숫자, `.`, `-`, comma 구분만 허용되는 형태로 다룬다.
- 국내/미국 시장은 주문 가능 시간, 소수 수량 허용 여부, 가격 자릿수, 통화, 결제일이 다르므로 market-aware 로직을 둔다.

## Order Request Rules

`POST /api/v1/orders` 요청 모델 핵심 필드:

- `clientOrderId`: 선택. 멱등성 키로 사용된다. 최대 36자, 영숫자 및 `-`, `_` 허용. 10분간 유효하며 같은 값 재요청 시 이전 주문 결과를 재반환한다.
- `symbol`: 주문 종목.
- `side`: `BUY` 또는 `SELL`.
- `orderType`: `LIMIT` 또는 `MARKET`.
- `timeInForce`: 미전달 시 `DAY`. `CLS`는 현재 미국 주식 + `LIMIT` 조합만 지원한다.
- `quantity`: 수량 기반 주문. 기본적으로 양의 정수. 소수점 수량은 미국 주식 `MARKET` + `SELL`에서만 허용되며 정규장 시간에만 가능하다.
- `price`: `LIMIT` 주문에서 필수. `MARKET` 주문에서는 보내면 안 된다.
- `orderAmount`: 금액 기반 주문. US `MARKET` 전용이며 `quantity`와 동시에 보내면 안 된다. 정규장 시간에만 가능하다.
- `confirmHighValueOrder`: 1억원 이상 주문 시 `true` 필요. 기본값은 `false`.

주문 생성 시 `quantity`와 `orderAmount` 중 정확히 하나만 사용한다.

## Modify And Cancel Rules

- `POST /api/v1/orders/{orderId}/modify`
  - `orderType` 필수.
  - KR 주식: `quantity` 필수, 양의 정수만 허용.
  - US 주식: `quantity` 제공 불가. 가격 변경만 지원한다.
  - `LIMIT`: `price` 필수.
  - `MARKET`: `price` 전달 불가.
  - 30억원 이상 주문은 `confirmHighValueOrder`와 무관하게 `422 max-order-amount-exceeded`.
- `POST /api/v1/orders/{orderId}/cancel`
  - 이미 체결된 주문은 취소할 수 없다.
  - 취소/정정 결과로 반환되는 `orderId`는 원주문과 다를 수 있으므로 주문 추적 테이블에서 관계를 관리한다.

## Order State Handling

- `GET /api/v1/orders?status=OPEN`은 진행 중 주문 그룹을 반환한다.
  - 세부 상태 예: `PENDING`, `PARTIAL_FILLED`, `PENDING_CANCEL`, `PENDING_REPLACE`.
- `GET /api/v1/orders?status=CLOSED`는 종료 주문 그룹을 반환한다.
  - 세부 상태 예: `FILLED`, `CANCELED`, `REJECTED`, `REPLACED`, `CANCEL_REJECTED`, `REPLACE_REJECTED`.
- 클라이언트는 문서에 없는 unknown status code가 추가되어도 장애가 나지 않도록 방어적으로 구현한다.
- 주문 생성 후에는 반드시 주문 상세 조회로 실제 상태와 체결 수량, 평균 체결가, 수수료, 세금, 결제 예정일을 확인한다.

## Rate Limits

Rate limit은 client x API group 단위다. 응답 헤더를 읽어 동적으로 조절한다.

| Rate group | Limit |
| --- | --- |
| `AUTH` | 5 TPS |
| `ACCOUNT` | 1 TPS |
| `ASSET` | 5 TPS |
| `STOCK` | 5 TPS |
| `MARKET_INFO` | 3 TPS |
| `MARKET_DATA` | 10 TPS |
| `MARKET_DATA_CHART` | 5 TPS |
| `ORDER` | 6 TPS, 09:00-09:10 KST는 3 TPS |
| `ORDER_HISTORY` | 5 TPS |
| `ORDER_INFO` | 6 TPS, 09:00-09:10 KST는 3 TPS |

사용할 응답 헤더:

- `X-RateLimit-Limit`
- `X-RateLimit-Remaining`
- `X-RateLimit-Reset`
- `Retry-After`는 429 응답에 포함된다.

429 수신 시 `Retry-After`만큼 대기하고, exponential backoff와 jitter를 적용한다.

## Error Model

일반 API 에러는 다음 envelope 형태다.

```json
{
  "error": {
    "requestId": "01HXYZABCDEFG123456789",
    "code": "invalid-request",
    "message": "주문 방향이 올바르지 않습니다.",
    "data": {
      "field": "side",
      "allowedValues": ["BUY", "SELL"]
    }
  }
}
```

- 장애 분석을 위해 `error.requestId`, 응답 헤더 `X-Request-Id`, 필요 시 `cf-ray`를 로그에 남긴다.
- token endpoint의 에러는 OAuth2 표준 형식이므로 일반 API envelope과 다르게 처리한다.
- 주요 에러:
  - `invalid-token`, `expired-token`: 토큰 재발급 후 재시도 가능.
  - `account-header-required`, `account-not-found`: accountSeq와 헤더 확인.
  - `insufficient-buying-power`: 주문 차단.
  - `order-hours-closed`: 장 운영 시간 확인.
  - `stock-restricted`: 종목 경고/거래 제한 확인.
  - `price-out-of-range`, `invalid-tick-size` 계열: 가격/호가 단위 재검증.
  - `opposite-pending-order-exists`: 반대 방향 미체결 주문 확인.
  - `confirm-high-value-required`: 사용자 확인 없이는 자동으로 true 처리하지 않는다.

## Trading Bot Safety Defaults

- 기본 실행 모드는 `simulation`이다.
- 실거래 모드는 별도 설정값, 사용자 확인, 주문 금액/수량 상한, 종목 whitelist, 장시간 확인, 주문 전 dry-run 로그가 모두 있어야 한다.
- 주문 전 체크 순서:
  1. 최신 시세와 캔들 데이터 수집.
  2. 종목 기본 정보와 매수 유의사항 확인.
  3. 시장 캘린더로 주문 가능 시간 확인.
  4. 보유 수량, 매수 가능 금액, 판매 가능 수량, 수수료 조회.
  5. 전략의 주문 의사결정 사유와 리스크 한도 기록.
  6. `clientOrderId` 생성 후 주문 생성.
  7. 주문 상세 조회로 접수/체결/거부 상태 확인.
- 시장가 주문은 슬리피지 위험이 크므로 기본적으로 제한하거나 별도 상한을 둔다.
- 1회 주문 금액, 1일 총 주문 금액, 종목별 비중, 전체 포트폴리오 손실 한도, 일중 손실 한도를 코드와 설정 양쪽에서 관리한다.
- 동일 종목에 반대 방향 미체결 주문이 있는지 확인한 뒤 주문한다.
- `confirmHighValueOrder=true`는 사용자의 명시적 승인 없이 자동 설정하지 않는다.

## Simulation And Evaluation

- 백테스트는 최소한 다음 비용을 반영한다: 수수료, 세금, 환율, 슬리피지, 호가 단위, 거래 가능 시간, 체결 실패 가능성.
- 분봉/일봉 캔들은 `GET /api/v1/candles`의 `count<=200` 제약과 `before` 페이지네이션을 고려해 수집한다.
- 실거래 전 paper trading에서 실제 API 시세와 동일한 의사결정 파이프라인을 사용한다.
- 모델 평가는 단순 수익률뿐 아니라 최대낙폭, 변동성, 샤프 비율, 거래당 기대값, turnover, 데이터 누수 여부를 함께 본다.
- 과최적화를 피하기 위해 학습/검증/실전 기간을 분리하고, 워크포워드 검증을 우선한다.

## Implementation Preferences

- API client는 인증, rate limiting, retry, error parsing, account header 주입을 공통 모듈로 분리한다.
- 금액과 수량은 float 대신 decimal 타입으로 처리한다.
- 모든 주문 요청/응답은 감사 로그로 남기되 secret과 access token은 마스킹한다.
- 외부 API 스키마는 가능하면 OpenAPI JSON에서 생성하거나 검증한다.
- 테스트에서는 실제 주문 endpoint를 mock 처리하고, live 주문 테스트는 별도 opt-in 플래그 없이는 실행하지 않는다.
