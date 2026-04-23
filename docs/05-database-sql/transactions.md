---
title: 트랜잭션과 격리 수준
description: ACID의 실제 보장 범위, 4개 격리 수준과 3개 현상, MVCC, 락
---

# 트랜잭션과 격리 수준

"돈이 두 번 빠졌다", "재고가 음수가 됐다", "주문이 사라졌다" 같은 버그의 대부분은 **트랜잭션 경계와 격리 수준**에 대한 오해에서 나옵니다. 이 페이지는 ACID의 실제 의미, 격리 수준별로 허용되는 현상, 락의 종류, 그리고 트랜잭션 안에 들어가면 안 되는 것들을 정리합니다.

## 왜 이게 중요한가

트랜잭션은 "여러 개의 쓰기를 전부 성공하거나 전부 실패하게" 만드는 도구입니다. 하지만:

- **격리 수준**을 잘못 이해하면 동시 요청이 서로의 데이터를 덮어씁니다
- **락**을 잘못 잡으면 데드락이나 대기 폭주가 발생합니다
- **긴 트랜잭션**은 WAL을 팽창시키고 VACUUM을 막아 DB를 서서히 죽입니다

트랜잭션은 "쓰기 안전"의 기본 도구이자, 잘못 쓰면 **운영 가능성을 깎는 도구**이기도 합니다.

## ACID — 실제로 어디까지 보장되는가

| 속성 | 의미 | 현실 |
|------|------|------|
| **Atomicity** | 전부 성공 or 전부 실패 | 단일 DB 트랜잭션 안에서는 보장. 여러 서비스에 걸친 분산 트랜잭션은 별도 패턴(Saga 등) 필요 |
| **Consistency** | 트랜잭션 전후로 무결성 제약 유지 | DB가 검증. 애플리케이션 불변식은 앱이 책임 |
| **Isolation** | 동시 트랜잭션이 서로 간섭 X | **격리 수준에 따라 달라짐**. 기본값은 대부분 Read Committed로, 완전 격리 아님 |
| **Durability** | 커밋된 데이터는 장애에도 살아남음 | WAL + fsync. 복제본 동기화 정책에 따라 세부 보장 다름 |

!!! warning "Isolation은 기본값이 약하다"
    PostgreSQL/Oracle/SQL Server의 기본 격리 수준은 **Read Committed** 입니다. "트랜잭션을 썼으니 안전하다"가 아니라 **"어떤 격리 수준에서 썼는가"** 가 중요합니다.

## 격리 수준과 3가지 현상

| 현상 | 설명 |
|------|------|
| **Dirty Read** | 아직 커밋 안 된 다른 트랜잭션의 변경을 읽음 |
| **Non-repeatable Read** | 같은 트랜잭션 안에서 같은 행을 두 번 읽었는데 값이 다름 |
| **Phantom Read** | 같은 조건으로 두 번 조회했는데 행 수가 다름 (새 행이 끼어들어옴) |

### 4개 격리 수준

| 격리 수준 | Dirty Read | Non-repeatable Read | Phantom Read |
|-----------|:----------:|:-------------------:|:------------:|
| **Read Uncommitted** | 허용 | 허용 | 허용 |
| **Read Committed** | 방지 | 허용 | 허용 |
| **Repeatable Read** | 방지 | 방지 | 허용 (표준) / 방지 (PG) |
| **Serializable** | 방지 | 방지 | 방지 |

```mermaid
sequenceDiagram
    participant T1 as Tx A
    participant DB
    participant T2 as Tx B

    Note over T1,T2: Non-repeatable Read
    T1->>DB: SELECT balance FROM accounts WHERE id=1
    DB-->>T1: 1000
    T2->>DB: UPDATE accounts SET balance=500 WHERE id=1
    T2->>DB: COMMIT
    T1->>DB: SELECT balance FROM accounts WHERE id=1
    DB-->>T1: 500 (달라짐!)
```

### 실전 기본값

- **PostgreSQL / Oracle / SQL Server 기본**: Read Committed
- **MySQL (InnoDB) 기본**: Repeatable Read
- PostgreSQL의 Repeatable Read는 **Snapshot Isolation**이라 Phantom Read도 방지됨
- 금융 거래처럼 강한 보장이 필요하면 **Serializable** 선택 (성능 비용 큼)

!!! example "격리 수준을 잘못 가정한 버그 — Lost Update"
    Read Committed에서:

    1. Tx A: `SELECT stock FROM products WHERE id=1` → 10
    2. Tx B: `SELECT stock FROM products WHERE id=1` → 10
    3. Tx A: `UPDATE products SET stock = 10 - 1 WHERE id=1`
    4. Tx B: `UPDATE products SET stock = 10 - 1 WHERE id=1`

    두 트랜잭션 모두 성공하지만 재고는 **8이 아니라 9**. 이건 격리 수준으로 막는 게 아니라 **조건부 UPDATE**(`WHERE stock = 10`) 또는 **`SELECT ... FOR UPDATE`** 로 막습니다.

