---
title: 마이그레이션
description: Zero-downtime 스키마 변경, expand-migrate-contract, append-only 원칙
---

# 마이그레이션

스키마는 코드와 함께 진화합니다. 그리고 프로덕션 DB는 절대 리셋할 수 없습니다. 이 페이지는 **운영 중인 서비스를 멈추지 않고** 스키마를 바꾸는 원칙과 절차를 정리합니다.

## 왜 이게 중요한가

마이그레이션은 **DB 작업인 동시에 배포 작업**입니다. 잘못 쓰면:

- 배포 중 5분 다운타임 (컬럼 추가하는 동안 테이블 락)
- 롤백 불가능 (이미 드롭한 컬럼은 돌아오지 않음)
- 새 앱과 이전 앱 버전이 **동시에 돌 때** 한쪽이 깨짐 (블루/그린·카나리아 배포 시)
- 커넥션 풀 고갈 (긴 DDL이 모든 쓰기를 블록)

신입이 가장 자주 저지르는 실수는 "로컬에서 동작하는 마이그레이션"을 프로덕션 규모의 데이터에 그대로 돌리는 것입니다. 로컬의 `users` 1000행에 `ALTER TABLE`은 100ms, 프로덕션의 1억 행에는 2시간입니다.

## 마이그레이션 도구의 공통 사상

구체적인 도구는 언어별로 다르지만 공통 구조가 있습니다.

| 도구 | 언어 | 특징 |
|------|------|------|
| **Flyway** | JVM (범용) | SQL 파일 기반, 버전 숫자 |
| **Liquibase** | JVM (범용) | XML/YAML/SQL, 변경 세트 |
| **Alembic** | Python (SQLAlchemy) | 파이썬 파일, auto-generate |
| **ActiveRecord Migrations** | Ruby on Rails | 루비 DSL |
| **Prisma Migrate / Knex / TypeORM** | Node.js | TS/JS |
| **sqlx-cli / sea-orm-cli** | Rust | SQL 파일 |

공통 원칙:

1. 각 마이그레이션에 **버전 번호** (타임스탬프 또는 증가하는 숫자)
2. DB에 **적용 이력 테이블** (`schema_migrations` 등)을 자동 관리
3. 순서대로, 한 번씩만 실행
4. 파일은 **append-only**

## 절대 이미 적용된 마이그레이션을 수정하지 않는다

!!! danger "이미 적용된 마이그레이션은 절대 수정하지 않는다"
    - 팀원의 DB와 스테이징 DB에는 **이전 버전**이 이미 적용되어 있음
    - 파일을 바꾸면 환경마다 **서로 다른 상태**가 되어 디버깅 지옥
    - 도구에 따라 체크섬 검증으로 **배포 실패** 유발

    **실수했을 땐 새로운 마이그레이션으로 수정**. 예: 인덱스를 잘못 만들었으면 `V0042__drop_bad_index.sql`, `V0043__create_correct_index.sql`.

## 하위 호환 — Expand, Migrate, Contract

Zero-downtime 배포의 핵심 패턴. 스키마 변경을 **세 단계**로 나눕니다.

```mermaid
stateDiagram-v2
    [*] --> Expand: 1. 새 구조 추가 (기존과 공존)
    Expand --> Migrate: 2. 데이터 이전 + 앱 전환
    Migrate --> Contract: 3. 이전 구조 제거
    Contract --> [*]
```

### 단계별 내용

- **Expand**: 새로운 컬럼/테이블을 **추가**만. 기존 앱은 여전히 이전 구조로 동작 가능
- **Migrate**: 앱을 새 구조를 읽고 쓰도록 배포. 필요하면 데이터 백필
- **Contract**: 아무도 이전 구조를 쓰지 않는 것이 확인된 뒤 **제거**

각 단계 사이에 **배포와 안정화**가 들어가므로, 보통 하나의 스키마 변경이 **여러 릴리즈에 걸쳐** 완성됩니다.

## 컬럼 추가 — 단계별

`orders` 테이블에 `payment_method` 컬럼을 추가한다고 합시다.

### 1단계 — Nullable 추가

```sql
-- V001__add_payment_method_to_orders.sql
ALTER TABLE orders ADD COLUMN payment_method VARCHAR(32) NULL;
```

- 대부분의 DB에서 **Nullable 컬럼 추가는 메타데이터 변경만** 하므로 빠름 (PG 11+, MySQL 8+는 instant)
- `NOT NULL DEFAULT 'x'` 는 **전체 행을 다시 써야** 할 수 있음 → 큰 테이블에서 장애 유발

### 2단계 — 앱 배포 (컬럼을 읽고 쓰기 시작)

