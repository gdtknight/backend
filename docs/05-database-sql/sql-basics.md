---
title: SQL 기본기
description: JOIN, 윈도우 함수, CTE, EXPLAIN을 읽는 법 — ORM이 해주지 않는 것들
---

# SQL 기본기

ORM을 쓰더라도 프로덕션 쿼리의 상당수는 결국 직접 SQL로 내려가게 됩니다. 이 페이지는 **실무에서 반복해서 마주치는** SQL 패턴과, 쿼리가 느릴 때 제일 먼저 확인해야 할 `EXPLAIN`을 읽는 법을 정리합니다.

## 왜 이게 중요한가

ORM은 편의를 위해 SQL을 숨기지만, 숨긴 대가로 다음을 잘못 쓰기 쉽습니다.

- 의도한 것보다 많은 컬럼을 `SELECT` (= 불필요한 I/O)
- 집합 연산으로 될 일을 루프 + 개별 쿼리로 처리 (= N+1)
- `JOIN`으로 해결할 문제를 애플리케이션에서 조합 (= 메모리 폭발)

SQL을 도구처럼 능숙하게 쓸 수 있어야 ORM이 만든 쿼리가 이상할 때 **교정할 수 있습니다**.

## SELECT, WHERE, ORDER BY — 기본기 다시 보기

일을 하다 보면 오히려 가장 기본적인 것들에서 실수가 많습니다.

!!! danger "SELECT *를 절대 쓰지 않는다"
    - 컬럼을 추가·삭제할 때 앱이 조용히 깨질 수 있음
    - 필요 없는 컬럼까지 네트워크로 전송 (특히 TEXT/BYTEA)
    - 커버링 인덱스로 해결 가능한 쿼리가 테이블 접근을 강제함

    항상 필요한 컬럼만 명시적으로 선택하세요.

```sql
-- Bad
SELECT * FROM orders WHERE user_id = $1;

-- Good
SELECT id, status, total_amount, created_at
FROM orders
WHERE user_id = $1
ORDER BY created_at DESC
LIMIT 20;
```

`ORDER BY` 뒤에 `LIMIT`이 없는 쿼리는 **의도하지 않은 페이지네이션 실패**의 원인이 됩니다. 목록을 가져오는 쿼리는 항상 페이징해야 합니다.

## JOIN — 4가지 종류

| 종류 | 의미 | 언제 쓰나 |
|------|------|-----------|
| `INNER JOIN` | 양쪽에 매칭되는 행만 | 양쪽에 반드시 데이터가 있는 관계 (주문↔주문 아이템) |
| `LEFT JOIN` | 왼쪽은 모두, 오른쪽은 매칭되면 | 옵셔널 관계 (사용자↔프로필 이미지) |
| `RIGHT JOIN` | 오른쪽은 모두, 왼쪽은 매칭되면 | 거의 안 씀 (`LEFT JOIN`을 뒤집어 쓰는 게 관례) |
| `FULL OUTER JOIN` | 양쪽 모두 (매칭 안 되면 NULL) | 두 소스의 전수 비교 (데이터 마이그레이션 검증) |

```sql
-- LEFT JOIN: 프로필이 없는 사용자도 포함
SELECT u.id, u.email, p.display_name
FROM users u
LEFT JOIN user_profiles p ON p.user_id = u.id
WHERE u.created_at >= '2026-01-01';
```

!!! warning "LEFT JOIN 뒤 WHERE 조건의 함정"
    `LEFT JOIN` 뒤의 `WHERE`에 **오른쪽 테이블 컬럼 조건**을 넣으면 `INNER JOIN`과 같아집니다. 오른쪽 테이블에 대한 조건은 `ON` 절에 넣으세요.

    ```sql
    -- Bug: 사실상 INNER JOIN이 됨 (p.deleted_at IS NULL이 NULL 행을 버림)
    LEFT JOIN user_profiles p ON p.user_id = u.id
    WHERE p.deleted_at IS NULL

    -- Fix
    LEFT JOIN user_profiles p
      ON p.user_id = u.id AND p.deleted_at IS NULL
    ```