## MVCC — Multi-Version Concurrency Control

PostgreSQL과 MySQL InnoDB는 **MVCC**로 격리를 구현합니다. 핵심 아이디어:

- UPDATE/DELETE는 **기존 행을 즉시 지우지 않고**, 새 버전을 만들고 타임스탬프(xmin/xmax)를 기록
- 각 트랜잭션은 시작 시점의 **스냅샷**을 기준으로 "자기가 볼 수 있는 버전"만 읽음
- 더 이상 누구도 볼 필요 없는 과거 버전은 나중에 정리 (PG의 `VACUUM`)

### 장단점

| 장점 | 단점 |
|------|------|
| 읽기가 쓰기를 블록하지 않음 | 오래된 버전이 쌓임 → 테이블 bloat |
| 스냅샷 일관성 쉬움 | `VACUUM` 또는 `purge` 필요 |
| 읽기 동시성 좋음 | 긴 트랜잭션이 VACUUM을 막음 |

!!! danger "긴 트랜잭션의 숨은 비용"
    PostgreSQL에서 30분짜리 레포트 쿼리 하나가 트랜잭션을 열고 있으면, 그 시간 동안 **전체 DB의 죽은 행이 정리되지 못합니다**. WAL이 팽창하고 테이블·인덱스 bloat가 쌓여 결국 장애로 이어집니다. BI/분석 쿼리는 **읽기 전용 리플리카**로 분리하세요.

## 락 — 공유/배타, 행/테이블

| 구분 | 종류 | 동시성 |
|------|------|--------|
| **공유 락 (S)** | 읽기 락 | 다른 공유 락과 양립 |
| **배타 락 (X)** | 쓰기 락 | 다른 어떤 락과도 양립 안 함 |
| **의도 락 (IS/IX)** | 테이블 레벨에 "내부에 행 락 있음" 표시 | 계층 락 충돌 감지용 |

### Row-level vs Table-level

- 일반 UPDATE/DELETE는 자동으로 **행 락**만 잡음
- `LOCK TABLE`, 일부 DDL, 대량 변경은 **테이블 락**으로 확장될 수 있음
- 인덱스 생성/변경도 강한 락을 잡을 수 있으니 **운영 중 DDL은 항상 `CONCURRENTLY` 또는 온라인 DDL**로

### 명시적 락 구문

```sql
-- 가장 강한 행 락. 다른 트랜잭션의 읽기는 허용하지만
-- 같은 행에 대한 UPDATE/DELETE/FOR UPDATE는 대기
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;

-- FK 참조만 막고, 같은 행의 다른 컬럼 업데이트는 허용 (PG 9.3+)
SELECT * FROM accounts WHERE id = 1 FOR NO KEY UPDATE;

-- 공유 락: 동시에 여러 트랜잭션이 읽고, 아무도 못 바꾸게
SELECT * FROM products WHERE id = 1 FOR SHARE;
```

!!! tip "FOR UPDATE는 트랜잭션 안에서만 의미 있다"
    `FOR UPDATE`는 트랜잭션이 끝날 때까지 락을 유지합니다. `BEGIN` ... `COMMIT`/`ROLLBACK` 사이에서만 써야 합니다. AUTO COMMIT 모드에서는 락이 즉시 풀려 무의미.

### 잠금 대기 타임아웃

```sql
-- PostgreSQL: 이 트랜잭션이 락을 기다리다 1초 넘으면 에러
SET LOCAL lock_timeout = '1s';

-- MySQL
SET innodb_lock_wait_timeout = 5;
```

피크 시간에 락 대기가 쌓여 요청이 몰리는 것을 막으려면 **반드시 설정**하세요. 기본값(수 분)은 너무 깁니다.

## 데드락 감지와 예방

데드락은 두 트랜잭션이 서로가 가진 락을 기다릴 때 발생합니다.

```mermaid
sequenceDiagram
    participant T1 as Tx A
    participant T2 as Tx B

    T1->>T1: LOCK row 1
    T2->>T2: LOCK row 2
    T1->>T2: wait for row 2
    T2->>T1: wait for row 1
    Note over T1,T2: DB 감지 → 한쪽 ROLLBACK
```

### 예방 원칙

1. **락 취득 순서를 일관되게** 유지 — 모든 코드가 `id 오름차순`으로 락을 잡으면 데드락이 발생 불가
2. **락 유지 시간을 짧게** — 트랜잭션을 최대한 짧게
3. **한 번에 필요한 모든 락을 먼저** — `FOR UPDATE`로 필요한 행을 한 쿼리에 잠금
4. **외래키가 복잡한 갱신은 순서 정해두기** — 결제 → 주문 → 재고 등

