---
title: 분산 트레이싱
description: OpenTelemetry, W3C Trace Context, span 트리, 샘플링 전략, 오버헤드 예산
---

# 분산 트레이싱

분산 트레이싱은 **"한 요청이 여러 서비스를 거치며 어디에 얼마의 시간을 썼는가"** 를 보여주는 도구입니다. 메트릭이 집계된 통계라면, 트레이스는 **단일 요청의 여정을 인과 관계로 따라가는 X-ray**입니다. 마이크로서비스와 비동기 처리가 흔해진 현대 백엔드에서 트레이스 없이는 성능 문제를 사실상 진단할 수 없습니다.

## 왜 이게 중요한가

마이크로서비스 환경에서 "주문 API가 2초 걸린다"는 리포트가 올라오면 신입은 당황합니다. 로그를 뒤져도 어느 서비스의 어느 함수가 느린지 알 수 없고, 메트릭의 p99는 오른 것만 보여줄 뿐 원인을 특정하지 못합니다. 트레이스는 이 상황에서 **"gateway 10ms → order 40ms → payment 1,800ms → external bank API 1,780ms"** 같은 breakdown을 한 화면에 보여줍니다. 병목이 즉시 드러납니다.

## 기본 개념 — Trace, Span, Context

```mermaid
graph TD
    T[Trace]
    T --> S1[Span: gateway]
    S1 --> S2[Span: order-service]
    S2 --> S3[Span: payment-service]
    S2 --> S4[Span: db-query]
    S3 --> S5[Span: external-bank-api]
```

| 용어 | 정의 |
|------|------|
| **Trace** | 한 요청이 시스템을 통과한 전체 여정. 고유 `trace_id`로 식별 |
| **Span** | 트레이스의 단일 작업 단위 (HTTP 호출, DB 쿼리, 함수 실행 등) |
| **Parent / Child** | Span 간 부모-자식 관계. 트리 구조를 이룸 |
| **Context** | `trace_id` + `span_id`를 서비스 간에 전달하는 수단 |

### Span의 내용

하나의 span이 담는 것:

- `trace_id`, `span_id`, `parent_span_id`
- 이름 (예: `POST /orders`, `SELECT users by email`)
- 시작·종료 시간 → duration
- 상태 (OK / ERROR)
- 속성(attributes) — key/value 태그 (예: `http.method=POST`, `db.system=postgres`)
- 이벤트(events) — span 내부의 시점 기록 (예: "cache miss", "retry")

## OpenTelemetry — 표준을 따르라

OpenTelemetry(OTel)는 트레이싱·메트릭·로그를 통합하는 CNCF 표준입니다. 이전의 OpenTracing·OpenCensus가 합쳐진 결과물이고, **언어 SDK와 백엔드 선택을 분리**합니다.

```mermaid
graph LR
    APP[Application<br/>with OTel SDK] --> COL[OTel Collector]
    COL --> J[Backend A]
    COL --> Z[Backend B]
    COL --> T[Backend C]
```

- **SDK는 애플리케이션에 OpenTelemetry를 한 번 붙이면**, 백엔드(Jaeger, Zipkin, Tempo, 상용 APM 등)는 **수집기(Collector) 설정으로 교체** 가능합니다.
- 이로써 특정 벤더 종속을 피합니다.

!!! tip "프레임워크 자동 계측을 먼저 쓰세요"
    대부분의 웹 프레임워크·HTTP 클라이언트·DB 드라이버에 대해 OTel은 **자동 계측(auto-instrumentation)** 을 제공합니다. 처음에는 자동 계측으로 80% 커버리지를 얻고, 중요한 비즈니스 구간만 **수동 span**을 추가하세요.

## W3C Trace Context — 헤더 전파 표준

서비스 간 트레이스를 잇기 위해 HTTP 헤더로 context를 전달합니다. W3C가 2020년 표준화했습니다.

### 주요 헤더

| 헤더 | 예시 값 | 의미 |
|------|---------|------|
| `traceparent` | `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01` | version-trace_id-parent_span_id-flags |
| `tracestate` | `vendor=...` | 벤더별 확장 정보 |

### 호출 체인에서의 전파

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as Order
    participant P as Payment

    C->>G: POST /orders (no trace)
    Note over G: generate trace_id + span_id(A)
    G->>O: traceparent=...A-01
    Note over O: create span B (parent=A)
    O->>P: traceparent=...B-01
    Note over P: create span C (parent=B)
    P-->>O: response
    O-->>G: response
    G-->>C: response
