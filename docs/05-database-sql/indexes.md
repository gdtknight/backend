---
title: 인덱스의 원리
description: B-tree 구조, 복합 인덱스의 컬럼 순서, 인덱스가 안 타는 10가지 상황
---

# 인덱스의 원리

"인덱스를 걸었는데도 느리다"는 신입의 대표 질문입니다. 원인은 거의 언제나 **인덱스가 실제로 사용되지 않고 있다**는 것입니다. 이 페이지는 인덱스가 내부적으로 어떻게 생겼고, **언제 타고 언제 안 타는지**를 원리부터 설명합니다.

## 왜 이게 중요한가

인덱스는 **읽기 성능을 위해 쓰기 비용을 지불하는** 자료구조입니다. 아무 데나 걸면:

- **쓰기**가 느려짐 (INSERT/UPDATE/DELETE마다 모든 인덱스를 갱신)
- **디스크 용량**을 차지 (큰 테이블의 인덱스 하나가 수십 GB)
- **플래너를 헷갈리게** 해서 엉뚱한 인덱스를 타게 만들 수 있음

반대로 필요한 인덱스가 없으면 피크 시간에 Seq Scan이 CPU와 I/O를 다 먹으며 장애를 만듭니다. 인덱스는 **필요한 곳에, 필요한 순서로, 최소한으로** 거는 것이 원칙입니다.

## B-tree — 기본 구조

관계형 DB의 기본 인덱스는 **B-tree** (정확히는 B+tree)입니다. 핵심 특성은:

- **정렬된** 키를 트리로 보관
- 각 노드에 여러 키가 들어감 (팬아웃이 큼 → 트리 높이가 낮음)
- 리프 노드가 이중 연결 리스트로 연결 → **범위 스캔**이 빠름

```mermaid
graph TD
    Root["Root: [50, 100]"]
    N1["Internal: [20, 35]"]
    N2["Internal: [65, 80]"]
    N3["Internal: [120, 150]"]
    L1["Leaf: 10→15→20"]
    L2["Leaf: 25→30→35"]
    L3["Leaf: 40→45→50"]
    L4["Leaf: 55→60→65"]
    L5["Leaf: 70→75→80"]
    L6["Leaf: 85→95→100"]

    Root --> N1
    Root --> N2
    Root --> N3
    N1 --> L1
    N1 --> L2
    N1 --> L3
    N2 --> L4
    N2 --> L5
    N2 --> L6

    L1 -.-> L2
    L2 -.-> L3
    L3 -.-> L4
    L4 -.-> L5
    L5 -.-> L6
```

이 구조 덕분에 B-tree는 다음을 모두 잘합니다.

- **동등 검색** (`WHERE x = ?`): 루트에서 리프까지 `O(log N)`
- **범위 검색** (`WHERE x BETWEEN a AND b`, `>`, `<`): 리프에서 옆으로 스캔
- **ORDER BY**: 이미 정렬되어 있음 → 추가 정렬 생략 가능
- **접두 매칭** (`LIKE 'abc%'`): 같은 원리

반면 다음은 B-tree로 처리 불가:

- 전체 텍스트 검색 (`LIKE '%abc%'`)
- 집합 내 여러 값 모두 찾기 (이건 Hash로도 못 함)

## 다른 인덱스 종류

| 종류 | 용도 | DB 예시 |
|------|------|---------|
| **B-tree** | 동등·범위·정렬 (기본) | 모든 RDB |
| **Hash** | 동등 검색 전용, 빠름 | PostgreSQL 해시 인덱스 |
| **GIN** | 배열, JSONB, 전문 검색 (토큰이 여러 개) | PostgreSQL |
| **GiST** | 공간·범위 데이터 (geo, tsrange) | PostgreSQL |
| **BRIN** | 매우 큰 테이블, **물리 정렬과 연관된** 컬럼 (시계열) | PostgreSQL |
| **Bitmap** | 카디널리티 낮은 컬럼 (성별 등) | Oracle 등 |

신입이 프로덕션에서 새로 만드는 인덱스의 95%는 B-tree입니다. 나머지는 `pg_trgm` + GIN(유사도 검색), JSONB GIN 정도만 기억하면 충분합니다.

## 선택도(Selectivity)와 카디널리티

- **카디널리티**: 컬럼의 **고유 값 개수**
- **선택도**: `고유 값 개수 / 전체 행 수` → 0에 가까울수록 좋음 (= 소수의 행만 걸러짐)

`status` 컬럼이 `'pending' | 'paid' | 'cancelled'` 3개 값뿐이라면 **선택도가 낮아** 인덱스 효과가 거의 없습니다. 반면 `user_id`는 수백만 개의 고유값을 가지므로 선택도가 매우 높습니다.

!!! tip "인덱스 사용 가치 판단"
    경험칙으로, **조건이 전체 행의 5~10% 이상**을 반환하면 옵티마이저는 Seq Scan을 선택합니다. 그 경우 인덱스는 오히려 느리게 만들 수도 있습니다.

