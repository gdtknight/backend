---
title: 구조화 로깅
description: JSON 포맷, 로그 레벨 기준, correlation ID, 로그에 넣지 말아야 할 것, 보존 정책과 볼륨 비용
---

# 구조화 로깅

로그는 관찰성의 가장 오래된 기둥이고, 가장 자주 잘못 쓰이는 기둥이기도 합니다. 이 페이지는 로그를 **파싱 가능한 구조로 쓰는 법**, **어떤 레벨을 언제 쓰는지**, **무엇을 절대 로깅하면 안 되는지**, 그리고 **비용 관점에서의 절제**까지 다룹니다.

## 왜 이게 중요한가

로그는 **사후 디버깅의 거의 유일한 증거**입니다. 장애가 끝난 뒤 메트릭은 통계적 흔적만 남기고, 트레이스는 샘플링되어 사라질 수 있습니다. 로그는 "그 순간 정확히 어떤 입력에 어떤 반응을 했는가"를 기록하는 마지막 수단입니다. 그런데 로그가 문자열로 뒤섞여 있으면 검색·집계가 불가능해지고, **필요한 순간에 정작 못 찾는** 상황이 발생합니다.

또한 로그는 **규제 리스크**가 집중되는 지점입니다. PII(개인식별정보), 카드번호, 토큰을 실수로 남기면 법적·브랜드 리스크로 바로 이어집니다.

## 문자열 보간 로깅의 해악

```text
# 나쁨
log("User " + user.name + " logged in from " + request.ip)
log.info(f"order {order.id} placed with total {order.total}")
```

이 형태의 문제점은 세 가지입니다.

1. **파싱 불가** — "order ID가 abc123인 로그를 찾아줘"를 하려면 정규식을 직접 짜야 합니다.
2. **필드 누락** — 누가 어떤 타임스탬프·서비스명·레벨을 찍었는지 일관성이 없습니다.
3. **비용** — 문자열은 압축 효율이 낮고, 인덱싱이 어렵습니다.

### 구조화(JSON) 로깅

```json
{
  "timestamp": "2026-04-24T09:15:23.421Z",
  "level": "INFO",
  "service": "order-service",
  "env": "prod",
  "correlation_id": "req_8af2e1c9",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "user_id": "usr_019",
  "event": "order.placed",
  "order_id": "ord_8273",
  "total_cents": 12900,
  "currency": "KRW"
}
```

**검색·집계·알람**이 모두 가능해집니다. "지난 1시간 동안 `order.placed` 이벤트 중 `total_cents > 100000`인 건수"를 한 줄의 쿼리로 뽑을 수 있습니다.

!!! tip "사람이 읽는 로그도 구조화 가능"
    로컬 개발에서는 JSON이 읽기 어려우니 **pretty printer**(`jq`, `bunyan`, `pino-pretty`)를 써서 사람이 읽기 좋게 렌더링합니다. 저장은 JSON, 표시는 예쁘게 — 둘이 충돌하지 않습니다.

## 모든 로그 라인에 반드시 포함해야 할 필드

| 필드 | 값 예시 | 용도 |
|------|---------|------|
| `timestamp` | `2026-04-24T09:15:23.421Z` | ISO 8601 UTC |
| `level` | `ERROR` / `WARN` / `INFO` / `DEBUG` | 필터링 |
| `service` | `order-service` | 서비스 구분 |
| `env` | `prod` / `staging` / `dev` | 환경 구분 |
| `correlation_id` | `req_8af2e1c9` | 한 요청의 모든 로그 추적 |
| `trace_id` / `span_id` | OpenTelemetry 표준 | 트레이스 연동 |
| `event` | `order.placed` | 이벤트 타입 (집계 기반) |

**타임스탬프는 반드시 UTC, ISO 8601.** 로컬 타임존은 서버·클라우드 리전마다 달라 대조가 불가능합니다.

## 로그 레벨 기준 — 엄격하게

로그 레벨은 **누가 언제 봐야 하는가**의 기준입니다. 팀마다 정의를 명문화하고 지키세요.

### ERROR

**즉시 조치가 필요한 것.** 페이지(알람) 대상이 될 수 있는 수준.

- 결제 실패 (인프라 원인)
- DB 연결 불가
- 데이터 무결성 위반 감지

사용 빈도는 극히 제한적이어야 합니다. 모든 실패가 ERROR는 아닙니다 — 유저가 잘못된 입력을 보낸 것은 ERROR가 아닙니다.

### WARN

**자동으로 회복했지만 정상은 아님.**

- 외부 API 호출이 타임아웃 후 재시도로 성공
- Circuit breaker가 열렸다가 닫힘
- 더 이상 쓰이지 않아야 할 deprecated API가 호출됨

WARN이 계속 늘어나면 **근본 원인을 조사해 제거**해야 합니다. 영구 노이즈로 남겨두지 않습니다.

### INFO

**비즈니스·시스템의 주요 이벤트.**

- 요청 진입/종료 (경계)
- 주문 생성, 상태 전이
- 배포 완료, 설정 재로드