## GROUP BY와 HAVING

- `WHERE`는 **집계 전** 필터링
- `HAVING`은 **집계 후** 필터링

```sql
-- 2026-01 이후 가입자 중, 주문이 3건 이상인 사용자
SELECT u.id, u.email, COUNT(o.id) AS order_count
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE u.created_at >= '2026-01-01'  -- 집계 전 필터
GROUP BY u.id, u.email
HAVING COUNT(o.id) >= 3;             -- 집계 후 필터
```

!!! tip "ONLY_FULL_GROUP_BY 모드"
    MySQL 5.7+ 와 PostgreSQL은 표준을 따르기 때문에 `SELECT`에 있는 비집계 컬럼이 모두 `GROUP BY`에 있어야 합니다. 레거시 MySQL 앱에서는 암묵적으로 동작하던 쿼리가 표준 모드에서는 실패하는 경우가 있습니다.

## DISTINCT 남용 — GROUP BY / EXISTS로 대체

`DISTINCT`는 의도를 흐립니다. "중복이 왜 생겼는가"를 먼저 물어야 합니다. 대부분 `JOIN`이 기대보다 많은 행을 만든 것입니다.

```sql
-- Bad: "DISTINCT 때문에 어쩔 수 없다"의 신호
SELECT DISTINCT u.id, u.email
FROM users u
JOIN orders o ON o.user_id = u.id
WHERE o.created_at >= '2026-04-01';

-- Good: 주문 존재 여부만 확인 → EXISTS
SELECT u.id, u.email
FROM users u
WHERE EXISTS (
  SELECT 1 FROM orders o
  WHERE o.user_id = u.id
    AND o.created_at >= '2026-04-01'
);
```

`EXISTS`는 첫 번째 매칭을 찾으면 즉시 중단하므로, **"존재 여부"** 만 필요한 쿼리에서 훨씬 빠릅니다.

## 윈도우 함수 — 실사례

집계하지 않고 **각 행에 대해** 그룹 정보를 함께 내려야 할 때 씁니다.

| 함수 | 쓰임 |
|------|------|
| `ROW_NUMBER()` | 동률 없는 순번 |
| `RANK()` | 동률이 같은 순위, 다음 순위 건너뜀 (1, 2, 2, 4) |
| `DENSE_RANK()` | 동률이 같은 순위, 다음 순위 안 건너뜀 (1, 2, 2, 3) |
| `LAG(col, n)` | n행 전의 값 |
| `LEAD(col, n)` | n행 뒤의 값 |
| `SUM() OVER (...)` | 누적 합계 등 |

```sql
-- 사용자별 최근 주문 1건만 뽑기
WITH ranked AS (
  SELECT
    o.*,
    ROW_NUMBER() OVER (
      PARTITION BY o.user_id
      ORDER BY o.created_at DESC
    ) AS rn
  FROM orders o
)
SELECT * FROM ranked WHERE rn = 1;

-- 결제 간 간격 계산
SELECT
  user_id,
  paid_at,
  LAG(paid_at) OVER (PARTITION BY user_id ORDER BY paid_at) AS prev_paid_at,
  paid_at - LAG(paid_at) OVER (PARTITION BY user_id ORDER BY paid_at) AS gap
FROM payments;
```

!!! example "실무 사례 — '사용자별 N번째 행'"
    "각 사용자의 3번째 주문부터 확인하고 싶다" 같은 요구사항은 `LIMIT/OFFSET`으로는 사용자별로 처리가 안 됩니다. 윈도우 함수의 `ROW_NUMBER() OVER (PARTITION BY ...)`가 표준 해법입니다.

## CTE (WITH 절)