```

**gateway가 루트 span을 생성**하고, 이후 호출마다 `parent_span_id`가 전 서비스의 span_id로 이어집니다. 결과적으로 하나의 트리가 만들어집니다.

!!! warning "헤더를 propagate 안 하면 트레이스가 끊어진다"
    내부에서 만든 HTTP 클라이언트가 트레이스 헤더를 전달하지 않으면, 다음 서비스는 새 trace_id를 생성해 **두 개의 끊어진 트레이스**가 됩니다. OTel SDK가 기본 제공하는 HTTP 클라이언트 계측을 쓰거나, 커스텀 클라이언트에서 헤더를 직접 넘기세요.

## 샘플링 — Head vs Tail

모든 요청을 트레이스로 남기면 저장 비용과 네트워크 오버헤드가 커집니다. 샘플링으로 **일부만 기록**합니다.

### Head-based Sampling

**요청 시작 시점에** 이 트레이스를 기록할지 말지 결정. 빠르지만, 흥미로운 트레이스(에러·느린 요청)를 놓칠 수 있음.

```text
# 고정 비율
sample_rate = 0.05   # 5%
```

### Tail-based Sampling

**트레이스가 끝난 후에** 기록 여부 결정. 예: 에러가 있었거나 duration이 2초 넘는 트레이스만 저장. 더 가치 있는 데이터를 얻지만, Collector가 **메모리에 트레이스를 버퍼링**해야 하므로 복잡해집니다.

### 권장 조합

| 상황 | 샘플링 |
|------|--------|
| 평시 일반 요청 | Head-based 1~10% |
| 에러 응답(5xx) | 100% 강제 |
| 느린 요청 (duration > 2s) | 100% 강제 (tail) |
| 결제 등 중요 경로 | 100% |
| Debug·임시 조사 | 임시 100% (제한 시간) |

!!! tip "샘플링은 trace_id에 기반해 결정적으로"
    한 트레이스의 한 span만 기록되고 나머지는 누락되면 트리가 의미 없습니다. 샘플링 결정은 루트에서 한 번 내리고, **모든 하위 서비스에 flag로 전파**합니다 (`traceparent`의 마지막 `-01` 비트가 "기록함" 표시).

## 백엔드에서 마주치는 전형 활용

### 1. "왜 이 요청이 2초 걸렸나" — span breakdown

트레이스 뷰어에서 아래처럼 보입니다.

```text
POST /orders                              2,010 ms
├── validate-input                            5 ms
├── db: SELECT user                          12 ms
├── call payment-service                 1,950 ms  ← 병목!
│   ├── db: INSERT payment                   20 ms
│   └── HTTP: external-bank-api          1,920 ms  ← 원인
└── emit order.placed event                  40 ms
```

1,950ms 중 1,920ms가 외부 은행 API — 원인이 외부에 있습니다. 메트릭에서는 "payment 느림"까지만 보이지만 트레이스는 한 단계 더 깊이 들어갑니다.

### 2. N+1 감지 — child span 수

```text
GET /users/:id/orders                       800 ms
├── db: SELECT user                         10 ms
├── db: SELECT order (1 of 150)              5 ms
├── db: SELECT order (2 of 150)              5 ms
├── ...
└── db: SELECT order (150 of 150)            5 ms
```

child span이 150개 찍혀 있으면 N+1입니다. 하나의 IN 쿼리 또는 batch load로 해결.

### 3. 외부 API 캐스케이드

```text
POST /checkout                            3,200 ms
├── inventory-service                       200 ms
├── pricing-service                         150 ms
├── tax-service                             180 ms
├── shipping-service                        250 ms
├── payment-service                       2,100 ms  ← 이것만 느림
└── notification-service                    120 ms
```

어느 하나의 외부 의존이 전체 지연을 지배함을 시각적으로 확인.

### 4. 비동기 플로우 — 메시지 큐 건너기

트레이스는 HTTP에만 국한되지 않습니다. 메시지 큐 발행 시 trace context를 메시지 속성에 넣어 전파하면, **큐 너머 소비자까지 같은 트레이스**로 이어집니다.

```mermaid
sequenceDiagram
    participant A as Producer
    participant Q as Queue
    participant B as Consumer

    A->>A: span: handle request
    A->>Q: publish (with trace_context)
    Q-->>B: deliver (trace_context preserved)
    B->>B: span: process (parent=A)
