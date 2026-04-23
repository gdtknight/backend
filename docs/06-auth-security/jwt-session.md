---
title: 세션과 JWT
description: 세션 쿠키와 JWT의 동작, 장단점, revocation, refresh token
---

# 세션과 JWT

"우리는 세션 쓰나요, JWT 쓰나요?" 는 신입이 가장 자주 듣고 답을 헷갈리는 질문입니다. 이 페이지는 두 방식의 **실제 동작**과 트레이드오프, 그리고 실무에서 JWT를 쓸 때 빠지기 쉬운 함정을 정리합니다.

## 왜 이게 중요한가

- 잘못된 선택은 확장성(세션), 보안(JWT) 양쪽 모두에서 비싼 값을 치르게 합니다
- JWT는 겉보기엔 단순하지만 **revocation, 저장 위치, 알고리즘 선택**에서 실수가 많습니다
- "JWT가 최신이니까 JWT"라는 결정은 금물 — 도구는 요구사항에 맞춰 선택합니다

## 세션 기반 인증

### 동작 흐름

```mermaid
sequenceDiagram
    participant C as Browser
    participant S as Server
    participant ST as Session Store (Redis/DB)

    C->>S: POST /login (email, password)
    S->>S: 비밀번호 검증
    S->>ST: PUT session_id → {user_id, created_at, ...}
    S-->>C: Set-Cookie: sid=<opaque>; HttpOnly; Secure; SameSite=Lax
    Note over C: 쿠키 자동 저장

    C->>S: GET /profile (Cookie: sid=<opaque>)
    S->>ST: GET session_id
    ST-->>S: {user_id, ...}
    S-->>C: 200 JSON

    Note over C,S: 로그아웃
    C->>S: POST /logout
    S->>ST: DELETE session_id
    S-->>C: Set-Cookie: sid=; Max-Age=0
```

### 특징

- 서버가 **상태(세션 저장소)를 가짐**
- 쿠키에는 불투명한 ID (임의 문자열) — 자체로는 정보 없음
- 로그아웃·강제 만료가 **즉시** 가능 (저장소에서 삭제)
- 스케일 아웃 시 **공유 저장소**(Redis 등)가 필요

### 쿠키 속성 (필수)

| 속성 | 용도 |
|------|------|
| `HttpOnly` | JavaScript 접근 불가 → XSS로 탈취 방어 |
| `Secure` | HTTPS 전용 |
| `SameSite=Lax` (또는 `Strict`) | CSRF 방어, 크로스 사이트 전송 제한 |
| `Path=/` | 적절한 경로 |
| `Max-Age` 또는 `Expires` | 만료 |

!!! danger "세션 쿠키는 HttpOnly + Secure + SameSite 없이 배포하지 않는다"
    세 속성 중 하나만 빠져도 XSS나 CSRF로 탈취될 수 있습니다. 템플릿으로 기본값을 고정.

## JWT 기반 인증

### 구조

JWT는 `header.payload.signature` 의 **3부분**을 Base64URL로 인코딩한 문자열입니다.

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjM0Iiwicm9sZSI6InVzZXIifQ.abcDEF...
└── header ──┘└──── payload ────┘└── signature ──┘
```

- **Header**: 알고리즘(`alg`), 타입(`typ`)
- **Payload (claims)**: `sub`(사용자), `iss`(발급자), `aud`(대상), `exp`(만료), `iat`(발급시각), `jti`(토큰 ID), 기타 커스텀
- **Signature**: `HMAC(header + "." + payload, secret)` 또는 RSA/ECDSA 서명

서명 덕분에 **위조가 불가능**하므로 서버는 저장소 없이 토큰만 검증하면 됩니다.

### 동작 흐름

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server

    C->>S: POST /login (email, password)
    S->>S: 비밀번호 검증
    S-->>C: { access_token, refresh_token }

    C->>S: GET /profile (Authorization: Bearer <jwt>)
    S->>S: 서명 검증, exp 체크
    S-->>C: 200 JSON

    Note over C,S: 서버는 상태 저장 없음
```

### 장점

- 서버가 **무상태(stateless)**, 스케일 아웃 쉬움
- 여러 서비스 간에 **공유 가능** (마이크로서비스, SSO)
- 토큰 자체에 클레임이 담겨 호출마다 DB 조회 절약

### 단점

