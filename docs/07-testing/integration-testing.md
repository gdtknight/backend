---
title: 통합·E2E 테스트
description: Testcontainers로 실제 DB 띄우기, 시드 데이터 전략, 플레이키 테스트 퇴치, 계약 테스트(Pact) 개요
---

# 통합·E2E 테스트

단위 테스트가 "이 함수가 올바른가"를 묻는다면, 통합 테스트는 **"이 컴포넌트들이 연결되었을 때 올바른가"** 를 묻습니다. DB 쿼리, 트랜잭션, 외부 HTTP 호출, 마이그레이션처럼 **경계를 넘어가는 동작**은 통합 테스트가 아니면 검증할 방법이 없습니다. E2E는 그 위에서 "유저 여정 전체가 살아 있는가"를 확인합니다.

## 왜 이게 중요한가

백엔드 버그의 상당 비율은 단일 함수의 로직 오류가 아니라 **경계 오류**입니다.

- ORM 매핑이 스키마와 어긋나서 저장은 되는데 읽을 때 실패한다
- 트랜잭션 경계가 잘못 설계돼 일부만 커밋된다
- 외부 API가 `application/x-www-form-urlencoded`를 기대하는데 JSON을 보낸다
- 마이그레이션이 대용량 테이블에서 락을 잡아 배포 중 장애를 낸다

이런 결함은 단위 테스트로는 절대 잡히지 않습니다. 통합 테스트가 **실제 DB·실제 네트워크·실제 스키마**를 쓰는 이유가 여기 있습니다.

## 통합 테스트가 검증해야 할 것

| 영역 | 검증 포인트 |
|------|-------------|
| DB 쿼리 | 인덱스, 조인, N+1, 마이그레이션 호환성 |
| 트랜잭션 | 커밋/롤백 경계, 격리 수준, 교착 상태 |
| 외부 HTTP | 요청 형식, 타임아웃, 재시도, 에러 응답 파싱 |
| 메시지 큐 | 발행/소비, DLQ, 중복 메시지 처리 |
| 인증/인가 | 토큰 만료, 권한 체크, CORS |

## Testcontainers — 왜 mock이 아니라 실제 컨테이너를 쓰는가

단위 테스트에서 DB를 mock으로 대체하면 "DB가 원하는 형태로 답을 돌려줬다고 치자"만 검증할 수 있습니다. 이는 다음을 전혀 검증하지 않습니다.

- SQL 문법 오류
- 인덱스 누락
- DB 방언(dialect) 차이 (SQLite로 테스트하고 PostgreSQL에 배포하는 경우)
- 트랜잭션 격리 수준 동작
- 타임존·문자셋

Testcontainers는 테스트 실행 시점에 **실제 DB 컨테이너를 띄우고**, 테스트가 끝나면 정리합니다. 원리는 단순하지만 효과는 큽니다.

```mermaid
sequenceDiagram
    participant T as Test Runner
    participant D as Docker
    participant PG as Postgres:15
    participant App as Application

    T->>D: start container(postgres:15)
    D-->>T: container_id, port
    T->>PG: apply migrations
    T->>App: configure dataSource(localhost:port)
    T->>App: run test scenario
    App->>PG: SELECT / INSERT ...
    PG-->>App: rows
    App-->>T: assertions
    T->>D: stop container
```

!!! tip "같은 DB 엔진·같은 메이저 버전"
    프로덕션이 PostgreSQL 15면 테스트도 PostgreSQL 15를 띄웁니다. SQLite를 "빠르니까" 쓰고 싶은 유혹이 있지만, 윈도우 함수·배열 타입·JSON 연산자 등 **엔진별 고유 기능**에서 반드시 차이가 납니다.

## 시드 데이터 전략 — per-test isolation

통합 테스트에서 가장 자주 무너지는 것은 **테스트 간 데이터 격리**입니다. 한 테스트가 만든 행이 다음 테스트에 영향을 주면 FIRST의 "Independent"가 깨집니다.

세 가지 전략이 있습니다.

| 전략 | 장점 | 단점 |
|------|------|------|
| **Truncate 전체** | 단순, 확실 | 느림 (테이블 수 많으면 초 단위) |
| **Transaction rollback** | 빠름 (ms 단위) | 테스트 내부에서 자체 트랜잭션 사용 불가 |
| **DB per test** | 완전 격리 | 비용이 크다 — 극소수 케이스만 |