모든 함수 호출을 INFO로 찍지 마세요. "무슨 일이 일어났는가"의 **수준**에서만 씁니다.

### DEBUG

**개발 중에만.** 프로덕션에서는 끈 채로 유지되어야 합니다.

- 변수 값 덤프
- 내부 상태 점검
- 실험적 로직 추적

!!! warning "DEBUG를 프로덕션에 켜지 마세요"
    "문제 파악을 위해 일시적으로 DEBUG 켰다가 끈다는 걸 깜빡해서 볼륨이 20배 증가하고 비용 폭탄이 터진" 사례는 셀 수 없이 많습니다. **임시 DEBUG는 기능 플래그나 동적 설정으로 제한 시간 내에만 켜집니다.**

### 레벨 판단 표

| 상황 | 레벨 |
|------|------|
| 유저가 잘못된 입력을 보냄 (400) | DEBUG 또는 INFO |
| 인증 실패 (401) | INFO (단, 반복 시 WARN/집계) |
| 권한 부족 (403) | INFO |
| DB 연결 실패 | ERROR |
| 재시도 후 성공 | WARN |
| 요청 정상 처리 | INFO (경계 한정) |
| 내부 상태 덤프 | DEBUG |

## 절대 로그에 넣으면 안 되는 것

!!! danger "로그에 남기면 규제·보안 사고로 직결되는 항목"
    다음은 **DEBUG 레벨에서도 금지**입니다.

    - 비밀번호 (평문·해시 전)
    - 인증 토큰 / JWT 전체
    - API 키, 시크릿
    - 신용카드 번호, CVV
    - 주민등록번호·여권번호 등 신분증 번호
    - 주소·전화번호·이메일 (필요 시 **마스킹**해서만)
    - 의료 정보 (HIPAA 등 적용 지역)
    - 세션 쿠키 전체

### 마스킹 예

```json
{
  "event": "user.signup",
  "email_hash": "e3b0c44...",
  "email_domain": "example.com",
  "phone_last_4": "1234"
}
```

원본 대신 **해시, 도메인, 마지막 4자리** 등 디버깅에 충분하지만 식별이 불가능한 형태로 저장합니다.

### JWT 다루기

```text
# 나쁨
log({"jwt": request.headers["Authorization"]})

# 좋음 — 필요하면 subject/jti만
log({
    "auth_subject": claims.sub,
    "token_jti": claims.jti,         # 재발급 추적용
    "token_exp": claims.exp
})
```

!!! warning "'테스트 환경이니 괜찮다'는 함정"
    테스트 환경에서도 실제 유저 데이터가 섞이기 쉽습니다. 마스킹은 **환경과 무관하게** 적용하세요. 프로덕션에서만 마스킹 로직을 켜는 설계는 언젠가 사고가 납니다.

## Correlation ID / Trace ID 전파

한 요청이 여러 서비스를 거칠 때, **같은 ID로 모든 로그를 묶을 수 있어야** 합니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant O as Order Service
    participant P as Payment Service
    participant L as Log Store

    C->>G: POST /orders
    Note over G: generate correlation_id = req_8af2e1c9
    G->>L: log(correlation_id=req_8af2e1c9, event=gateway.in)
    G->>O: POST /orders (X-Correlation-ID: req_8af2e1c9)
    O->>L: log(correlation_id=req_8af2e1c9, event=order.created)
    O->>P: POST /payments (X-Correlation-ID: req_8af2e1c9)
    P->>L: log(correlation_id=req_8af2e1c9, event=payment.charged)
    P-->>O: 200 OK
    O-->>G: 201 Created
    G-->>C: 201 Created
