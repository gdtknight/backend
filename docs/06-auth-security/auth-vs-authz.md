---
title: 인증 vs 인가
description: Authentication과 Authorization, RBAC/ABAC, BOLA, Mass Assignment
---

# 인증 vs 인가

두 단어는 둘 다 "auth"로 시작해서 자주 섞이지만, 책임과 구현이 완전히 다릅니다. 보안 사고의 절대 다수는 **인가(authorization)의 누락이나 우회**에서 나옵니다.

## 왜 이게 중요한가

OWASP Top 10의 **1위는 Broken Access Control** 입니다. "로그인한 사용자가 자기 것이 아닌 데이터를 조작한다"는 단순한 시나리오가 2021년 기준 웹 취약점의 가장 큰 비중을 차지했습니다. 인증은 프레임워크가 어느 정도 대신해 주지만, **인가는 비즈니스 로직과 섞여 있어 자동화가 어렵습니다**.

## 정의

| 용어 | 한글 | 질문 |
|------|------|------|
| **Authentication (AuthN)** | 인증 | **"너는 누구냐?"** |
| **Authorization (AuthZ)** | 인가 | **"너는 이걸 해도 되느냐?"** |

- **인증**: 요청자의 신원을 확인 (비밀번호, 토큰, 인증서)
- **인가**: 인증된 신원이 특정 리소스·액션에 대해 권한이 있는지 판단

```mermaid
sequenceDiagram
    participant C as Client
    participant Gateway
    participant API
    participant DB

    C->>Gateway: Authorization: Bearer <token>
    Gateway->>Gateway: AuthN: 토큰 검증 → user_id
    Gateway->>API: X-User-Id, X-Roles
    API->>API: AuthZ: user_id가 이 리소스를 다룰 수 있는가?
    API->>DB: SELECT ... WHERE id=? AND owner_id=?
    DB-->>API: row or empty
    API-->>C: 200 or 403/404
```

## 모든 요청에 서버측 인가

!!! danger "인가는 서버에서만 신뢰할 수 있다"
    UI에서 "관리자 버튼을 숨기는 것"은 UX이지 보안이 아닙니다. 공격자는 API를 직접 호출합니다. 모든 엔드포인트는 **무조건 서버에서** 인가를 검증해야 합니다.

### 어디에서 검증할 것인가

세 가지 레이어가 있습니다. 각각 역할이 다릅니다.

| 레이어 | 할 수 있는 것 | 한계 |
|--------|---------------|------|
| **게이트웨이/미들웨어** | 토큰 유효성, 요청마다 필수인 공통 체크 (로그인 여부, IP 제한) | 리소스 소유권·필드별 권한은 모름 |
| **컨트롤러(라우트)** | 역할 기반(RBAC)의 코스grain 체크 | 데이터 수준 판단은 부적절 |
| **도메인/서비스 계층** | **"이 사용자가 이 특정 주문을 바꿀 수 있는가?"** | 비즈니스 규칙 전체를 이곳에 두어야 함 |

!!! tip "인가는 도메인 계층에 둔다"
    라우트에 `@AdminOnly` 같은 어노테이션만 붙여 두면, 새 엔드포인트가 추가될 때마다 누군가는 깜빡합니다. **도메인 서비스가 `user` 컨텍스트를 인자로 받아 내부에서 체크**하면, 어떤 경로로 들어와도 같은 규칙이 적용됩니다.

    ```pseudo
    class OrderService:
        def cancel(self, user, order_id):
            order = repo.get(order_id)
            if order is None:
                raise NotFound
            if order.owner_id != user.id and not user.has_role("admin"):
                raise Forbidden
            ...
    ```

## 권한 모델 — RBAC / ABAC / ReBAC

| 모델 | 약어 | 판단 기준 | 언제 쓰기 좋은가 |
|------|------|----------|------------------|
| **Role-Based** | RBAC | 사용자 역할(admin, editor, viewer) | 역할이 소수이고 안정적인 조직 |
| **Attribute-Based** | ABAC | 사용자·리소스·환경의 속성 조합 | "오전 9-18시, 같은 팀, 본인 프로젝트" 같이 조건이 많음 |
| **Relationship-Based** | ReBAC | 사용자↔리소스의 관계 그래프 | 소셜, 협업 툴 (문서의 소유자·편집자·뷰어) |