- **Revocation이 어려움** — 서명이 유효하면 유효. 로그아웃/권한 박탈이 즉시 반영 안 됨
- 사이즈가 큼 (쿠키보다 길어 모든 요청에 부담)
- **클레임을 바꾸려면 재발급**이 필요

## 알고리즘 혼란 공격

!!! danger "alg: none 수용 — 고전적인 JWT 취약점"
    ```
    // 공격자가 만든 토큰
    header = { "alg": "none" }
    payload = { "sub": "admin" }
    signature = ""   // 비어 있음
    ```
    **라이브러리가 `alg: none`을 인정하면 서명 없이 아무 클레임이나 통과.** 반드시 차단.

### RS256 ↔ HS256 혼동

- 서버가 **RS256**(공개키로 검증)으로 토큰을 발급
- 공격자가 공개키를 알아내 **HS256**(그 공개키를 HMAC 비밀로 사용)으로 서명한 토큰을 만듦
- 서버 코드가 `alg`를 신뢰해 HS256으로 검증하면 통과

**방어**

- JWT 라이브러리 호출 시 **기대 알고리즘을 명시** (`verify(token, key, algorithms=["RS256"])`)
- `alg: none` 명시적 차단
- 검증된 라이브러리 사용 (직접 구현 금지)

## JWT Revocation — 실제 해법

JWT의 서명이 유효해도 거부해야 할 때가 있습니다 (로그아웃, 비밀번호 변경, 계정 잠금). 세 가지 대응 패턴.

### 1. 짧은 만료 + Refresh Token

- **Access token**: 5~15분 수명, stateless
- **Refresh token**: 수 일~수십 일, **서버에 저장**
- 로그아웃·박탈은 refresh token을 DB에서 삭제 → 최악 15분 내 재발급 불가

```mermaid
sequenceDiagram
    participant C as Client
    participant API as API
    participant AUTH as Auth Server
    participant DB as Refresh Store

    C->>AUTH: POST /login
    AUTH->>DB: SAVE refresh_token
    AUTH-->>C: access(15m), refresh(14d)

    loop 15분마다
        C->>API: Bearer access_token
        API-->>C: 200
    end

    Note over C: access 만료
    C->>AUTH: POST /token/refresh (refresh_token)
    AUTH->>DB: CHECK refresh_token valid?
    DB-->>AUTH: yes
    AUTH->>DB: ROTATE refresh (이전 것 무효화)
    AUTH-->>C: new access + new refresh

    Note over C: 로그아웃
    C->>AUTH: POST /logout (refresh_token)
    AUTH->>DB: DELETE refresh_token
```

**Refresh token rotation**: 재발급 때마다 새 refresh token을 주고 이전 것을 무효화. 도난 감지에 유리 (같은 refresh가 두 번 쓰이면 이상 신호).

### 2. Blacklist (denylist)

로그아웃된 `jti` 또는 `user_id + issued_before` 를 저장소(Redis)에 두고 검증마다 조회. Stateless 이점 일부 희생.

### 3. Short-lived only

그냥 access token만, 만료는 짧게. Revocation은 포기하고 만료를 기다림. 위험이 낮은 서비스에서.

## Access Token을 어디에 둘 것인가

웹 SPA에서 자주 논쟁이 되는 부분.

| 저장 위치 | 장점 | 단점 |
|-----------|------|------|
| **LocalStorage / SessionStorage** | 쉽고 SPA 친화적 | **XSS에 즉시 탈취**. 한 번 뚫리면 토큰 전부 유출 |
| **JavaScript 메모리 (in-memory)** | 새로고침하면 사라져서 탈취 위험 낮음 | 새로고침마다 재인증 필요 → 보통 refresh token 쿠키와 조합 |
| **HttpOnly 쿠키** | XSS에서 직접 탈취 불가 | CSRF 방어 필요 (SameSite, CSRF 토큰) |

!!! danger "Access Token을 LocalStorage에 두지 마라"
    LocalStorage는 **같은 오리진의 어떤 스크립트도 읽을 수 있습니다.** 한 줄의 XSS(예: 서드파티 광고 SDK 취약점)로 전 사용자 토큰이 노출됩니다. 최소한 메모리에 보관하거나, 쿠키(HttpOnly)에 넣고 CSRF 대책을 같이 쓰세요.

### 권장 조합 (웹 SPA)

