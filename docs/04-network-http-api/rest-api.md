---
title: REST API 설계
description: 리소스 네이밍, CRUD 매핑, 페이지네이션, 응답 envelope, 에러 포맷
---

# REST API 설계

"REST처럼 보이는 API"를 만드는 것과 "REST의 정신으로 설계된 API"를 만드는 것은 다릅니다. 전자는 `GET /getUser?id=1` 수준이고, 후자는 리소스·표현·상태 전이라는 일관된 모델입니다. 이 페이지는 실무에서 검증된 REST 설계 규칙을 정리합니다.

## 왜 이게 중요한가

일관된 규칙이 없으면 API마다 **생각의 비용**이 듭니다. 클라이언트 개발자는 매 엔드포인트마다 "이건 어떻게 페이지네이션하지?", "에러가 어떤 형태로 오지?"를 묻습니다. 규칙을 못 박아두면 이 비용이 사라지고, 자동 생성 SDK·문서도 따라옵니다.

## Richardson Maturity Model

REST 성숙도를 4단계로 설명한 고전 모델.

| 레벨 | 이름 | 특징 |
|------|------|------|
| 0 | Swamp of POX | 하나의 엔드포인트에 전부 POST로 RPC 호출 |
| 1 | Resources | 리소스별 URL 구분 (`/users`, `/orders`) |
| 2 | HTTP Verbs | GET/POST/PUT/DELETE 제대로 사용, 상태 코드 활용 |
| 3 | HATEOAS | 응답에 다음 액션 링크 포함 |

현업 대부분은 **레벨 2**에 있고, 그것으로 충분합니다. 레벨 3(HATEOAS)은 이론적으로 좋지만 실무 ROI가 낮아 흔하지 않습니다.

!!! abstract "목표"
    우리가 설계하려는 것은 **레벨 2의 REST**입니다. 레벨 3를 향한 집착보다 레벨 2를 **일관되게** 유지하는 것이 훨씬 가치 있습니다.

## 리소스 네이밍

### 기본 규칙

- **복수형 명사**: `/users`, `/orders`, `/book-categories`
- **kebab-case**: `/user-profiles` (underscored_url 지양)
- **동사 금지**: `/getUser`, `/updateUserProfile` ❌
- **계층은 2단계까지**: `/users/{id}/orders` ✓, `/users/{id}/orders/{oid}/items/{iid}/options` ✗

### 중첩 깊어지면 어떻게 하나

3단계 이상 중첩이 필요하면 **최상위 리소스로 올리고 쿼리로 필터**합니다.

```
# 권장
GET /order-items?order_id=42

# 지양
GET /users/7/orders/42/items
```

### 복수/단수 판단

- 컬렉션: 복수 (`GET /users`)
- 개별: 컬렉션 하위에 id (`GET /users/42`)
- **싱글톤 리소스**(사용자당 하나뿐): 단수 허용 (`GET /users/42/profile`)

### 액션(동사형) 리소스

CRUD로 매끄럽게 표현 안 되는 경우가 있습니다.

```
POST /users/42/password-reset    # "패스워드를 리셋한다"
POST /orders/42/cancel           # "주문을 취소한다"
POST /workflows/42/run           # "실행한다"
```

이 경우 **하위 리소스로 동사를 표현**하고 POST로 호출합니다. RPC처럼 보여도, 팀 내 일관성이 있으면 괜찮습니다.

## CRUD → HTTP 매핑

| 작업 | 메서드 | 경로 | 성공 상태 |
|------|--------|------|-----------|
| 목록 조회 | GET | `/users` | 200 |
| 단일 조회 | GET | `/users/{id}` | 200 |
| 생성 | POST | `/users` | 201 (Location 헤더 포함) |
| 전체 수정 | PUT | `/users/{id}` | 200 또는 204 |
| 부분 수정 | PATCH | `/users/{id}` | 200 또는 204 |
| 삭제 | DELETE | `/users/{id}` | 204 |
| 존재 여부 | HEAD | `/users/{id}` | 200 / 404 |

### 생성의 두 가지 방식

