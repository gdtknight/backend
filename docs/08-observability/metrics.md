---
title: 메트릭과 SLO
description: RED vs USE, Prometheus 데이터 모델, p50/p95/p99, SLI → SLO → Error budget, 고카디널리티 라벨의 함정
---

# 메트릭과 SLO

메트릭은 **시간에 따른 수치**입니다. 로그가 "이벤트 하나하나"를 기록한다면, 메트릭은 **그 이벤트들의 집계**를 시계열로 저장합니다. 대시보드·알람·용량 계획·SLO 측정 모두 메트릭 위에서 돌아갑니다. 이 페이지는 메트릭 설계의 원리와 SLO 프레임, 그리고 신입이 가장 자주 빠지는 고카디널리티 함정을 다룹니다.

## 왜 이게 중요한가

메트릭은 **"지금 서비스가 건강한가"** 를 실시간으로 답하는 유일한 도구입니다. 로그는 느리고 비싸며, 트레이스는 샘플링됩니다. 메트릭은 초 단위로 전체 상태를 파악하게 해주고, SLO는 그 메트릭을 **사용자 경험의 약속**으로 번역합니다. 메트릭 없이 운영되는 서비스는 "눈 감고 운전하는 차"입니다.

## RED vs USE — 무엇을 재야 하는가

두 가지 상호 보완적 프레임워크입니다.

### RED — 요청 기반 서비스용 (Tom Wilkie)

**R**ate, **E**rrors, **D**uration.

```mermaid
graph LR
    R["Rate<br/>초당 요청 수"]
    E["Errors<br/>실패 비율"]
    D["Duration<br/>응답 시간 분포"]

    R --> H[건강 상태]
    E --> H
    D --> H

    style R fill:#ccffcc
    style E fill:#ffcccc
    style D fill:#fff2cc
```

| 지표 | 측정 | 경보 신호 |
|------|------|-----------|
| Rate | requests per second | 평소의 50% 이하 또는 200% 이상 |
| Errors | 5xx / total | 1% 초과 (5분 이동평균) |
| Duration | p95, p99 | 기존 대비 +50% |

### USE — 인프라·리소스용 (Brendan Gregg)

**U**tilization, **S**aturation, **E**rrors.

| 지표 | 의미 |
|------|------|
| Utilization | 사용률 (CPU %, memory %, disk I/O %) |
| Saturation | 포화도 (큐 길이, 대기 시간) |
| Errors | 에러 수 (network drop, disk error) |

### 어느 쪽을 써야 하나

- **애플리케이션 서비스(API)** → RED 중심
- **인프라·DB·캐시** → USE 중심
- **둘 다 필요한 경우가 대부분** (서비스는 RED, 그 아래 CPU/메모리는 USE)

!!! tip "Google의 Four Golden Signals"
    SRE Book은 **Latency / Traffic / Errors / Saturation** 네 개를 권장합니다. RED와 거의 동일하되 Saturation이 추가된 형태입니다. 어느 프레임을 쓰든 핵심은 같습니다: **사용자가 느끼는 속도·에러율·트래픽·시스템 여유**.

## Prometheus 데이터 모델 — 네 가지 메트릭 타입

대부분의 현대 메트릭 시스템은 Prometheus 데이터 모델을 따릅니다. 네 가지 타입을 구분해야 합니다.

| 타입 | 설명 | 예시 |
|------|------|------|
| **Counter** | 단조 증가. 재시작 시에만 리셋 | `http_requests_total` |
| **Gauge** | 현재 값 (증감 가능) | `queue_length`, `memory_bytes` |
| **Histogram** | 값의 분포 (버킷) | `http_request_duration_seconds` |
| **Summary** | 분포 + 사전 계산된 퍼센타일 | `rpc_duration_seconds` |

### Counter vs Gauge 헷갈림

- "현재 활성 세션 수" → **Gauge** (오르내림)
- "지금까지 처리한 총 요청 수" → **Counter** (누적)

Counter는 실제로는 **rate 함수로 미분**해서 봅니다. `rate(http_requests_total[5m])`는 초당 요청 수를 돌려줍니다.

### Histogram vs Summary

| 항목 | Histogram | Summary |
|------|-----------|---------|
| 집계 | 서버 쪽에서 퍼센타일 계산 (집계 가능) | 클라이언트에서 계산 (집계 불가) |
| 정확도 | 버킷 설정에 의존 | 정밀 |
| 멀티 인스턴스 합산 | 가능 | 어려움 |
| 권장 | **대부분의 경우** | 단일 인스턴스·정밀 필요 시만 |

!!! warning "Summary는 합쳐지지 않습니다"
    서버 10대에서 각각 Summary로 p99를 찍으면, 이들을 **전체 p99로 합칠 수 없습니다.** "p99의 평균"은 p99가 아닙니다. 분산 환경에서는 Histogram을 쓰세요.