## 복합 인덱스 — 컬럼 순서의 원칙

`idx(user_id, status, created_at)` 같은 복합 인덱스의 순서는 성능을 결정합니다.

### 3가지 고려 요소

1. **WHERE 등호 조건에 자주 쓰이는 컬럼을 앞으로** (`=` 조건이 많을수록 앞쪽에)
2. **범위 조건은 뒤로** (`>`, `<`, `BETWEEN`은 뒷부분의 활용을 끊음)
3. **선택도가 높은 컬럼을 앞으로** (같은 등호 조건이면)

!!! example "실무 예시 — 3컬럼 순서 결정"
    API: "사용자 1234의 결제 완료 주문을, 최근순 20개"

    ```sql
    WHERE user_id = 1234 AND status = 'paid'
    ORDER BY created_at DESC
    LIMIT 20;
    ```

    최적 인덱스: `(user_id, status, created_at DESC)`

    - `user_id = ?` 등호 → 맨 앞
    - `status = ?` 등호, 하지만 선택도 낮음 → 두 번째
    - `created_at` 범위/정렬 → 맨 뒤, 정렬 순서까지 일치

### 접두 규칙 (leftmost prefix)

B-tree 복합 인덱스 `idx(a, b, c)`는 다음을 커버합니다.

| 쿼리 | 인덱스 사용 |
|------|-------------|
| `WHERE a = ?` | O (a 사용) |
| `WHERE a = ? AND b = ?` | O (a, b 사용) |
| `WHERE a = ? AND b = ? AND c = ?` | O (전부 사용) |
| `WHERE a = ? AND c = ?` | 부분 (a만 사용, c는 필터) |
| `WHERE b = ?` | X (b만으로는 못 탐) |
| `WHERE b = ? AND c = ?` | X |

**"왼쪽부터 끊기지 않게 연속으로 써야 한다"** 는 규칙입니다. `b`만 자주 검색한다면 별도로 `idx(b)` 또는 `idx(b, ...)`를 만들어야 합니다.

### 왜 `idx(a, b)`는 `(b)`만으로는 못 타는가

B-tree의 리프는 `(a, b)` **순서로 정렬**되어 있습니다. `a`를 고정하지 않으면 `b`는 전체 리프에 흩어져 있어, 결국 Seq Scan과 같아집니다. 사전에서 "두 번째 글자가 'b'인 단어"를 찾는 것과 같습니다 — 사전을 다 훑어야 합니다.

## 커버링 인덱스 (INCLUDE)

쿼리가 읽는 **모든 컬럼**이 인덱스에 있으면 DB는 테이블 접근을 생략합니다 (**Index Only Scan**).