복잡한 쿼리를 **이름 붙인 단계**로 쪼갤 수 있어 가독성이 크게 좋아집니다.

```sql
WITH active_users AS (
  SELECT id FROM users WHERE last_login_at >= NOW() - INTERVAL '30 days'
),
recent_orders AS (
  SELECT user_id, SUM(total_amount) AS amount_30d
  FROM orders
  WHERE created_at >= NOW() - INTERVAL '30 days'
  GROUP BY user_id
)
SELECT u.id, COALESCE(r.amount_30d, 0) AS amount_30d
FROM active_users u
LEFT JOIN recent_orders r ON r.user_id = u.id;
```

!!! warning "CTE 최적화 장벽"
    PostgreSQL 11 이하와 일부 DB에서 CTE는 **옵티마이저의 경계**로 작동합니다(materialize). 최신 버전에서는 인라이닝되지만, 성능이 중요한 쿼리는 `EXPLAIN`으로 확인하세요.

### 재귀 CTE

계층 구조(조직도, 댓글 트리, 카테고리)는 재귀 CTE로 표현합니다.

```sql
-- 카테고리 트리 전체 펼치기
WITH RECURSIVE tree AS (
  SELECT id, parent_id, name, 1 AS depth
  FROM categories
  WHERE parent_id IS NULL

  UNION ALL

  SELECT c.id, c.parent_id, c.name, t.depth + 1
  FROM categories c
  JOIN tree t ON t.id = c.parent_id
)
SELECT * FROM tree ORDER BY depth, name;
```

재귀 CTE는 **깊이 제한**을 걸어 두어야 무한 루프를 막을 수 있습니다 (`WHERE depth < 10` 등).

## JOIN vs 서브쿼리 vs CTE — 성능 차이

| 방식 | 장점 | 주의점 |
|------|------|--------|
| `JOIN` | 옵티마이저가 가장 잘 최적화 | 행 수 폭발 가능 |
| 상관 서브쿼리 | 의도가 명확 | 바깥 행마다 실행 → N 번 |
| 비상관 서브쿼리(IN) | 인덱스 활용 가능 | 큰 IN 리스트는 성능 저하 |
| `EXISTS` | 존재 여부 빠름 | 값이 필요하면 못 씀 |
| CTE | 가독성 좋음 | 버전·DB에 따라 최적화 장벽 |

원칙은 **"집합 연산은 집합으로"** 입니다. 루프를 돌며 단건 쿼리를 날리는 게 가장 느립니다.

## EXPLAIN / EXPLAIN ANALYZE

쿼리가 느릴 때 **제일 먼저** 할 일은 `EXPLAIN`입니다.

- `EXPLAIN`: 실행 계획만 출력 (쿼리는 실행되지 않음)
- `EXPLAIN ANALYZE`: 실제 실행 후 계획 + 실측 시간 출력

!!! danger "EXPLAIN ANALYZE는 쿼리를 실제로 실행합니다"
    `DELETE`, `UPDATE`, `INSERT`에 `EXPLAIN ANALYZE`를 붙이면 **데이터가 바뀝니다**. 반드시 트랜잭션 안에서 실행 후 `ROLLBACK` 하세요.

    ```sql
    BEGIN;
    EXPLAIN ANALYZE DELETE FROM orders WHERE created_at < '2020-01-01';
    ROLLBACK;
    ```

### 스캔 방식 읽기

| 계획 | 의미 | 언제 좋은가 |
|------|------|-------------|
| **Seq Scan** | 테이블 전체를 순차 읽기 | 소형 테이블, 전체 행의 큰 비율을 읽을 때 |
| **Index Scan** | 인덱스를 타고 해당 행만 읽기 | 선택도가 높은(행 적은) 조건 |
| **Index Only Scan** | 인덱스만 읽고 테이블 접근 생략 | 커버링 인덱스로 모든 컬럼이 충족될 때 |
| **Bitmap Heap Scan** | 인덱스로 위치 비트맵 만든 뒤 한 번에 읽기 | 중간 선택도 (수백~수천 행) |