- 신규 INSERT부터 값이 채워짐
- 기존 행은 `NULL`

### 3단계 — 백필

```sql
-- 청크로 나눠서
UPDATE orders SET payment_method = 'unknown'
WHERE id BETWEEN 1 AND 10000 AND payment_method IS NULL;
-- 반복
```

또는 배치 스크립트/워커로. **한 번의 큰 UPDATE는 금지** (WAL 폭발, 락, 복제 지연).

### 4단계 — NOT NULL 제약 추가

```sql
ALTER TABLE orders ALTER COLUMN payment_method SET NOT NULL;
```

PostgreSQL 12+는 `CHECK (payment_method IS NOT NULL) NOT VALID` → `VALIDATE CONSTRAINT` 로 나눠서 락 시간을 줄일 수 있습니다.

## 컬럼 삭제 — 단계별

삭제는 **추가의 역순**입니다.

1. 앱에서 해당 컬럼 참조 제거 (읽기/쓰기 모두)
2. 충분한 기간(최소 1~2 릴리즈) 관찰 — 혹시 남아 있는 코드·쿼리 발견 시 복구 가능
3. `ALTER TABLE ... DROP COLUMN`

!!! warning "바로 DROP 하지 않는 이유"
    - 누락된 코드 경로에서 여전히 컬럼을 읽고 있을 수 있음
    - 읽기 리플리카의 리포트 쿼리가 아직 컬럼을 참조할 수 있음
    - 긴급 롤백 시 이전 앱 버전이 컬럼을 기대할 수 있음

## 컬럼 이름 변경 — 절대 제자리에서 안 함

!!! danger "컬럼 이름을 제자리에서(rename) 바꾸지 않는다"
    `RENAME COLUMN` 한 순간 이전 앱 버전은 즉시 깨집니다 (blue/green, canary, rolling 모두).

    **정석 절차 (Parallel Change)**:

    1. 새 이름의 컬럼 추가
    2. 앱: 쓰기는 **양쪽에** (둘 다 써 주기)
    3. 읽기는 새 컬럼
    4. 백필 완료
    5. 앱: 쓰기도 새 컬럼만
    6. 이전 컬럼 드롭

## 타입 변경

타입 변경은 거의 항상 테이블 rewrite입니다. 대부분 **새 컬럼 추가 + 백필 + 스왑** 패턴으로 처리.

| 변경 | 권장 방식 |
|------|-----------|
| `VARCHAR(10)` → `VARCHAR(20)` | 대부분 안전 (길이 늘리기) |
| `VARCHAR` → `TEXT` (PG) | 안전 |
| `INT` → `BIGINT` | 테이블 rewrite → 새 컬럼 + 스왑 |
| `NULL` → `NOT NULL` | 조건부 CHECK 단계로 |
| `DECIMAL(10,2)` → `DECIMAL(12,4)` | 수정 안 되면 새 컬럼 + 백필 |

## 큰 테이블에 인덱스 추가

```sql
-- Bad: ACCESS EXCLUSIVE 락, 쓰기 전부 블록
CREATE INDEX idx_orders_user_id ON orders (user_id);

-- Good (PostgreSQL)
CREATE INDEX CONCURRENTLY idx_orders_user_id ON orders (user_id);
```

- `CONCURRENTLY`는 **트랜잭션 밖**에서만 실행 가능
- 실패 시 `INVALID` 상태의 인덱스가 남을 수 있으니, 실패하면 `DROP INDEX CONCURRENTLY` 후 재생성
- MySQL은 `ALGORITHM=INPLACE, LOCK=NONE` 옵션 확인

!!! tip "마이그레이션 도구에서 CONCURRENTLY"
    대부분 도구는 기본적으로 각 마이그레이션을 트랜잭션으로 감쌉니다. `CONCURRENTLY`는 트랜잭션 밖에서만 돌아가므로, 도구별로 **"비트랜잭션 마이그레이션"** 설정(예: Alembic `op.execute(text(...))` + transactional=False, Flyway `-- noTransaction`)을 찾아 적용해야 합니다.

## 제약 조건 추가

외래키·CHECK 제약을 추가할 때도 주의.

```sql
-- Bad: 전체 행 검증하며 락
ALTER TABLE orders ADD CONSTRAINT fk_user FOREIGN KEY (user_id) REFERENCES users(id);

-- Good: 두 단계
ALTER TABLE orders ADD CONSTRAINT fk_user
  FOREIGN KEY (user_id) REFERENCES users(id) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT fk_user;  -- 락이 약함
```

## 마이그레이션은 앱 배포 **전** 실행

CI/CD 파이프라인 순서:

