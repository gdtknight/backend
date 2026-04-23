---
title: N+1과 쿼리 최적화
description: ORM이 숨긴 N+1을 감지하고 제거하는 법
---

# N+1과 쿼리 최적화

N+1은 "한 번의 쿼리로 N개 항목을 가져온 뒤, **각 항목마다 추가 쿼리 한 번씩** 날려서 총 1+N 번의 쿼리를 실행하는" 안티패턴입니다. 신입 코드에서 가장 흔한 성능 문제이자, 스테이징에서는 잡히지 않고 **트래픽이 늘어야 보이는** 유형의 버그입니다.

## 왜 이게 중요한가

- 목록이 10개일 땐 11개 쿼리 (= 눈에 안 띔)
- 실제 피크에서는 100개, 1000개가 한 번에 (= DB CPU 폭등)
- ORM의 lazy loading이 자동으로 만들어주기 때문에 **코드만 봐서는 안 보임**
- DB 커넥션 풀 고갈의 가장 흔한 원인

> 쿼리 수는 **데이터 수에 따라 달라지면 안 됩니다.** 고정된 개수로 줄이는 것이 목표입니다.

## 전형적인 N+1 코드

```python
# 주문 목록을 가져오고, 각 주문의 사용자 이름을 출력
orders = Order.objects.filter(status='paid')  # 1) SELECT ... FROM orders
for order in orders:
    print(order.user.name)                    # 2) SELECT ... FROM users WHERE id=?  ← N번
```

실제 SQL 로그:

```sql
SELECT id, user_id, total FROM orders WHERE status='paid';   -- 1회
SELECT id, name FROM users WHERE id = 101;                    -- 1
SELECT id, name FROM users WHERE id = 102;                    -- 2
SELECT id, name FROM users WHERE id = 103;                    -- 3
-- ... 주문 수만큼 반복 ...
```

100건이면 101쿼리. 1000건이면 1001쿼리. **DB는 이걸 견디도록 만들어진 구조가 아닙니다.**

## 감지 방법

### 1. 개발 환경에서 모든 SQL 로그 ON

팀 규칙으로 만드세요. 로컬 개발 중에 쿼리 로그를 보지 않는 팀은 N+1을 프로덕션에서 찾게 됩니다.

=== "Django"
    ```python
    # settings.py (dev)
    LOGGING = {
        'loggers': {
            'django.db.backends': {'level': 'DEBUG'},
        }
    }
    ```

=== "Hibernate (JPA)"
    ```yaml
    # application-dev.yml
    spring:
      jpa:
        show-sql: true
        properties:
          hibernate.format_sql: true
    logging:
      level:
        org.hibernate.SQL: DEBUG
        org.hibernate.orm.jdbc.bind: TRACE
    ```

=== "Sequelize / Prisma"
    ```ts
    // Prisma
    new PrismaClient({ log: ['query'] })
    ```

### 2. 테스트에 쿼리 카운트 단언

```python
# 가상의 헬퍼
with assert_num_queries(2):
    render_order_list()  # 2를 넘으면 실패
```

비즈니스 로직 테스트에 이 단언을 넣어두면, 나중에 누가 lazy 관계를 추가했을 때 **자동으로 잡힙니다**.

### 3. 관찰성에서 "요청당 쿼리 수" 메트릭

각 span의 DB child span 수를 히스토그램으로 기록하고, **p95가 10을 넘으면 알람**. 이건 이미 운영 중인 서비스에서 숨어 있는 N+1을 찾는 가장 효과적인 방법입니다.

## 해결책

### A. Eager Loading (JOIN FETCH, Include)

관계를 **미리 JOIN으로** 가져오도록 지정합니다.

=== "Django"
    ```python
    # 외래키: select_related (INNER JOIN 한 번)
    orders = Order.objects.filter(status='paid').select_related('user')

    # 역참조/M2M: prefetch_related (별도 쿼리지만 IN으로 묶음)
    users = User.objects.prefetch_related('orders')
    ```