### 예시

```sql
EXPLAIN ANALYZE
SELECT id, total_amount
FROM orders
WHERE user_id = 123 AND status = 'paid'
ORDER BY created_at DESC
LIMIT 20;
```

```
Limit  (cost=0.43..8.47 rows=20)
  ->  Index Scan Backward using idx_orders_user_created on orders
        (actual time=0.012..0.041 rows=20 loops=1)
        Index Cond: (user_id = 123)
        Filter: (status = 'paid')
        Rows Removed by Filter: 3
Planning Time: 0.132 ms
Execution Time: 0.065 ms
```

읽는 포인트:

- **cost=0.43..8.47** — 옵티마이저의 추정 비용(단위 없음, 상대값)
- **actual time** — 실제 시간 (ms)
- **rows** — 추정치, `actual rows`와 **크게 차이나면 통계 낡음** (`ANALYZE` 수동 실행 필요)
- **Rows Removed by Filter** — 인덱스로 좁힌 뒤 추가로 버린 행 수. 많으면 인덱스 설계가 부족

!!! tip "EXPLAIN (BUFFERS, FORMAT JSON)"
    `EXPLAIN (ANALYZE, BUFFERS, VERBOSE)` 로 읽은 페이지 수까지 보면 I/O 병목을 판단할 수 있습니다. 팀의 쿼리 리뷰 문화에 꼭 넣으세요.

## 자주 하는 실수

!!! warning "실수 1 — LIKE 'X%' 와 LIKE '%X%' 혼동"
    `LIKE 'prefix%'`는 B-tree 인덱스를 탈 수 있지만 `LIKE '%word%'`는 못 탑니다. 전체 텍스트 검색이 필요하면 `pg_trgm` (GIN) 또는 전용 검색 엔진(Elasticsearch/OpenSearch) 사용.

!!! warning "실수 2 — NULL 비교"
    `WHERE col = NULL`은 **항상 false**입니다. 반드시 `IS NULL` / `IS NOT NULL`. `col != 'x'`는 NULL 행을 버린다는 점도 기억.

!!! warning "실수 3 — COUNT(*) vs COUNT(col)"
    `COUNT(*)`는 모든 행, `COUNT(col)`은 `col IS NOT NULL`인 행만. 의도에 맞는 것을 쓰세요.

!!! warning "실수 4 — OFFSET 페이지네이션"
    `OFFSET 100000 LIMIT 20`은 **앞 10만 행을 모두 읽은 뒤** 버립니다. 큰 오프셋은 커서 기반 페이지네이션(`WHERE id > last_id ORDER BY id LIMIT 20`)으로 바꾸세요.

## 체크리스트

- [ ] `SELECT *` 대신 필요한 컬럼만 명시한다
- [ ] 목록 쿼리에는 항상 `LIMIT`이 있다
- [ ] `LEFT JOIN` 뒤 오른쪽 테이블의 조건은 `ON`에 둔다
- [ ] `DISTINCT`가 보이면 `EXISTS` / `GROUP BY`로 바꿀 수 있는지 검토한다
- [ ] 1000행 이상을 건드리거나 요청마다 실행되는 쿼리는 `EXPLAIN`을 돌려봤다
- [ ] `actual rows`와 추정 `rows`가 크게 다르면 `ANALYZE`를 실행했다
- [ ] `EXPLAIN ANALYZE`를 DML에 쓸 때는 트랜잭션 안에서 `ROLLBACK` 한다

## 더 읽을거리

- 『SQL Performance Explained』 — Markus Winand
- PostgreSQL 공식 문서 — "Using EXPLAIN"
- [use-the-index-luke.com](https://use-the-index-luke.com) — 인덱스·쿼리 플랜 중심의 무료 교과서
- 『SQL Antipatterns』 — Bill Karwin