```

## Span 설계 가이드

모든 함수 호출을 span으로 만들면 **span 수가 폭발**하고 의미가 희석됩니다. 다음 기준으로 선별하세요.

### Span을 만들 것

- HTTP 요청 진입 (루트 span)
- 외부 HTTP 호출
- DB 쿼리
- 캐시 조회 (상위 레벨)
- 메시지 발행/소비
- 의미 있는 비즈니스 단계 (예: `validate-order`, `apply-discount`)

### Span을 만들지 말 것

- 순수 계산 함수 (빠름, 컨텍스트 전달만으로 복잡도 증가)
- getter/setter
- 단순 필터·매핑

### Span 속성 추가

```text
span.setAttribute("http.method", "POST")
span.setAttribute("http.route", "/orders")
span.setAttribute("db.system", "postgres")
span.setAttribute("db.statement", "SELECT ... FROM orders")
span.setAttribute("messaging.system", "kafka")
span.setAttribute("order.amount_cents", 12900)
```

!!! warning "span 속성에 PII를 넣지 마세요"
    로그와 똑같이, span attributes에도 개인정보·토큰을 넣지 않습니다. 트레이스 저장소도 동일한 규제를 받습니다.

## 오버헤드 예산

트레이싱은 공짜가 아닙니다. 일반적인 오버헤드:

| 항목 | 추가 비용 |
|------|-----------|
| CPU | 1~5% (자동 계측 기준) |
| 메모리 | span 버퍼링 (수 MB~수십 MB) |
| 네트워크 (collector로 export) | 샘플링률에 비례 |
| 저장 | 샘플링률에 비례 |

### 비용 통제 방법

- 샘플링 비율을 **1~10%** 로 유지 (에러·느린 요청은 강제 기록)
- 고카디널리티 속성(`user_id`, `session_id`)은 **span에만**, 검색 인덱스에는 넣지 않음
- Collector에서 **배치 전송** (초당 수백 span을 묶어서)
- 필요 없는 자동 계측 비활성화 (예: 모든 Redis GET까지 span화하지 않음)

!!! danger "샘플링 100%로 두고 잊어버린 서비스"
    신입이 디버깅용으로 샘플링을 100%로 설정한 뒤 잊어버려 **월 트레이스 비용이 10배**로 뛰는 사고가 흔합니다. 임시 설정은 반드시 만료 기한을 정하거나 feature flag로 관리하세요.

## 트레이스·로그·메트릭 연결

세 기둥은 상호 링크되어야 합니다.

```mermaid
graph LR
    M[Metrics<br/>알람: p99 > 500ms] -->|exemplar| T[Trace<br/>해당 구간의 느린 요청]
    T -->|trace_id| L[Logs<br/>그 요청의 로그]
    L -->|correlation_id| T

    style M fill:#ccffcc
    style T fill:#fff2cc
    style L fill:#cce5ff
```

- **Metrics → Trace** : 히스토그램 버킷에 exemplar(대표 trace_id)를 심어 둠
- **Trace → Logs** : trace_id로 로그를 필터
- **Logs → Trace** : 로그에 담긴 trace_id로 이동

이 흐름을 지원하도록 세 기둥 모두 **같은 trace_id**를 쓰는 것이 핵심입니다.

## 자주 하는 실수

!!! warning "실수 1 — 트레이스 헤더 전파 누락"
    커스텀 HTTP 클라이언트·비동기 실행(job worker)에서 trace context가 끊기는 경우가 많습니다. 계측 커버리지를 PR 리뷰에서 확인하세요.

!!! warning "실수 2 — 모든 함수를 span으로"
    span 수가 수천 개인 트레이스는 뷰어에서도 분석하기 어렵습니다. 의미 단위로 span을 설계하세요.

!!! warning "실수 3 — 트레이스에만 의존한다"
    샘플링 때문에 "하필 그 요청이 기록 안 된" 경우가 생깁니다. 로그·메트릭과 함께 사용하세요.

!!! danger "실수 4 — 에러 span을 표시하지 않는다"
    HTTP 500을 낸 span이 status=OK로 기록되면 에러 분석이 불가능합니다. 모든 레이어에서 에러 발생 시 `span.setStatus(ERROR)` 를 확실히 호출하세요 (자동 계측이 대부분 처리하지만, 수동 span은 직접 해야 함).

## 체크리스트

- [ ] 서비스에 OpenTelemetry SDK(또는 호환 도구)가 연결되어 있다.
- [ ] 프레임워크·HTTP 클라이언트·DB 드라이버에 자동 계측이 붙어 있다.
- [ ] 서비스 간 호출에서 trace context(W3C)가 끊기지 않는다.
- [ ] 에러 응답이 span status=ERROR로 기록된다.
- [ ] 샘플링 비율이 비용과 균형 있게 설정되어 있다(1~10% + 에러 100%).
- [ ] trace_id가 로그에도 기록되어 상호 점프 가능하다.
- [ ] PII가 span 속성에 들어가지 않는다.

## 더 읽을거리

- OpenTelemetry 공식 문서 — "Concepts", "Instrumentation"
- W3C Trace Context 사양
- Ben Sigelman — "Distributed Tracing in Practice"
- Cindy Sridharan — 『Distributed Systems Observability』

---

**Next:** [알람과 온콜 피로 →](alerting.md)