## p50 / p95 / p99 — 왜 평균이 거짓말하는가

**레이턴시는 절대 평균으로 보지 않습니다.** 이유는 분포가 왜곡되어 있기 때문입니다.

```mermaid
graph LR
    A["99 요청 × 50ms"] --> AVG
    B["1 요청 × 5,000ms"] --> AVG
    AVG["평균: ~100ms"]

    A --> P95
    B --> P99
    P95["p95: 50ms"]
    P99["p99: 5,000ms"]

    style AVG fill:#ffcccc
    style P95 fill:#ccffcc
    style P99 fill:#fff2cc
```

평균은 **한두 건의 극단값에 흔들려** 현실을 감춥니다. 사용자의 1%가 50배 느린 경험을 하고 있어도 평균은 멀쩡하게 보입니다.

### 퍼센타일이 말하는 것

- **p50 (중앙값)** — "절반의 유저는 이보다 빠르게, 절반은 느리게 받는다"
- **p95** — "최상위 5% 유저의 최악 경험"
- **p99** — "상위 1% 유저의 경험. 대규모 서비스에서는 이들이 매일 수천 명"

!!! abstract "p99는 유저 경험이다"
    100만 명이 쓰는 서비스의 p99는 **하루에 1만 명이 경험하는 속도**입니다. p99가 2초라는 말은 "매일 1만 명이 2초 이상 기다린다"는 말이며, 이탈·컴플레인·SNS 글로 돌아옵니다. p50을 SLO로 잡는 팀은 대부분 p99에 한 번 크게 데인 후에야 바꿉니다.

## SLI → SLO → Error Budget

SRE의 핵심 프레임입니다.

```mermaid
graph LR
    SLI["SLI<br/>Service Level Indicator<br/>(측정된 메트릭)"]
    SLO["SLO<br/>Service Level Objective<br/>(목표 수치)"]
    EB["Error Budget<br/>(1 - SLO)"]

    SLI --> SLO --> EB
    EB --> D["배포 속도·리스크 감수 결정"]
```

### 정의

- **SLI** — 실제 측정되는 지표. 예: "지난 30일 동안 2xx 응답 비율"
- **SLO** — 약속된 목표. 예: "99.9% 이상"
- **Error Budget** — 허용되는 실패 예산. 예: 0.1% = 월 ~43분

### 실무 예 — 주문 API의 SLO

| 항목 | 정의 |
|------|------|
| Availability SLI | `2xx_requests / total_requests` |
| Availability SLO | 99.9% (월 기준) |
| Latency SLI | p95 response time |
| Latency SLO | 500ms 이하 (95% 구간) |
| Error Budget | 월 43분 (100% - 99.9%) |

### Error Budget의 의미

Error budget이 **소진되었다면** 새 기능 배포를 중단하고 안정화에 집중합니다. **많이 남아 있다면** 실험적 배포·위험 감수를 더 할 수 있습니다. SLO는 단순한 지표가 아니라 **팀의 행동을 바꾸는 계약**입니다.

!!! tip "SLO는 측정된 현재에서 출발"
    "99.99%를 목표로!" 같은 막연한 숫자는 의미 없습니다. 현재 SLI가 99.7%라면 초기 SLO는 99.5%로 잡고, 달성되면 점진적으로 올립니다. **아직 달성하지 못한 SLO**는 에러 예산이 이미 0이어서 팀을 마비시킵니다.

### SLO의 네 단계

1. **관찰** — 현재 SLI 수치 측정
2. **약속** — 이해관계자(프로덕트·CS·고객)와 합의
3. **방어** — 에러 예산 소진 시 기능 배포 동결
4. **재협상** — 분기별로 검토

## 고카디널리티 라벨의 함정

메트릭에 라벨을 붙이면 차원별 분석이 가능합니다. 하지만 **라벨의 고유값 수(cardinality)** 가 곧 시계열 수로 직결됩니다.

### 카디널리티 폭발의 예

```text
# 메트릭 이름
http_requests_total{method, path, status, user_id, request_id}
                                       ↑         ↑
                                   10만 이상      무한 증가
```

사용자 10만 명 × path 100개 × status 10개 × method 4개 → 최소 **4억 개 시계열**.

메트릭 스토리지가 터지거나, 월 비용이 수천만 원으로 뛰는 패턴입니다.

### 안전한 라벨 vs 위험한 라벨

| 안전 (저카디널리티) | 위험 (고카디널리티) |
|---------------------|---------------------|
| `method` (GET/POST/...) | `user_id` |
| `status` (200/404/...) | `request_id` |
| `endpoint` (정규화된 path) | `raw_path` (`/users/12345`) |
| `region` (asia/us/...) | `ip_address` |
| `service`, `env` | `email` |