=== "JPA"
    ```java
    @Query("SELECT o FROM Order o JOIN FETCH o.user WHERE o.status = 'paid'")
    List<Order> findPaidOrdersWithUser();
    ```

=== "Prisma"
    ```ts
    const orders = await prisma.order.findMany({
      where: { status: 'paid' },
      include: { user: true },
    });
    ```

!!! warning "Eager Loading의 함정"
    - **Cartesian product**: 여러 1:N 관계를 한 번에 JOIN FETCH 하면 행 수가 곱으로 폭발. 1차는 JOIN, 2차부터는 별도 IN 쿼리로 쪼개는 게 대부분 빠름
    - **불필요한 컬럼**: eager loading은 모든 컬럼을 가져오므로, 진짜 필요한 컬럼만 뽑는 DTO 쿼리가 더 나을 때도 있음
    - **모든 관계 eager 는 금물**: 기본은 lazy, 필요한 경로에 한해 명시적으로 eager

### B. 배치로 쪼개기 (IN 쿼리)

관계 지정이 어렵거나, JOIN 비용이 클 때는 **두 번의 쿼리**로 해결합니다.

```python
orders = Order.objects.filter(status='paid')
user_ids = {o.user_id for o in orders}
users = {u.id: u for u in User.objects.filter(id__in=user_ids)}  # 1번 IN 쿼리
for order in orders:
    print(users[order.user_id].name)
```

쿼리 수는 `1 + 1 = 2`. N과 무관해집니다.

### C. DataLoader 패턴 (batch + cache)

GraphQL이나 복잡한 그래프 조회에서 널리 쓰이는 패턴. 요청당 하나의 **로더 인스턴스**가:

1. 같은 이벤트 루프 틱 안에서 요청된 키들을 모음
2. 한 번의 `batchFn([keys])` 로 DB 조회
3. 같은 키는 캐시해서 중복 호출을 합침

```mermaid
sequenceDiagram
    participant Resolver1
    participant Resolver2
    participant Loader as UserLoader
    participant DB

    Resolver1->>Loader: load(1)
    Resolver2->>Loader: load(2)
    Resolver1->>Loader: load(1)
    Note over Loader: 틱 끝, 키 [1, 2] 수집
    Loader->>DB: SELECT * FROM users WHERE id IN (1, 2)
    DB-->>Loader: rows
    Loader-->>Resolver1: user(1)
    Loader-->>Resolver2: user(2)
    Loader-->>Resolver1: user(1) (캐시)
```

DataLoader는 **요청(request) 범위**에서만 살아야 합니다. 전역 싱글톤으로 만들면 사용자 간 데이터가 섞입니다.

### D. 집계는 집계 쿼리로

"사용자별 주문 수"를 코드에서 세지 말고 SQL에서 세세요.

```sql
-- Bad: 사용자 목록 받고, 각 사용자마다 COUNT 쿼리 N번
-- Good: 한 번에
SELECT u.id, COALESCE(c.order_count, 0) AS order_count
FROM users u
LEFT JOIN (
  SELECT user_id, COUNT(*) AS order_count
  FROM orders
  GROUP BY user_id
) c ON c.user_id = u.id;
```

## JOIN 재작성 vs IN으로 쪼개기

둘 다 N+1을 없애지만 성능 특성이 다릅니다.

| 접근 | 장점 | 단점 |
|------|------|------|
| **JOIN** | 왕복 1회, 옵티마이저가 최적화 | 넓은 행(wide row), Cartesian 위험 |
| **IN 쪼개기** | 메모리 효율 좋음, 각 쿼리가 단순 | 왕복 2회, IN 리스트가 크면 쿼리 자체가 무거움 |

### IN 리스트 크기 제한