```http
# 서버가 ID 발급
POST /users
{ "email": "a@x.com" }
→ 201 Created
Location: /users/42

# 클라이언트가 ID 지정 (멱등 생성)
PUT /users/client-supplied-uuid
{ "email": "a@x.com" }
→ 201 또는 200
```

PUT 기반 생성은 **멱등성**을 얻지만 ID 충돌 위험과 보안 고려가 필요합니다. 대부분은 POST 기반.

## 페이지네이션

목록을 반환하는 **모든** 엔드포인트는 페이지네이션해야 합니다. 예외 없음. 오늘의 "기껏해야 몇 십 개"가 내년에 **몇 만 개**가 되는 것이 규칙입니다.

### Offset 기반

```
GET /users?page=3&limit=20
```

- **장점**: 구현 쉬움, 임의 페이지 이동 (3페이지 → 7페이지), 전체 카운트 제공 가능
- **단점**: 깊은 페이지가 느림 (`OFFSET 100000`은 DB에서 100,000개 스킵), 삽입·삭제 시 **중복/누락** 발생

### Cursor 기반

```
GET /feeds?cursor=eyJpZCI6MTIzfQ&limit=20
```

- **장점**: 빠름 (인덱스 lookup), 삽입에도 안정, 대용량·실시간 스트림에 적합
- **단점**: 임의 페이지 이동 불가, 커서 해석 로직 필요

### 선택 기준

| 상황 | 권장 |
|------|------|
| 관리자 페이지 목록 (수백~수천) | Offset |
| 정적인 카탈로그 | Offset |
| 피드·타임라인·무한 스크롤 | Cursor |
| 실시간으로 바뀌는 큰 테이블 | Cursor |
| 전체 개수 보여줘야 함 | Offset (cursor는 비용 큼) |

!!! warning "Offset의 깊은 페이지 문제"
    `SELECT ... OFFSET 500000 LIMIT 20`은 DB가 50만 행을 버리고 20행만 돌려줍니다. 초당 몇 건만 와도 부하가 큽니다. 깊은 페이지가 필요하면 **cursor로 바꾸세요**.

### 응답 형태

```json
{
  "data": [ /* items */ ],
  "pagination": {
    "next_cursor": "eyJpZCI6MTIzfQ",
    "has_more": true,
    "limit": 20
  }
}
```

Offset 기반이면 `total_count`, `page`를 포함할 수 있습니다. Cursor 기반에서는 `total_count`를 **기본적으로 주지 마세요**(세기 비쌈).

### 기본·최대 한도

- 기본 `limit`: **20**
- 최대 `limit`: **100** (이 이상은 400 Bad Request)
- 클라이언트가 `limit`을 안 주면 기본값, 너무 크면 최대값으로 **cap**.

## 필터링·정렬·부분 응답

### 필터링

```
GET /orders?status=paid&customer_id=42&min_amount=1000
```

- 단순 필터는 쿼리 파라미터 키=값.
- 복잡한 조건은 `?status=paid,pending` (콤마) 또는 `?filter=status:paid,amount>1000` 같은 DSL.
- 검색은 `POST /orders/search` 등 별도 엔드포인트로.

### 정렬

```
GET /users?sort=-created_at,name
```

- `-`는 내림차순, 기본 오름차순.
- 허용할 필드를 **allowlist**로 제한. 임의 컬럼 허용 시 인덱스 없는 정렬로 성능 붕괴.

### 부분 응답 (fields)

```
GET /users/42?fields=id,email,name
```

- 모바일 트래픽 절감에 유용.
- GraphQL이 기본 제공하는 것을 REST에서 흉내낸 형태.
- 복잡한 중첩이 필요하면 GraphQL을 고려.

## 응답 envelope

일관된 껍데기를 두면 클라이언트 파싱이 단순해집니다.

```json
{
  "data": { ... } ,          // 실제 페이로드 (단일 또는 배열)
  "pagination": { ... },     // 목록 응답에만
  "meta": { ... }            // 디버그·추적 정보 (request_id, server_time 등)
}
```

- **단일 리소스**: `data`는 객체
- **컬렉션**: `data`는 배열 + `pagination`