### path 정규화

```text
# 나쁨 — 유저마다 다른 path
/api/v1/users/12345/orders/67890

# 좋음 — 템플릿화
/api/v1/users/{id}/orders/{id}
```

대부분의 프레임워크가 라우팅 패턴을 노출합니다. 그것을 라벨로 쓰세요.

!!! danger "사용자 식별자는 절대 메트릭 라벨에 넣지 않습니다"
    `user_id`, `email`, `session_id`, `request_id` — 모두 메트릭 라벨로 쓰면 안 됩니다. 이런 차원이 필요하면 **로그 또는 트레이스**에서 조회하세요. 메트릭은 **집계**용입니다.

## 메트릭 네이밍 컨벤션

일관된 네이밍은 대시보드 재사용성과 검색을 결정합니다.

### 규칙

- **snake_case**, 영문 소문자
- **단위를 이름에 포함** — `_seconds`, `_bytes`, `_total`
- **Counter는 `_total` 접미사** — `http_requests_total`
- **Histogram은 `_seconds` 또는 `_bytes`** — `http_request_duration_seconds`
- **네임스페이스 prefix** — `app_`, `db_`, `cache_`, `http_`

### 좋은 예

```text
http_requests_total
http_request_duration_seconds
db_query_duration_seconds
cache_hits_total
cache_misses_total
queue_depth
active_connections
```

### 나쁜 예

```text
requests           # 단위 불명, prefix 없음
RequestTime        # PascalCase, 단위 없음
query_ms           # ms 대신 seconds가 표준 (Prometheus)
http_latency       # 단위 없음, total 없음
```

!!! tip "단위는 항상 기본 단위로"
    시간은 **초(seconds)**, 크기는 **바이트(bytes)**, 비율은 **0~1 범위**. 대시보드 도구가 자동으로 ms·KB·% 단위로 렌더링해 줍니다. 메트릭 자체는 기본 단위로 유지하세요.

## 실무에서 꼭 만들어야 할 최소 메트릭 세트

대부분의 백엔드 서비스는 아래 메트릭만 있어도 RED를 커버할 수 있습니다.

```text
# Rate
http_requests_total{method, endpoint, status}

# Errors
http_requests_total{method, endpoint, status="5xx"}
   → rate(...) / rate(http_requests_total{method, endpoint}[5m])

# Duration (Histogram)
http_request_duration_seconds{method, endpoint}

# 외부 의존
db_query_duration_seconds{query_name}
external_api_requests_total{target, status}

# 비즈니스 지표
orders_placed_total
payments_failed_total{reason}
```

## 자주 하는 실수

!!! warning "실수 1 — 평균 레이턴시만 본다"
    "평균 80ms니까 괜찮다"는 문장은 p99가 5초라는 사실을 감춥니다. 퍼센타일을 기본값으로 쓰세요.

!!! warning "실수 2 — Summary를 분산 환경에서 집계 시도"
    여러 인스턴스의 Summary를 `avg`, `sum`으로 합하려 하면 수학적으로 틀린 값이 나옵니다. Histogram으로 전환하세요.

!!! warning "실수 3 — 비즈니스 지표를 안 찍는다"
    HTTP 에러율만 보고 "정상"이라 판단했는데 실은 **주문은 만들어졌지만 결제가 안 된 상태**였던 사고가 잦습니다. 비즈니스 이벤트를 직접 메트릭으로 찍으세요.

!!! danger "실수 4 — user_id를 라벨에 넣어 메트릭 비용이 10배로 뛴다"
    이 패턴으로 월 수천 달러의 청구서를 받는 팀을 많이 봤습니다. 메트릭의 **차원은 낮게, 로그·트레이스의 필드는 풍부하게** — 이 원칙을 지키세요.

## 체크리스트

- [ ] 우리 서비스가 RED 지표를 모두 노출하고 있다.
- [ ] 레이턴시는 p50/p95/p99를 본다.
- [ ] 메트릭 이름에 단위가 포함되어 있다 (`_seconds`, `_bytes`, `_total`).
- [ ] path·endpoint가 템플릿 형태로 정규화되어 있다.
- [ ] 고카디널리티 라벨(user_id 등)이 없다.
- [ ] 주요 엔드포인트에 SLO가 설정되어 있다.
- [ ] Error budget 소진 시의 행동 규칙이 합의되어 있다.
- [ ] 비즈니스 지표(주문·결제·가입)가 메트릭으로 잡혀 있다.

## 더 읽을거리

- Google SRE Book — Chapter 4 (SLO), Chapter 6 (Monitoring)
- Tom Wilkie — "The RED Method"
- Brendan Gregg — "The USE Method"
- Prometheus 공식 문서 — "Naming", "Best practices"

---

**Next:** [분산 트레이싱 →](tracing.md)
