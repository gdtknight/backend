---
title: 데이터베이스와 SQL
description: 백엔드에서 가장 자주 병목과 장애의 진원지가 되는 DB를 다루는 법
---

# 5. 데이터베이스와 SQL

> "백엔드의 절반은 DB 문제입니다."

서비스의 성능, 안정성, 데이터 정합성은 결국 데이터베이스 위에서 결정됩니다. 애플리케이션 코드는 실패하면 재시작으로 복구되지만, DB는 한 번 잘못된 데이터를 쓰면 되돌리기 어렵고, 잘못된 쿼리 하나가 전체 서비스를 멈추게 할 수 있습니다. 이 챕터는 ORM 뒤에 가려진 **DB의 실제 동작**을 이해하고, 운영 환경에서 살아남는 쿼리·스키마·마이그레이션을 작성할 수 있게 하는 것을 목표로 합니다.

## 왜 이게 중요한가

신입 엔지니어가 가장 먼저 부딪히는 프로덕션 이슈의 패턴은 대체로 다음 중 하나입니다.

- **특정 API가 피크 시간에만 느려진다** — 누락된 인덱스, 혹은 N+1
- **가끔 주문이 중복 생성된다** — 트랜잭션·격리 수준 오해
- **배포 직후 DB 커넥션이 고갈된다** — 마이그레이션 락, 혹은 풀 크기 미스
- **통계가 맞지 않는다** — SELECT 시점의 MVCC 스냅샷을 이해하지 못함

이 모든 문제는 **DB가 내부적으로 어떻게 동작하는가**를 알면 코드 리뷰 단계에서 잡을 수 있습니다. 그리고 DB 문제는 대체로 **모니터링으로 늦게 드러나고, 수정 비용은 비싸기 때문에** 처음부터 올바르게 설계하는 편이 훨씬 쌉니다.

## 이 챕터의 지도

<div class="grid cards" markdown>

-   :material-database-search: **SQL 기본기**

    ---

    JOIN, 윈도우 함수, CTE, EXPLAIN을 읽는 법. ORM이 해주지 않는 것들.

    [:octicons-arrow-right-24: 읽기](sql-basics.md)

-   :material-file-tree: **인덱스의 원리**

    ---

    B-tree 구조, 복합 인덱스의 컬럼 순서, 인덱스가 **안 타는** 10가지 상황.

    [:octicons-arrow-right-24: 읽기](indexes.md)

-   :material-swap-horizontal: **트랜잭션과 격리 수준**

    ---

    ACID의 실제 보장 범위, 4개 격리 수준과 3개 현상, MVCC, 락.

    [:octicons-arrow-right-24: 읽기](transactions.md)

-   :material-counter: **N+1과 쿼리 최적화**

    ---

    ORM이 숨긴 N+1을 감지하고 제거하는 법. Eager loading과 DataLoader.

    [:octicons-arrow-right-24: 읽기](n-plus-1.md)

-   :material-database-sync: **마이그레이션**

    ---

    Zero-downtime 스키마 변경, expand-migrate-contract, append-only 규칙.

    [:octicons-arrow-right-24: 읽기](migrations.md)

</div>

## 이 챕터를 끝내면 할 수 있게 되는 것

- 내가 쓴 쿼리의 `EXPLAIN` 결과를 읽고 Seq Scan과 Index Scan을 구분할 수 있다
- 복합 인덱스를 설계할 때 컬럼 순서를 근거 있게 정할 수 있다
- 격리 수준별로 어떤 현상이 허용되는지 설명하고, 우리 서비스가 어느 레벨로 돌아가는지 안다
- ORM 코드에서 N+1이 터지는 지점을 예측하고, 쿼리 로그로 검증할 수 있다
- 프로덕션 테이블에 컬럼을 추가·삭제하는 마이그레이션을 **다운타임 없이** 작성할 수 있다

!!! abstract "DB 작업 전 항상 묻는 3가지 질문"
    1. **이 쿼리는 어떤 인덱스를 타는가?** — `EXPLAIN`으로 확인했는가
    2. **이 트랜잭션은 언제 커밋되는가?** — 외부 API 호출이 트랜잭션 안에 있지 않은가
    3. **이 마이그레이션은 이전 앱 버전과 호환되는가?** — 롤백 가능한가

## 전제 지식

이 챕터는 아래를 전제합니다.

- SELECT/INSERT/UPDATE/DELETE 문을 하나씩은 써 본 경험
- 기본키·외래키·UNIQUE 제약의 개념
- 하나 이상의 DB 엔진(PostgreSQL/MySQL 등) 클라이언트 사용 경험

내용은 PostgreSQL을 기준으로 서술하지만, MySQL/MariaDB에서의 차이점은 필요할 때마다 명시합니다. Oracle·SQL Server 등 상용 DB는 원리는 같지만 구문과 락 전략에 차이가 있으므로 공식 문서를 함께 참고하세요.

## 더 읽을거리

- 『Database Internals』 — Alex Petrov (스토리지·분산 양쪽 모두)
- 『Designing Data-Intensive Applications』 — Martin Kleppmann (7장 트랜잭션, 8장 분산 트랜잭션)
- 『SQL Performance Explained』 — Markus Winand ([use-the-index-luke.com](https://use-the-index-luke.com) 무료 공개)
- PostgreSQL 공식 문서 — 특히 "Performance Tips"와 "Concurrency Control"

---

**Next:** [SQL 기본기 →](sql-basics.md)