### 권장 기본값

- 각 테스트를 **트랜잭션으로 감싸고, 끝나면 롤백**한다.
- 테스트 내부에서 실제 커밋 동작을 검증해야 하는 경우에만 **truncate 전략**으로 전환한다.

```text
# 예: 베이스 클래스
class IntegrationTest:
    setUp:
        tx = db.beginTransaction()
    tearDown:
        tx.rollback()
```

!!! warning "병렬 실행과 트랜잭션 롤백은 충돌할 수 있다"
    테스트를 병렬 실행하는데 하나의 DB를 공유하면 동시 트랜잭션이 서로의 가시성에 영향을 줍니다. 병렬을 쓰려면 **테스트 워커마다 별도 스키마(schema-per-worker)** 를 두는 전략이 안전합니다.

## 외부 HTTP 테스트하기

외부 API 호출은 두 가지 방식으로 통합 테스트합니다.

### 1. WireMock / Mountebank — 로컬 HTTP 더블

실제 HTTP 서버를 테스트용 포트에 띄우고, 응답을 스크립팅합니다.

```text
wiremock.stub(
    GET("/users/123"),
    respondWith(200, body={"id": 123, "name": "Alice"})
)

result = externalClient.getUser(123)
assert result.name == "Alice"
```

장점: **실제 HTTP 스택을 통과**하므로 헤더·타임아웃·재시도 로직까지 검증됩니다.

### 2. 계약 테스트 (Consumer-Driven Contracts) — Pact

소비자(consumer)와 제공자(provider)가 **계약(contract)** 을 공유하고, 양쪽이 각자의 CI에서 계약 준수를 검증합니다.

```mermaid
sequenceDiagram
    participant C as Consumer (Our Service)
    participant B as Pact Broker
    participant P as Provider (Partner API)

    C->>C: consumer test generates contract
    C->>B: publish contract
    P->>B: fetch contracts that mention me
    P->>P: verify my responses match contract
    P->>B: publish verification result
    C->>B: check before deploy (can-i-deploy)
```

계약 테스트는 **서비스 간 통합**에서 효과적입니다. 외부 파트너 API에는 적용하기 어렵고(상대가 Pact를 안 씀), 내부 마이크로서비스끼리는 E2E 없이도 호환성을 보장할 수 있습니다.

## E2E 테스트의 범위를 좁힌다

E2E는 "로그인 → 상품 검색 → 장바구니 → 결제" 같은 **한 바퀴 도는 핵심 유저 여정**만 커버합니다. 모든 분기를 E2E로 커버하려는 순간 피라미드가 뒤집힙니다.

### 선정 기준

- **매출에 직접 영향** — 결제, 주문
- **리스크가 높은 도메인 간 연결** — 인증, 권한
- **사용자가 매일 사용하는 메인 플로우** — 대시보드 로드

### 제외 기준

- 분기·엣지 케이스 (단위 또는 통합에서 커버)
- 폼 유효성 검증 (프런트 단위 테스트에서 커버)
- 관리자용 드문 기능

!!! example "실무 사례 — E2E 폭주를 막은 결정"
    한 팀이 기능이 늘어날 때마다 E2E를 추가한 결과, 전체 실행에 45분이 걸리고 주 1~2회는 플레이키하게 깨졌습니다. 분석해 보니 E2E의 절반이 "특정 에러 메시지가 떠야 한다"는 **검증 로직 테스트**였습니다. 이것들을 통합 테스트로 옮기고 E2E는 8개 유저 여정만 남기니 CI 시간이 12분으로 줄었고, 실패율은 1% 미만으로 떨어졌습니다.

## 플레이키 테스트 — 원인과 퇴치

플레이키(flaky) 테스트는 **같은 코드·같은 입력에 대해 결과가 들쭉날쭉한 테스트**입니다. 플레이키 테스트를 허용하면 모든 테스트의 신뢰도가 무너집니다. "또 그거겠지" 하면서 재실행 버튼을 누르는 문화는 실제 회귀를 놓치는 문화입니다.

### 주요 원인