대부분 서비스는 **RBAC로 시작해서 ABAC를 일부 섞는** 구조로 진화합니다. 일찍부터 과하게 일반화하지 마세요. 룰이 늘어난 후 패턴이 보일 때 추상화하면 됩니다.

### RBAC 예시

```pseudo
user.roles = ["editor"]
role.permissions = {
  "editor": ["post:read", "post:write", "post:delete-own"],
  "admin":  ["post:read", "post:write", "post:delete-any", "user:manage"]
}
```

### ABAC 예시

```pseudo
policy "approve-expense":
  allow if
    user.department == expense.department
    and expense.amount <= user.approval_limit
    and time.hour between 9 and 18
```

## BOLA — Broken Object Level Authorization

!!! danger "BOLA는 가장 흔한 치명적 버그"
    **로그인은 되어 있지만, 자기 것이 아닌 리소스에 접근·수정할 수 있게 되는 버그.** API가 `GET /orders/{id}` 에서 로그인만 확인하고 **`id`가 누구 것인지 검증하지 않으면** 발생합니다.

```
# Bad
GET /api/orders/42
→ SELECT * FROM orders WHERE id = 42;   # 소유자 체크 없음

# Good
GET /api/orders/42
→ SELECT * FROM orders WHERE id = 42 AND owner_id = :current_user_id;
→ (or) 조회 후 도메인 계층에서 owner 비교 → 아니면 404/403
```

### 체크 원칙

- 모든 리소스 조회/수정/삭제에 **소유자 또는 접근 권한** 검증
- 404 vs 403 선택:
  - 있지만 권한이 없다는 사실 자체를 숨기고 싶다 → **404**
  - 존재는 공개해도 되지만 권한이 없다 → **403**
- **SQL WHERE에 `owner_id = ?` 강제**가 가장 방어적이고 빠름

### 위험한 식별자

- **연속 정수 ID** (`/orders/42`): 공격자가 ID를 ++ 하며 쉽게 시도
- **UUID**: 추측은 어려우나 **보안 경계가 아님** — "UUID이니 괜찮다"는 금물

UUID v4도 권한 없는 사용자가 링크·로그·다른 경로로 얻어낼 수 있습니다. 항상 **서버에서 소유자 검증**.

## Mass Assignment

요청 body를 ORM 모델에 **그대로 바인딩**하면 공격자가 임의 필드를 수정할 수 있습니다.

```
# Bad
user = User(**request.body)  # role, is_verified 등 전부 덮어씀
user.save()

# 공격자가 보내는 요청
POST /api/users
{
  "email": "a@b.com",
  "password": "xxx",
  "role": "admin",
  "is_verified": true
}
```

### 해결

**Allowlist만 허용** — 명시적으로 받을 필드만 지정합니다.

```pseudo
schema = UserCreateSchema(only=["email", "password", "display_name"])
data = schema.validate(request.body)
user = User(**data)
```

- 프레임워크 기능 활용: `strong_parameters` (Rails), Pydantic/Marshmallow (Python), DTO + validation (Java/TS)
- ORM 엔티티를 API 입력 타입으로 직접 쓰지 말 것
- **엔티티 → DTO 변환 레이어**를 두는 것을 습관화

## Privilege Escalation — 수평·수직

- **수평 상승 (Horizontal)**: 같은 레벨의 다른 사용자 데이터에 접근 → BOLA와 겹침
- **수직 상승 (Vertical)**: 일반 사용자가 관리자 기능에 접근 → Mass Assignment, 누락된 역할 체크

두 경우 모두 **서버측 인가**로만 막을 수 있습니다.

## 인가 체크를 잊기 쉬운 위치

!!! example "실무 사례 — 인가 누락이 발견되는 경로"
    - **배치·크론 작업**: 관리자 권한으로 돌다가 유저 요청을 처리해 버림
    - **GraphQL 리졸버**: 상위 필드만 체크하고 하위 필드를 빠뜨림
    - **파일 다운로드 URL**: 토큰 서명만 하고 리소스 소유자 체크 누락
    - **WebSocket 메시지**: 연결 시 인증, 메시지별 인가 누락
    - **내부 API**: "신뢰된 네트워크"라고 인가 생략 → 한 번 뚫리면 전 영역 붕괴 (Zero Trust)