!!! tip "envelope 사용 여부는 팀 선택"
    사용 안 하는 팀도 많습니다. 단일 리소스는 객체 그대로, 컬렉션은 배열 그대로. 어느 쪽이든 **팀 내 100% 일관성**이 최우선입니다.

### 필드 네이밍

- **snake_case** 또는 **camelCase** 중 **하나를 프로젝트 전체에서 고정**.
- 혼용은 최악. "그 필드 created_at인데 이 필드는 createdAt" 같은 일관성 붕괴가 가장 잦은 이슈.
- 프론트와 백엔드가 컨벤션이 다르면 **변환 레이어**를 두세요.

### 타임스탬프

ISO 8601 UTC 고정.

```json
{ "created_at": "2026-04-24T09:30:00Z" }
```

Unix epoch를 쓴다면 **전체 API에서 일관되게**. 일부는 초, 일부는 밀리초처럼 섞이지 않도록.

## 에러 포맷

[에러 처리 패턴](../03-language-runtime/error-handling.md)에서 다룬 형태를 API 경계로.

```json
{
  "error": {
    "code": "USER_EMAIL_TAKEN",
    "message": "이미 사용 중인 이메일입니다.",
    "details": [
      { "field": "email", "issue": "already_exists", "value": "a@x.com" }
    ],
    "request_id": "req_01H9XKJ..."
  }
}
```

- `code`: 안정된 기계 식별자. 메시지 번역이 바뀌어도 동일 유지.
- `message`: 최종 사용자용 한 줄.
- `details[]`: validation 에러의 필드별 정보.
- `request_id`: 로그·트레이스 상관관계.