```

장애가 나면 `correlation_id=req_8af2e1c9` 하나로 전 서비스의 로그를 한 줄에 모을 수 있습니다.

!!! tip "OpenTelemetry의 `trace_id`를 correlation_id로"
    대부분의 현대 시스템은 OpenTelemetry의 `trace_id`를 correlation_id로 재활용합니다. 트레이스와 로그가 자동 연동되고, 한 쪽에서 다른 쪽으로 점프할 수 있습니다.

## 호출 경계에 로그를 두라 — 모든 함수 X

신입이 흔히 저지르는 실수는 **모든 함수 입구·출구에 로그를 찍는** 것입니다. 이는 볼륨 폭주와 노이즈를 만들고, 정작 중요한 이벤트를 파묻습니다.

### 로깅 포인트 권장 목록

| 위치 | 로그할 내용 |
|------|-------------|
| HTTP 요청 진입 | method, path, correlation_id, user_id |
| HTTP 요청 종료 | status, duration_ms |
| 외부 API 호출 | target, duration_ms, status |
| DB 쿼리 (slow log) | SQL shape (literal 제외), duration_ms |
| 메시지 소비 | topic, partition, offset |
| 비즈니스 이벤트 | `order.placed`, `user.suspended` 등 |
| 에러 | stack, input context (sanitized) |

### 로깅하지 말 것

- 모든 유틸리티 함수의 진입/종료
- 루프 내부에서의 반복 로그
- "디버깅용"을 영구 커밋
- 상수·설정값을 매 요청마다 찍기

!!! example "실무 사례 — 로그가 많아서 로그를 못 봤다"
    한 서비스에서 장애가 났는데 원인 파악에 1시간이 걸렸습니다. 원인은 로그가 분당 40만 줄씩 쌓여서 grep이 느려진 것이었습니다. "디버깅 편의"를 이유로 모든 함수에 찍어둔 INFO 로그가 자기 자신을 볼 수 없게 만든 것입니다. 경계 로깅으로 정리 후 분당 5천 줄로 줄었고, 인덱싱·쿼리 시간이 10배 빨라졌습니다.

## 로그 보존 정책 — 환경별

| 환경 | 레벨 | 보존 기간 | 비고 |
|------|------|-----------|------|
| Dev | INFO+ | 7일 | 볼륨 통제 |
| Staging | INFO+ | 30일 | 재현 테스트용 |
| Prod | INFO+ | 90일 | 기본 운영 |
| Prod | DEBUG | 꺼짐 / 임시 | 동적 플래그 |
| Audit | 전부 | 1년 이상 | 규제 요건 (PCI-DSS, GDPR 등) |

**감사 로그(audit log)** 는 일반 로그와 저장소를 분리하는 것을 권장합니다. 변조 방지(append-only)와 장기 보존 요건이 다르기 때문입니다.

## 로그 볼륨 비용

로그는 **양이 곧 비용**입니다. 대략의 감각:

| 요인 | 영향 |
|------|------|
| 요청당 로그 라인 수 | 선형 증가 |
| 라인당 크기 (바이트) | 선형 증가 |
| 보존 기간 | 선형 증가 |
| 인덱싱 필드 수 | 쿼리 비용 증가 |
| 고카디널리티 필드 (user_id 등) | 인덱스 비용 급증 |

### 계산 예

```text
RPS = 1,000
요청당 로그 = 5 lines
라인당 크기 = 500 bytes
→ 초당 2.5 MB
→ 일 216 GB
→ 월 6.3 TB
→ 월 보존 비용 (GB당 $0.05) ≈ $315 + 인덱싱/쿼리 비용
```

!!! danger "볼륨을 통제하지 않으면 로그가 팀의 가장 큰 인프라 비용이 됩니다"
    SaaS 로깅 도구 비용이 DB 비용을 넘어서는 조직을 종종 봅니다. **샘플링(요청의 10%만 상세 로그)**, **레벨 조정**, **중복 제거**, **고카디널리티 필드 관리** 등 적극적 통제가 필요합니다.

## 자주 하는 실수

!!! warning "실수 1 — 에러만 찍고 컨텍스트는 없음"
    `log.error("payment failed")` 한 줄로는 어느 유저·어느 주문·어느 외부 응답이었는지 모릅니다. **stack + 입력 context + correlation_id**를 포함하세요. 단 context에 PII를 넣지 않도록 주의.

!!! warning "실수 2 — 시크릿이 request body에 섞여 통째로 로깅됨"
    요청 본문 전체를 `log({"body": req.body})`로 찍는 순간 비밀번호가 그대로 저장됩니다. **필드 수준 allowlist/denylist**를 설정하거나, 기본 정책을 "민감 필드 자동 마스킹"으로 둡니다.

!!! warning "실수 3 — 다국어/멀티바이트 안 깨지게 쓴다"
    문자열 이스케이프·인코딩을 잘못 처리하면 한글/이모지가 `\uxxxx`로 저장되어 검색 불가합니다. JSON 직렬화 라이브러리의 UTF-8 설정을 확인하세요.

!!! danger "실수 4 — 로그에 의존해 인증·인가를 한다"
    "로그에 남은 값이 있으니 넘어가자"는 흐름은 감사(audit) 관점에서 문제가 됩니다. **보안 판단은 절대 로그가 아니라 실제 검증 로직**에서 해야 하고, 로그는 사후 확인 수단입니다.

## 체크리스트

- [ ] 우리 서비스 로그가 JSON으로 출력된다.
- [ ] 모든 라인에 timestamp(UTC), level, service, correlation_id가 있다.
- [ ] 로그 레벨의 팀 정의가 문서화되어 있다.
- [ ] PII·토큰·카드번호를 마스킹하는 정책이 코드 레벨에 있다.
- [ ] correlation_id가 다운스트림 호출로 전파된다.
- [ ] 로그는 호출 경계 중심으로 쓰며, 모든 함수에 찍지 않는다.
- [ ] 환경별 보존 정책(7/30/90/365일)이 합의되어 있다.
- [ ] 월간 로그 볼륨과 비용을 주기적으로 검토한다.

## 더 읽을거리

- OWASP Logging Cheat Sheet
- Google SRE Book — Chapter 6: Monitoring
- Cindy Sridharan — "Logs and Metrics and Graphs, Oh My!"
- OpenTelemetry Logs 사양

---

**Next:** [메트릭과 SLO →](metrics.md)