```mermaid
flowchart LR
    A[Build] --> B[Run migrations]
    B --> C[Deploy app v2]
    C --> D[Healthcheck]
    D --> E[Traffic shift]
```

- 마이그레이션은 **이전 앱 버전과 호환**되어야 함 (= Expand만 포함)
- 앱 배포 중 롤링 업그레이드로 v1과 v2가 공존 → 이 기간 동안 스키마는 **양쪽 모두**와 호환되어야 함
- Contract(삭제·제약 강화)는 **별도 릴리즈**로, 앱 완전 전환 후

## 데이터 백필

백필(backfill)은 코드가 아니라 **운영 작업**입니다.

- **청크 단위**로 처리 (500~5000건, 매 청크 커밋)
- **멱등**하게 (`WHERE new_col IS NULL`을 조건에 넣어 재실행 안전)
- **진행 상황 로그** (몇 건 처리됐는지 주기적으로)
- **부하 조절** (청크 사이 `sleep`, 야간 실행, 또는 속도 제한)
- 가능하면 **마이그레이션 도구 밖의 별도 스크립트/워커**로 실행 — 마이그레이션 안에서 큰 UPDATE를 넣으면 배포가 걸려 있음

## 롤백 전략

- **앞으로만 굴린다 (roll-forward)**: 되돌리는 마이그레이션을 새로 작성하는 게 원칙. `down` 마이그레이션은 로컬 개발 편의용
- **데이터 변경 마이그레이션은 롤백 어려움** — 특히 `DELETE` 또는 타입 변경 후 데이터 포맷 변경
- **항상 배포 전 프로덕션 규모 스테이징에서 드라이런** — 실행 시간, 락 시간, 디스크 증가 측정

!!! example "드라이런 실패 사례"
    로컬 `users` 1만 행에서 `ALTER TABLE ... ADD COLUMN phone VARCHAR(32) NOT NULL DEFAULT ''` 는 0.1초. 프로덕션 5000만 행에서는 **40분간 전체 쓰기 락**. NOT NULL + DEFAULT는 테이블 rewrite를 유발하므로 반드시 Nullable + 백필로 나눠야 합니다 (MySQL 8 이하, 오래된 PG 버전).

## 자주 하는 실수

!!! warning "실수 1 — 마이그레이션에서 애플리케이션 로직 실행"
    마이그레이션 안에서 HTTP 호출·외부 시스템 동기화·복잡한 비즈니스 로직 실행 금지. 마이그레이션은 **스키마와 데이터 형태**에만 관여해야 합니다.

!!! warning "실수 2 — 개발 DB와 프로덕션 DB 스키마 드리프트"
    로컬에서만 `ALTER TABLE`을 돌리고 마이그레이션 파일을 만들지 않으면, 스테이징/프로덕션 배포 시 차이 발생. **모든 스키마 변경은 마이그레이션 파일로만**.

!!! warning "실수 3 — 환경별로 다른 마이그레이션"
    "프로덕션에만 적용할 마이그레이션" 을 만들면 환경이 갈라져서 이후 마이그레이션이 예측 불가. 한 세트로 유지.

!!! warning "실수 4 — CI 없이 머지"
    마이그레이션 파일은 **CI에서 깨끗한 DB에 적용해보는 테스트**가 반드시 있어야 합니다. 문법 오류, 순서 꼬임을 머지 전에 잡아야 함.

## 체크리스트

- [ ] 내가 쓴 마이그레이션은 **이전 앱 버전과 호환**된다
- [ ] 컬럼 추가는 **Nullable**로, 백필은 **청크**로, NOT NULL은 별도 릴리즈
- [ ] 컬럼 이름 변경은 **Parallel Change** 패턴을 따른다
- [ ] 큰 테이블 인덱스는 `CREATE INDEX CONCURRENTLY` (PG) 또는 온라인 DDL (MySQL)
- [ ] 이미 적용된 마이그레이션 파일은 절대 수정하지 않는다
- [ ] 프로덕션 규모의 스테이징에서 **드라이런**으로 실행 시간과 락을 측정했다
- [ ] CI에서 마이그레이션이 깨끗한 DB에 적용되는지 테스트한다
- [ ] 백필은 마이그레이션이 아닌 별도 스크립트/워커로 멱등하게 실행한다

## 더 읽을거리

- 『Refactoring Databases』 — Scott Ambler, Pramod Sadalage (Parallel Change 원조)
- 『Database Reliability Engineering』 — Laine Campbell, Charity Majors
- GitLab Engineering — "PostgreSQL lock monitoring" (운영 중 락 관찰법)
- Martin Fowler — "Evolutionary Database Design"