## 인증 수단별 비교

| 방식 | 사용처 | 장점 | 단점 |
|------|--------|------|------|
| **세션 쿠키** | 웹 | 브라우저와 궁합 좋음, revocation 쉬움 | 스케일 아웃 시 저장소 필요 |
| **Bearer JWT** | 모바일·SPA·서비스 간 | 서버 무상태, 스케일 쉬움 | revocation 어려움 |
| **API Key** | 서버↔서버 | 단순 | 만료·스코프 관리 필요 |
| **OAuth 2.0** | 제3자 앱 연동 | 표준, 동의 기반 | 흐름이 많고 복잡 |
| **mTLS** | 내부 고신뢰 통신 | 강력 | 인증서 운영 비용 |

자세한 내용은 [세션과 JWT](jwt-session.md) 페이지 참고.

## 인증·인가 통합 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant MW as AuthN Middleware
    participant CT as Controller
    participant SVC as Domain Service
    participant DB

    C->>MW: Authorization: Bearer <jwt>
    MW->>MW: 서명 검증, exp 체크
    alt 유효하지 않음
        MW-->>C: 401 Unauthorized
    end
    MW->>CT: 요청 + user context
    CT->>CT: 역할 기반 coarse check (e.g., role=editor)
    alt 역할 없음
        CT-->>C: 403 Forbidden
    end
    CT->>SVC: action(user, resource_id, payload)
    SVC->>DB: 로드 + owner/ACL 검증
    alt 소유자 불일치
        SVC-->>CT: AuthorizationError
        CT-->>C: 404 or 403
    end
    SVC->>DB: 실제 작업
    SVC-->>CT: result
    CT-->>C: 200 OK
```

## 자주 하는 실수

!!! warning "실수 1 — 프론트에서만 권한 체크"
    "관리자 메뉴를 숨겼으니 괜찮다" 금물. API를 직접 호출하면 뚫림.

!!! warning "실수 2 — JWT 클레임의 role을 맹신"
    JWT payload의 `role: admin`을 서버가 그대로 믿어버리면, 토큰을 훔친 공격자가 자유롭게 상승. **역할과 권한은 서버의 DB에서 조회**하거나, 적어도 짧은 만료 + 서버 검증.

!!! warning "실수 3 — 관리자 API를 별도 경로로만 보호"
    `/admin/*` 을 프록시에서만 막고 코드에 인가가 없으면, 프록시 설정 실수 한 번으로 전부 뚫림. **Defense in depth**.

!!! warning "실수 4 — GraphQL에서 필드별 인가 누락"
    `User.email`은 본인만 볼 수 있어야 한다면, 필드 리졸버에서 체크. 상위 `User` 조회 권한만 보고 통과시키면 안 됨.

!!! warning "실수 5 — 요청 실패 시 fail open"
    인가 서비스 호출이 타임아웃되면 "일단 허용"으로 떨어지는 로직. **항상 fail closed** (거부).

## 체크리스트

- [ ] 모든 엔드포인트에 인증 + 인가가 **서버측**에서 검증된다
- [ ] 리소스 접근 쿼리에 `owner_id = ?` 또는 ACL 검증이 반드시 있다
- [ ] 요청 body를 ORM 모델에 직접 바인딩하지 않는다 (DTO + allowlist)
- [ ] 관리자 기능이 별도 경로만이 아니라 **코드 레벨**에서도 보호된다
- [ ] 배치·크론·내부 API에도 인가가 적용된다
- [ ] 인가 실패 시 404/403을 **fail closed**로 떨어뜨린다
- [ ] JWT의 권한 클레임을 맹신하지 않고, 핵심 권한은 DB에서 재검증한다

## 더 읽을거리

- OWASP API Security Top 10 — API1 Broken Object Level Authorization
- Google Zanzibar 논문 — ReBAC의 대표 구현
- 『OAuth 2 in Action』 — OAuth 흐름 이해
- NIST SP 800-162 — ABAC 가이드