### Validation 에러 (필드별)

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "요청을 검증할 수 없습니다.",
    "details": [
      { "field": "email",    "issue": "invalid_format" },
      { "field": "password", "issue": "too_short", "min": 8 }
    ],
    "request_id": "req_..."
  }
}
```

## Mass Assignment 방지

REST 바디를 DB 모델에 **그대로 바인딩**하면 공격자가 의도하지 않은 필드를 설정할 수 있습니다.

```text
# 위험
POST /users  { "email": "a@x.com", "password": "p", "is_admin": true }
# is_admin이 그대로 DB에 꽂힘
```

### 방어

1. **DTO 분리**: 요청 전용 객체를 만들고, 명시적으로 허용된 필드만 매핑.
2. **필드 allowlist**: "이 엔드포인트에서 수정 가능한 필드 목록"을 코드에 못 박음.
3. **프레임워크 기본 동작 확인**: Rails/Django/Spring 모두 관련 설정이 있음.

!!! danger "프런트에서 검증했다고 믿지 말 것"
    클라이언트 코드는 공격자가 수정할 수 있습니다. **서버에서 반드시** 필드 화이트리스트. 특히 `role`, `is_admin`, `password_hash`, `balance` 같은 필드.

## 리소스 표현 설계

### ID 정책

- 외부 노출 ID: **UUID/ULID** 권장. 순차 정수(1, 2, 3...)는 스크래핑·열거 공격(IDOR)에 취약.
- 내부 DB id(auto-increment)와 외부 public id를 **분리**하는 패턴도 있음.

### 참조 표현

관계는 ID로 참조하고 필요 시 `expand`로 inline:

```
GET /orders/42?expand=customer,items.product
```

- 기본은 ID만. 호출자가 원할 때 확장.
- expand는 N+1 위험이 있으므로 서버 측에서 batch/join 처리.

### Boolean/Enum

- Boolean 필드: `is_active`, `has_verified` 같이 의도 명확히.
- Enum: 대문자 스네이크 (`PENDING`, `PAID`, `CANCELED`). 숫자 코드 지양.

## Idempotency-Key

POST에 멱등성을 부여하는 표준 패턴.

```http
POST /payments
Idempotency-Key: 01H9XKJ8...
{ "amount": 1000 }
```

- 서버는 키를 저장(보통 24h TTL), 같은 키의 재요청엔 **최초 응답을 그대로 재생**.
- 결제·주문 생성에 거의 필수.
- 키는 **클라이언트가 요청마다 UUID로 생성**.

## 벌크 작업

여러 리소스를 한 번에 다룰 때.

```http
POST /users/bulk
{ "users": [ {...}, {...}, {...} ] }
```

응답은 **부분 실패**를 허용:

```json
{
  "results": [
    { "status": 201, "id": "u_1" },
    { "status": 422, "error": { "code": "VALIDATION_FAILED", ... } },
    { "status": 201, "id": "u_3" }
  ]
}
```

전체 응답 상태 코드는 **207 Multi-Status**(공식) 또는 200(실용). 팀에서 정하기.

## 비동기 작업

완료까지 수 초 이상 걸리면 **202 Accepted + 리소스 경로**로:

```http
POST /reports
→ 202 Accepted
Location: /reports/job-42/status
```

클라이언트는 상태 URL을 폴링하거나 webhook을 구독합니다. 장시간 HTTP 연결을 유지하는 것보다 훨씬 안정적입니다.

## 실용 체크 — "좋은 REST API"의 증거

- [ ] 모든 컬렉션 엔드포인트가 페이지네이션됨 (limit 기본 20, 최대 100)
- [ ] 필드 네이밍 컨벤션이 프로젝트 전체에서 일관됨
- [ ] 에러 응답이 정해진 포맷(`error.code`, `message`, `request_id`)을 따름
- [ ] POST 생성 응답에 `Location` 헤더 포함
- [ ] 200/201/204의 구분이 정확함 (만든 건 201, 바디 없는 건 204)
- [ ] 정렬·필터링 파라미터가 allowlist로 제한됨
- [ ] Validation 에러가 필드 단위로 세밀하게 나옴
- [ ] 결제·주문 POST에 Idempotency-Key 지원
- [ ] OpenAPI 스키마로 자동 문서 생성

## 자주 하는 실수

!!! warning "실수 1 — 동사 URL"
    `/getUser`, `/createOrder`는 RPC입니다. 리소스 + 메서드 조합으로 바꾸세요.

!!! warning "실수 2 — 모든 응답을 200"
    만들었는데 200, 없는데도 200에 `{error: ...}`. 클라이언트가 에러 분기를 본문을 뒤져 해야 합니다. 상태 코드를 정확히.

!!! warning "실수 3 — 페이지네이션 없는 목록"
    테이블 크기가 커지면 어느 날 갑자기 API가 타임아웃. 처음부터 페이지네이션.

!!! warning "실수 4 — 요청 바디 그대로 DB에 바인딩"
    Mass assignment 취약. DTO와 필드 allowlist.

!!! warning "실수 5 — 정렬 필드에 인덱스 없음"
    `sort=custom_field`를 열어놓고 그 컬럼에 인덱스 없으면 풀스캔. 허용 필드를 인덱스와 정렬해 관리.

!!! warning "실수 6 — 에러 메시지만 한국어, code는 없음"
    번역이나 i18n이 들어오면 재앙. 안정된 `code`를 먼저, 메시지는 부가 정보.

## 체크리스트

- [ ] 리소스는 복수 명사 + kebab-case로 명명한다
- [ ] CRUD와 HTTP 메서드 매핑을 정확히 따른다
- [ ] 모든 목록 엔드포인트에 페이지네이션을 적용한다
- [ ] offset과 cursor 중 상황에 맞는 것을 선택할 수 있다
- [ ] 응답 envelope와 필드 네이밍을 프로젝트 전체에서 일관되게 쓴다
- [ ] 에러 포맷을 정해진 스키마로 반환한다
- [ ] 요청 바디를 DB 모델에 직접 바인딩하지 않는다
- [ ] POST 생성은 201 + Location으로 돌려준다
- [ ] 결제·주문 같은 민감 POST에 Idempotency-Key를 받는다

## 더 읽을거리

- 『REST API Design Rulebook』 Mark Masse
- Zalando RESTful API Guidelines (공개)
- Microsoft REST API Guidelines (공개)
- Google Cloud API Design Guide (공개)
- Stripe API 문서 — 멱등성·페이지네이션·에러의 좋은 예

---

**Next:** [상태 코드와 에러 →](status-codes.md)