- **Access token**: JavaScript 메모리
- **Refresh token**: `HttpOnly; Secure; SameSite=Strict` 쿠키, 경로는 `/auth/refresh` 로 제한
- **CSRF 대책**: SameSite=Strict + 상태 변경 요청에 CSRF 토큰 또는 Double-Submit Cookie

## 세션 vs JWT — 언제 무엇을 쓰나

| 상황 | 추천 |
|------|------|
| 단일 도메인 웹 앱 (우리 서비스만) | **세션 쿠키** — 단순, revocation 쉬움 |
| 모바일 앱 (쿠키 관리 어려움) | **JWT** (Bearer) |
| 서비스 간 내부 호출 | **JWT** 또는 mTLS |
| 제3자 앱 연동 | **OAuth 2.0** (JWT가 흔히 동반) |
| 짧은 수명 API 키 | **JWT** (서명만 확인) |
| 즉시 revocation 필수 (금융·관리자) | **세션** 또는 JWT + blacklist |

### 혼합 구조

많은 서비스가 **세션을 인증 게이트웨이에, JWT를 내부 서비스 간 통신에** 씁니다.

- 브라우저 ↔ 게이트웨이: 세션 쿠키
- 게이트웨이 ↔ 내부 서비스: 짧은 수명 JWT (사용자 정보 포함)

## JWT 클레임 설계

- **`sub`**: 사용자 식별자 (UUID 등). 내부 DB ID 노출 여부 판단
- **`exp`**: 필수. 절대 없애지 않기
- **`iat`**: 발급 시각. 로그아웃 이후 발급된 토큰인지 판단에 유용
- **`aud`**: 토큰의 대상. 잘못된 서비스에 쓰이는 것을 막음
- **`iss`**: 발급자. 여러 IdP가 있을 때 구분
- **`jti`**: 토큰 고유 ID (blacklist에 필요)

!!! warning "JWT 페이로드는 암호화되지 않는다 (서명만 됨)"
    Base64는 인코딩이지 암호화가 아닙니다. 누구나 디코딩해서 `payload`를 읽을 수 있습니다. **민감 정보(주민번호, 전체 권한 목록 등)를 payload에 넣지 마세요.** 필요하면 `sub` + 서버 DB 조회.

## 자주 하는 실수

!!! warning "실수 1 — JWT 라이브러리에 알고리즘 지정 안 함"
    ```
    // Bad: 알고리즘을 토큰 header에서 그대로 수용
    jwt.verify(token, secret)

    // Good
    jwt.verify(token, key, { algorithms: ['RS256'] })
    ```

!!! warning "실수 2 — `exp`를 엄청 길게"
    30일짜리 access token은 탈취되면 30일간 자유. Access는 **분 단위**로 짧게.

!!! warning "실수 3 — 로그인 시 세션 ID 유지"
    로그인 전후로 같은 세션 ID를 쓰면 고정 세션 공격에 취약. 로그인 성공 즉시 **세션 ID 재발급**.

!!! warning "실수 4 — Refresh token을 LocalStorage에"
    Refresh token은 더 길게 살기 때문에 더 위험. HttpOnly 쿠키 한정.

!!! warning "실수 5 — CSRF 대책 없이 쿠키 인증"
    SameSite=Strict만으로도 큰 도움이지만, 브라우저 버전 편차·CORS 경로 등 빈틈이 있음. 상태 변경 요청(POST/PUT/DELETE)에는 CSRF 토큰 함께.

## 체크리스트

- [ ] 서비스 특성에 맞게 세션/JWT를 **근거 있게** 선택했다
- [ ] 세션 쿠키는 `HttpOnly`, `Secure`, `SameSite` 세 속성이 모두 켜져 있다
- [ ] JWT 검증 시 허용 알고리즘을 **명시**한다 (`alg: none` 차단)
- [ ] Access token은 짧게(5~15분), Refresh token은 서버에 저장
- [ ] Refresh token은 rotation + 재사용 감지
- [ ] Access token을 LocalStorage에 두지 않는다
- [ ] 로그인 성공 시 세션 ID 재발급
- [ ] 민감 정보를 JWT payload에 담지 않는다

## 더 읽을거리

- IETF RFC 7519 — JSON Web Token
- IETF RFC 8725 — JWT Best Current Practices
- OWASP Cheat Sheet — "JSON Web Token for Java", "Session Management"
- Auth0 Blog — JWT revocation patterns
- Philippe De Ryck — "JWT Handbook"