```sql
-- PostgreSQL 11+
CREATE INDEX idx_orders_user_status_created
ON orders (user_id, status, created_at DESC)
INCLUDE (total_amount);

-- 이 쿼리는 테이블을 읽지 않음
SELECT total_amount
FROM orders
WHERE user_id = 1234 AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

`INCLUDE` 컬럼은 **정렬에 영향을 주지 않고**, 리프 페이지에만 저장되어 커버링만을 위해 추가하는 용도입니다. 인덱스 크기는 커지므로 남발하지 마세요.

!!! note "MySQL은 INCLUDE 없음"
    MySQL/MariaDB는 `INCLUDE`가 없어, 커버링을 원하면 모든 컬럼을 키 컬럼에 넣어야 합니다. 순서 설계에 더 신중해야 합니다.

## 인덱스가 안 타는 대표 10가지 상황

"인덱스 걸었는데 Seq Scan이 뜹니다" 사례의 원인은 거의 여기에 있습니다.

!!! danger "인덱스를 무력화하는 패턴"

    **1. 컬럼에 함수 적용**
    ```sql
    -- Bad: idx_users_email(email) 못 탐
    WHERE LOWER(email) = 'foo@bar.com'

    -- Fix A: 함수 인덱스
    CREATE INDEX idx_users_email_lower ON users (LOWER(email));
    -- Fix B: 저장 시 정규화해서 넣기
    ```

    **2. 타입 캐스트**
    ```sql
    -- Bad: user_id는 BIGINT인데 문자열로 비교 → 인덱스 못 탐
    WHERE user_id = '1234'
    ```

    **3. `LIKE '%X%'`**
    ```sql
    -- Bad: 앞에 % 있으면 B-tree 불가
    WHERE name LIKE '%kim%'
    -- Fix: pg_trgm + GIN
    ```

    **4. 암묵적 타입 변환**
    ```sql
    -- MySQL: VARCHAR 컬럼에 숫자를 비교하면 모든 행을 변환
    WHERE phone_number = 01012345678
    ```

    **5. 부정 조건 (`!=`, `NOT IN`)**
    ```sql
    -- 대부분 Seq Scan. NULL 처리도 주의
    WHERE status != 'cancelled'
    ```

    **6. `OR`로 연결된 서로 다른 컬럼**
    ```sql
    -- Bad: idx(a), idx(b) 각각 있어도 풀스캔 가능
    WHERE a = 1 OR b = 2
    -- Fix: UNION
    SELECT ... WHERE a = 1
    UNION
    SELECT ... WHERE b = 2;
    ```

    **7. 인자 순서가 다른 복합 인덱스 사용**
    ```sql
    -- idx(user_id, created_at) 있는데
    WHERE created_at > ? AND user_id = ?  -- 괜찮음 (옵티마이저가 재정렬)
    WHERE created_at > ?                   -- 못 탐 (leftmost 깨짐)
    ```

    **8. NULL과 `IS NULL`의 특이성**
    ```sql
    -- 기본 B-tree에서 NULL은 인덱스에 포함되지만, 일부 DB/설정에서 다름
    -- Partial Index로 명시하는 게 안전
    CREATE INDEX ON users (email) WHERE email IS NOT NULL;
    ```

    **9. 통계 정보가 오래됨**
    ```sql
    -- 플래너가 실제와 다른 행수를 추정하면 엉뚱한 계획을 선택
    ANALYZE orders;  -- 통계 재수집
    ```

    **10. 낮은 선택도 + 큰 행수**
    ```sql
    -- status = 'paid'가 전체의 80%라면 인덱스보다 Seq Scan이 빠름
    -- Partial Index가 해법
    CREATE INDEX ON orders (created_at)
    WHERE status = 'pending';  -- pending만 10% 이하일 때
    ```

## 쓰기 비용과 인덱스 개수

인덱스는 공짜가 아닙니다.

| 작업 | 인덱스 N개 있을 때 비용 |
|------|------------------------|
| INSERT | 테이블 + N개 인덱스 삽입 |
| UPDATE (인덱스 컬럼) | 기존 인덱스 항목 제거 + 새 항목 삽입 |
| UPDATE (인덱스 외 컬럼) | 인덱스 건드리지 않음 (HOT update, PG) |
| DELETE | 테이블 + N개 인덱스에서 제거 |

!!! tip "인덱스 수 가이드"
    - **읽기 중심 테이블**: 필요한 만큼 (5~10개도 가능)
    - **쓰기 헤비 테이블**: **5개 이내** 권장. 10개 넘으면 쓰기 레이턴시가 눈에 띄게 올라감
    - 사용되지 않는 인덱스는 **분기별로 점검**하고 삭제 (PostgreSQL: `pg_stat_user_indexes.idx_scan = 0`)

## 자주 하는 실수

!!! warning "실수 1 — UNIQUE 제약과 인덱스 혼동"
    `UNIQUE` 제약은 내부적으로 인덱스를 만듭니다. 같은 컬럼에 또 일반 인덱스를 만들 필요 없음.

!!! warning "실수 2 — 외래키에 인덱스 안 걸기"
    대부분 DB는 FK에 **자동으로 인덱스를 만들지 않습니다** (MySQL InnoDB는 예외적으로 만듦). FK 컬럼으로 JOIN/삭제할 때 풀스캔이 나오는 주요 원인. 항상 수동으로 걸어야 합니다.

!!! warning "실수 3 — ORDER BY가 인덱스 순서와 반대"
    `idx(created_at ASC)`에 `ORDER BY created_at DESC`는 PostgreSQL에서는 **Backward Scan**으로 잘 동작하지만, 복합 인덱스에서 일부 컬럼만 반대일 때는 못 탑니다. 필요시 `idx(a ASC, b DESC)`처럼 명시.

!!! warning "실수 4 — 운영 중 CREATE INDEX로 락 걸기"
    큰 테이블에서 `CREATE INDEX`는 **ACCESS EXCLUSIVE 락**을 오랫동안 잡습니다. PostgreSQL은 `CREATE INDEX CONCURRENTLY`를 반드시 써야 하며, MySQL은 `ALGORITHM=INPLACE, LOCK=NONE`을 확인해야 합니다.

## 체크리스트

- [ ] 내가 만든 인덱스의 컬럼 순서를 **등호 → 범위 → 선택도** 기준으로 설명할 수 있다
- [ ] 쓰기 헤비 테이블의 인덱스를 5개 이내로 유지한다
- [ ] 새 FK를 만들 때 인덱스도 함께 만든다
- [ ] 자주 쓰는 쿼리가 Index Only Scan을 탈 수 있는지 검토했다 (`INCLUDE` 검토)
- [ ] 프로덕션 인덱스 추가는 `CREATE INDEX CONCURRENTLY` (PG) 또는 온라인 DDL로 수행한다
- [ ] 분기별로 사용되지 않는 인덱스를 점검한다

## 더 읽을거리

- [use-the-index-luke.com](https://use-the-index-luke.com) — 인덱스 챕터 전부
- PostgreSQL 공식 문서 — "Indexes" 챕터
- 『Database Internals』 1부 — B-tree의 실제 구현
- 『SQL Performance Explained』 — 3장 "Performance and Scalability"