| 원인 | 증상 | 해결 |
|------|------|------|
| **시간 의존** | 자정 넘어가는 테스트, 타임존 경계 | Clock 주입, 고정 시간 |
| **순서 의존** | 단독 실행 OK, 전체 실행 NG | 공유 상태 제거, 매번 새 픽스처 |
| **공유 자원** | 병렬 실행 시 간헐적 실패 | 워커별 스키마/포트 분리 |
| **비결정적 정렬** | "첫 번째 요소가 A여야 한다" | 명시적 ORDER BY |
| **네트워크 타임아웃** | CI 느릴 때만 실패 | 적절한 대기·재시도, 외부 의존 제거 |
| **경합 조건** | 이벤트·큐·비동기 | 폴링 대신 결정적 대기 (synchronizer) |

### 대응 프로세스

1. **격리** — 플레이키 테스트를 즉시 스킵하지 말고, 일단 재실행 없이 그 실패를 남긴다. 주 단위로 플레이키 테스트 목록을 관찰한다.
2. **분류** — 실패율이 10%를 넘으면 **한 스프린트 이내**에 수정 또는 삭제.
3. **근본 원인** — 단순히 `retry(3)` 붙이지 말고 왜 불안정한지 찾는다. 재시도는 플레이키를 숨길 뿐입니다.

!!! danger "플레이키 테스트는 버그다"
    "프로덕션은 문제없는데 테스트만 가끔 실패"라는 말은 거짓일 가능성이 큽니다. 대부분의 플레이키 테스트는 **실제 경합 조건·타임아웃 버그를 드러내는 중**입니다. 무시하면 언젠가 프로덕션에서 같은 형태로 터집니다.

## 통합 테스트를 빠르게 유지하는 법

통합 테스트는 단위보다 느립니다. 10분 이내라는 예산을 지키려면 다음을 신경 써야 합니다.

- **컨테이너 재사용** — Testcontainers의 reuse 옵션, 또는 CI 워크플로에서 서비스를 한 번만 띄우기
- **병렬 실행** — 테스트 워커별 스키마 분리
- **DB 초기화 전략** — 매 테스트마다 전체 schema 재생성은 금지. truncate 또는 트랜잭션 롤백
- **불필요한 E2E의 통합 이식** — "이건 E2E로 더 확실하게"라는 유혹 경계

## 자주 하는 실수

!!! warning "실수 1 — 통합 테스트에 랜덤 데이터"
    `email = randomEmail()` 같은 식은 실패 재현이 불가능합니다. 팩토리로 결정적 입력을 만드세요.

!!! warning "실수 2 — mock으로 통합 테스트를 흉내"
    "DB를 mock해서 통합 테스트를 빠르게 만들었다"는 이야기가 팀에서 나오면 경계해야 합니다. mock으로 대체된 통합 테스트는 통합을 검증하지 않습니다.

!!! warning "실수 3 — 테스트마다 마이그레이션 전체 재실행"
    매 테스트에서 50개 마이그레이션을 재실행하면 분 단위로 느려집니다. 컨테이너 기동 시 **한 번만** 적용하고, 테스트는 데이터만 초기화합니다.

!!! danger "실수 4 — E2E를 '확실하니까'라는 이유로 과도하게 쓴다"
    E2E는 확실하지 않습니다. 깨지기 쉽고, 디버깅 비용이 크고, 실패 원인을 좁히기 어렵습니다. 가능한 한 **더 낮은 레이어**로 밀어내세요.

## 체크리스트

- [ ] 통합 테스트가 프로덕션과 **같은 DB 엔진·같은 메이저 버전**을 쓴다.
- [ ] 테스트 간 데이터 격리 전략(트랜잭션 롤백 또는 truncate)이 명시되어 있다.
- [ ] 외부 HTTP는 WireMock 등 실제 HTTP 더블로 테스트한다.
- [ ] E2E 테스트 수가 핵심 유저 여정 수준으로 제한되어 있다.
- [ ] 플레이키 테스트의 주간 목록을 집계하고 있다.
- [ ] 통합 테스트 전체 실행 시간이 10분 이내다.
- [ ] 외부 서비스와 계약 테스트(Pact 등) 도입 여부를 논의해봤다.

## 더 읽을거리

- 『Growing Object-Oriented Software, Guided by Tests』 — Freeman & Pryce
- Testcontainers 공식 문서
- Pact 공식 사이트 (consumer-driven contracts)
- Martin Fowler — "Integration Test", "Contract Test"

---

**Next:** [TDD와 리팩터링 →](tdd.md)