!!! example "데드락 재현 패턴"
    서비스 A: 주문 생성 시 `users` → `orders` 순서로 업데이트
    서비스 B: 정산 배치가 `orders` → `users` 순서로 업데이트

    동시에 돌면 거의 확정적으로 데드락. 락 순서를 통일해야 합니다.

## 트랜잭션 안에서 외부 API 호출 금지

!!! danger "트랜잭션 안에 외부 API 호출을 넣지 않는다"
    ```
    BEGIN
      UPDATE orders SET status = 'paid' WHERE id = 1;
      response = httpPost("https://payment.example.com/charge", ...)  -- 금지
      UPDATE orders SET payment_response = response;
    COMMIT
    ```

    **문제점:**

    - 외부 API가 30초 걸리면 트랜잭션도 30초 → 행 락 30초 유지
    - 외부 API 타임아웃 시 트랜잭션 롤백되지만 **결제는 이미 이뤄졌을 수 있음**
    - MVCC에서는 이 트랜잭션이 열려 있는 동안 VACUUM이 막힘

    **해결**: 외부 호출은 트랜잭션 밖에서, 결과를 **Outbox 패턴**으로 DB에 저장 후 별도 워커가 발행. [백엔드 가이드의 Outbox 섹션 참고]

## 긴 트랜잭션의 비용

| 영향 | 설명 |
|------|------|
| 락 점유 | 다른 요청들이 대기하며 스레드/커넥션 고갈 |
| MVCC bloat | 과거 버전이 정리되지 못해 테이블·인덱스 팽창 |
| WAL 팽창 | 커밋 전까지 WAL을 보존해야 하므로 디스크 사용량 증가 |
| 복제 지연 | 대용량 WAL이 스탠바이로 흘러가며 lag 증가 |

**목표**: 하나의 트랜잭션이 **100ms 이내**에 끝나도록 설계. 배치성 대규모 업데이트는 **청크 단위**로 나눠 각각 커밋.

## 자주 하는 실수

!!! warning "실수 1 — SELECT 결과로 UPDATE 값 계산"
    ```sql
    -- Bad: 두 동시 트랜잭션이 같은 값을 읽고 각자 -1
    x = SELECT stock FROM products WHERE id=1;
    UPDATE products SET stock = x - 1 WHERE id=1;

    -- Fix: 원자적 감소
    UPDATE products SET stock = stock - 1
    WHERE id = 1 AND stock > 0
    RETURNING stock;
    ```

!!! warning "실수 2 — 애플리케이션 예외 시 ROLLBACK 누락"
    `try/finally`에서 예외 발생 시 커넥션 풀에 **열린 트랜잭션 상태의 커넥션**이 돌아가 다음 요청을 오염시킵니다. 모든 프레임워크에는 "트랜잭션 템플릿"이 있으니 그것을 쓰고, 직접 `BEGIN`을 쓰지 마세요.

!!! warning "실수 3 — 한 요청당 여러 트랜잭션"
    ORM 설정에 따라 메서드마다 트랜잭션이 열렸다 닫힐 수 있습니다. 요청 단위로 하나의 트랜잭션이 도는지 확인 (`@Transactional`, `OpenSessionInView`, 미들웨어 등).

!!! warning "실수 4 — 읽기 전용 트랜잭션 미지정"
    조회만 하는 트랜잭션에는 `SET TRANSACTION READ ONLY`를 붙이면 DB가 최적화하고, 실수로 UPDATE가 들어가는 것도 막힙니다.

## 체크리스트

- [ ] 우리 서비스의 기본 격리 수준을 알고 있다
- [ ] 동시 증감(재고, 잔고)은 조건부 UPDATE 또는 `FOR UPDATE`로 막고 있다
- [ ] 트랜잭션 안에 외부 API/네트워크 호출이 없다
- [ ] `lock_timeout` / `innodb_lock_wait_timeout`을 명시적으로 설정했다
- [ ] 락 취득 순서가 전체 코드에서 일관된다 (id 오름차순 등)
- [ ] 긴 배치는 청크로 나눠 각각 커밋한다
- [ ] 분석/리포트 쿼리는 읽기 전용 리플리카를 쓴다

## 더 읽을거리

- 『Designing Data-Intensive Applications』 7장 "Transactions" — 격리 수준을 가장 명확히 설명
- Martin Kleppmann — "Hermitage" (격리 수준 실측 테스트)
- PostgreSQL 공식 문서 — "Concurrency Control"
- Jepsen 리포트 — 각 DB의 격리 수준 실제 보장 범위를 실험으로 검증