- PostgreSQL: 수만 개도 기능적으로는 가능하지만 **파싱·계획 비용**이 커짐
- **수백 개를 넘기면** 임시 테이블 또는 `VALUES` 절로 JOIN하는 게 더 빠를 때가 많음
- Oracle: 1000개 제한 있음 → 청크로 쪼개야 함

## 배치 INSERT/UPDATE

N+1의 쌍둥이 형제는 **루프를 돌며 INSERT**입니다.

```sql
-- Bad
for row in rows:
    INSERT INTO items (a, b) VALUES (?, ?)

-- Good: multi-row insert
INSERT INTO items (a, b) VALUES
  (1, 'x'),
  (2, 'y'),
  (3, 'z');
```

대량 업데이트도 마찬가지.

```sql
-- 케이스별 UPDATE를 한 번에
UPDATE users u
SET tier = v.tier
FROM (VALUES (1, 'gold'), (2, 'silver'), (3, 'bronze')) AS v(id, tier)
WHERE u.id = v.id;
```

!!! tip "배치 크기 가이드"
    한 번에 너무 많으면 WAL·락·메모리 모두 부담. **배치당 500~5000건**이 보통 적당합니다. 반드시 청크 단위로 각각 커밋하고, 실패 시 재시도 가능하도록 멱등하게 작성.

## 쿼리 프로파일링 도구

- PostgreSQL: `pg_stat_statements` (누적 쿼리 통계), `auto_explain` (느린 쿼리 자동 계획 로깅)
- MySQL: `performance_schema`, `slow_query_log`
- APM: Datadog / New Relic / Sentry의 DB 모니터링 기능. **요청별로 실제 쿼리 수와 시간** 확인 가능

## 자주 하는 실수

!!! warning "실수 1 — eager loading 기본 설정"
    모든 관계를 eager로 바꿔 N+1을 "해결"하면, 이번엔 **불필요한 JOIN**이 모든 요청에 붙어 DB가 느려집니다. 기본은 lazy, 필요한 경로에 한해 eager를 지정.

!!! warning "실수 2 — 뷰 렌더링에서 관계 호출"
    템플릿/직렬화에서 `order.user.company.name` 같은 깊은 체인을 호출하면 각 레벨에서 N+1이 터집니다. 직렬화에 들어가기 전에 필요한 데이터를 모두 준비.

!!! warning "실수 3 — 테스트에선 데이터 1건, 프로덕션에선 1000건"
    단위 테스트가 `seed 1건` 으로만 돌면 N+1이 잡히지 않습니다. 성능 테스트 데이터셋(수천 건)과 쿼리 카운트 단언을 함께 둬야 합니다.

!!! warning "실수 4 — 반복문에서 save() 호출"
    ORM의 `save()`는 대부분 단건 INSERT/UPDATE. 1만 건 처리한다면 1만 쿼리. `bulk_create` / `saveAll` / `createMany` 를 쓰세요.

## 체크리스트

- [ ] 개발 환경에서 모든 SQL 쿼리가 로그에 찍힌다
- [ ] 목록을 반환하는 엔드포인트에 쿼리 카운트 단언 테스트가 있다
- [ ] 관계는 기본 lazy, 경로별로 필요한 것만 eager 지정한다
- [ ] 루프 안에서 단건 쿼리를 날리지 않는다 (IN 쿼리 또는 DataLoader)
- [ ] 대량 INSERT/UPDATE는 multi-row 또는 청크 배치를 쓴다
- [ ] APM이나 `pg_stat_statements`로 "요청당 쿼리 수"를 모니터링한다

## 더 읽을거리

- Vlad Mihalcea — "How to detect the N+1 query problem" 블로그 시리즈
- 『High Performance MySQL』 — 6장 쿼리 최적화
- PostgreSQL 공식 문서 — `auto_explain`, `pg_stat_statements`
- DataLoader 공식 저장소 (graphql/dataloader) — 원 저자가 쓴 설명이 가장 명료
