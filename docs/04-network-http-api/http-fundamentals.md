---
title: HTTP 기초
description: HTTP/1.1~3, 메서드 시맨틱, 헤더, 쿠키, CORS, 캐싱, keep-alive의 원리
---

# HTTP 기초

HTTP를 "요청 쏘면 응답 오는 것" 수준으로 쓰면 한계가 금방 옵니다. 타임아웃·재시도·캐싱·CORS·쿠키 같은 문제들이 전부 HTTP 프로토콜의 세부에서 옵니다. 이 페이지는 백엔드가 **반드시 알아야 할 HTTP의 원리**를 정리합니다.

## 왜 이게 중요한가

같은 결과를 내는 두 API도 **HTTP 관점에서 올바른가**는 다릅니다. 올바른 쪽은 중개 레이어(로드밸런서, CDN, 프록시, 브라우저)가 예상대로 동작합니다. 잘못된 쪽은 캐시가 엉뚱하게 먹거나, CORS에 막히거나, 재시도가 중복 생성을 만듭니다. 이런 사고의 대부분은 **HTTP의 시맨틱을 위반했기 때문에** 생깁니다.

## HTTP/1.1 vs HTTP/2 vs HTTP/3

| 항목 | HTTP/1.1 (1997) | HTTP/2 (2015) | HTTP/3 (2022) |
|------|------------------|----------------|----------------|
| 전송 | TCP | TCP | QUIC (UDP 기반) |
| 멀티플렉싱 | 없음 (HOL blocking) | 한 TCP 위 여러 스트림 | QUIC 수준 멀티플렉싱 |
| 헤더 압축 | 없음 | HPACK | QPACK |
| 서버 푸시 | 없음 | 있음 (사실상 사장) | 있음 |
| 암호화 | 선택 (TLS) | 사실상 필수 | 필수 (QUIC 내장) |
| 연결 수립 | 3-way + TLS (1~2 RTT) | 같음 | **0-RTT** 재연결 |

### Head-of-Line Blocking

HTTP/1.1에서는 한 TCP 연결에 요청을 **순차적**으로 보냈습니다. 앞 요청이 느리면 뒤의 모든 요청이 밀립니다. 브라우저는 이를 피하려 도메인당 6개 연결을 열었습니다.

HTTP/2는 한 연결에 **여러 스트림**을 다중화했습니다. 하지만 TCP 자체가 패킷 순서 보장을 하기 때문에, **TCP 레벨의 HOL blocking**은 남았습니다.

HTTP/3는 UDP 기반 **QUIC**을 써서 이 문제까지 해결했습니다. 스트림 간 독립적이라 한 스트림의 패킷 손실이 다른 스트림에 영향을 안 줍니다. 모바일 전환(Wi-Fi ↔ LTE)에도 강합니다.

!!! note "백엔드 엔지니어의 실용적 결론"
    - 서비스 간 통신에는 HTTP/2 (gRPC가 내부 활용).
    - 퍼블릭 API는 로드밸런서/CDN이 HTTP/3을 종단해주는 경우가 많음.
    - 코드에서는 큰 차이 안 느낌. 하지만 **커넥션 풀 전략**은 크게 달라짐.

## 메서드 시맨틱

메서드는 단순한 라벨이 아니라 **계약**입니다. 안전성(safe)과 멱등성(idempotent)을 기준으로 정리합니다.

| 메서드 | 용도 | Safe | Idempotent | 요청 본문 |
|--------|------|:----:|:----------:|:--------:|
| GET | 리소스 조회 | O | O | 권장 안 함 |
| HEAD | 헤더만 조회 | O | O | 없음 |
| OPTIONS | 가능한 메서드 확인, CORS preflight | O | O | 없음 |
| POST | 리소스 생성, 일반 작업 | X | X | O |
| PUT | 리소스 전체 교체 | X | O | O |
| PATCH | 리소스 부분 수정 | X | 케이스별 | O |
| DELETE | 리소스 삭제 | X | O | 없음 |

### Safe

"서버 상태를 바꾸지 않는다." GET, HEAD, OPTIONS. 검색 크롤러가 자유롭게 호출해도 안전합니다.

### Idempotent

"같은 요청을 **N번 보내도 1번과 결과가 같다.**" 네트워크 재시도가 허용되려면 이 속성이 필요합니다.

- **PUT**: "자원을 이 값으로 만든다"는 선언. 두 번 보내도 같은 상태.
- **DELETE**: 두 번째 요청은 이미 없는 것을 지우려 함 → 404지만 상태는 동일.
- **POST**: 기본적으로 non-idempotent. 같은 주문 생성을 두 번 보내면 두 개 생성.
- **PATCH**: `{balance: balance + 10}` 같은 상대 값은 **non-idempotent**. 절대 값 패치는 idempotent.

!!! danger "재시도 안전성과 멱등성"
    네트워크 타임아웃 시 클라이언트는 성공/실패를 모릅니다. **GET/PUT/DELETE는 재시도 가능**, POST는 멱등성 키(Idempotency-Key 헤더) 없이는 재시도 금지. 서버에서 키를 기억해 중복 처리를 차단하세요.

### PUT vs PATCH

| | PUT | PATCH |
|---|---|---|
| 시맨틱 | 전체 교체 | 부분 변경 |
| 누락된 필드 | 기본값/NULL로 세팅 | 변경 안 함 |
| 멱등성 | O | 구현에 따라 다름 |
| 바디 크기 | 전체 | 변경분만 |
| 표준 포맷 | 리소스 표현 | JSON Merge Patch (RFC 7396), JSON Patch (RFC 6902) |

실무에선 PATCH를 **JSON Merge Patch**로 단순화하는 경우가 많습니다. (`{"email": "new@x.com"}` 보내면 email만 갱신, 나머지 유지.)

## 상태 코드 간단 요약

상세한 표는 [상태 코드와 에러](status-codes.md)에 있습니다. 지금은 카테고리만.

- **1xx** — 정보성 (현업에선 거의 안 씀)
- **2xx** — 성공 (200 OK, 201 Created, 202 Accepted, 204 No Content)
- **3xx** — 리다이렉트 / 캐시 (301, 302, 304 Not Modified)
- **4xx** — 클라이언트 에러 (400, 401, 403, 404, 409, 422, 429)
- **5xx** — 서버 에러 (500, 502, 503, 504)

## 헤더 카테고리

수십 개의 헤더가 있지만 카테고리로 묶으면 외우기 쉽습니다.

| 카테고리 | 예 | 용도 |
|----------|----|----|
| General | `Date`, `Connection`, `Via` | 요청/응답 모두 |
| Request | `Host`, `User-Agent`, `Accept`, `Authorization`, `Cookie` | 요청 전용 |
| Response | `Server`, `Location`, `Set-Cookie`, `WWW-Authenticate` | 응답 전용 |
| Entity | `Content-Type`, `Content-Length`, `Content-Encoding`, `ETag` | 본문 메타 |
| Caching | `Cache-Control`, `ETag`, `Last-Modified`, `Expires` | 캐시 동작 |
| CORS | `Origin`, `Access-Control-*` | 크로스 오리진 |
| 보안 | `Strict-Transport-Security`, `Content-Security-Policy`, `X-Frame-Options` | [보안](../06-auth-security/index.md) |

### 자주 오해되는 헤더

- `Content-Type`: 바디의 MIME 타입. `application/json`, `application/x-www-form-urlencoded`, `multipart/form-data`. 잘못 쓰면 파싱 실패 → 400.
- `Accept`: 클라이언트가 **받고 싶은** 타입. 서버는 `Accept`에 따라 `Content-Type`을 조정할 수 있음.
- `Content-Length`: 바디 바이트 수. 스트리밍에선 `Transfer-Encoding: chunked`로 대체.
- `Authorization`: 인증 토큰. **URL 쿼리에 넣지 않음** — 로그에 남고 리퍼러에 유출됨.

## 쿠키

서버가 `Set-Cookie` 헤더로 브라우저에 저장 지시를 내리고, 이후 브라우저는 자동으로 `Cookie` 헤더를 포함시켜 보냅니다.

```http
Set-Cookie: session_id=abc123; Domain=example.com; Path=/; Max-Age=3600;
            Secure; HttpOnly; SameSite=Lax
```

### 보안 속성

| 속성 | 의미 | 권장 |
|------|------|------|
| `Secure` | HTTPS에서만 전송 | **항상 O** (프로덕션) |
| `HttpOnly` | JS(`document.cookie`)에서 접근 불가 | 세션 쿠키는 **항상 O** |
| `SameSite=Strict` | 크로스 사이트 요청에 절대 미전송 | 금융·관리자 |
| `SameSite=Lax` | 안전한 top-level 네비게이션에만 전송 (기본값 권장) | 일반 세션 |
| `SameSite=None` | 크로스 사이트 허용 (Secure 필수) | 삽입형 위젯 |
| `Domain` | 전송될 도메인 범위 | 서브도메인 공유 시 명시 |
| `Path` | 경로 제한 | 대부분 `/` |
| `Max-Age` / `Expires` | 수명 | 명시하지 않으면 세션 쿠키 |

!!! danger "XSS로 세션 탈취"
    HttpOnly 없이 세션 쿠키를 내리면 XSS 한 방에 전 사용자의 세션이 털립니다. 프런트에서 JS로 세션 토큰을 읽어야 한다면 **설계를 다시** 하세요. 대안은 [세션 vs JWT](../06-auth-security/jwt-session.md) 참고.

### CSRF와 SameSite

`SameSite=Lax` 이상이면 대부분의 CSRF가 자동 차단됩니다. 그래도 중요 조작은 **이중 방어(CSRF 토큰)** 권장.

## CORS

브라우저는 **다른 오리진**으로의 요청에 대해 서버가 허용하는지 확인한 뒤에만 JS에 응답을 넘깁니다. 오리진 = `scheme://host:port`.

### 단순 요청(simple request)

GET/POST + 안전한 헤더만 쓰면 브라우저가 곧바로 요청을 보내고, 응답의 `Access-Control-Allow-Origin`을 확인합니다.

### Preflight (사전 요청)

`Content-Type: application/json`이거나, 커스텀 헤더가 있거나, PUT/DELETE/PATCH면 브라우저가 먼저 `OPTIONS` 요청을 보냅니다.

```mermaid
sequenceDiagram
    participant B as Browser (origin: app.example.com)
    participant S as API (api.example.com)
    B->>S: OPTIONS /users<br/>Origin: https://app.example.com<br/>Access-Control-Request-Method: PUT<br/>Access-Control-Request-Headers: Content-Type, Authorization
    S-->>B: 204 No Content<br/>Access-Control-Allow-Origin: https://app.example.com<br/>Access-Control-Allow-Methods: GET, POST, PUT, DELETE<br/>Access-Control-Allow-Headers: Content-Type, Authorization<br/>Access-Control-Max-Age: 600
    Note over B: preflight 통과, 실제 요청 진행
    B->>S: PUT /users/1<br/>Origin: https://app.example.com<br/>Content-Type: application/json
    S-->>B: 200 OK<br/>Access-Control-Allow-Origin: https://app.example.com
```

### 설정 원칙

- `Access-Control-Allow-Origin: *` 는 **인증된 API에서 쓰면 안 됨**. 오리진을 **allowlist**로 관리.
- 쿠키/자격 증명을 보낸다면 `Access-Control-Allow-Credentials: true`가 필요하고, 이때 `*`는 쓸 수 없습니다 — 명시적 오리진 필수.
- `Access-Control-Max-Age`로 preflight 캐시 시간을 설정해 요청 폭주를 줄입니다(5~10분 권장).

!!! warning "CORS는 서버 보안이 아닙니다"
    CORS는 **브라우저가 JS에 응답을 노출할지** 막는 것이지, 서버 자체 보안이 아닙니다. curl이나 서버-서버 요청엔 CORS가 걸리지 않습니다. **인증/권한 검증은 별도**로 해야 합니다.

## 캐싱

HTTP 캐싱을 잘 이해하면 **한 줄의 헤더로 트래픽의 90%를 덜어낼 수 있습니다**. 잘못 이해하면 아주 오래된 데이터를 사용자에게 보여줍니다.

### Cache-Control 주요 값

| 값 | 의미 |
|----|------|
| `public` | 중간 캐시(CDN, 프록시) 저장 가능 |
| `private` | 브라우저만 저장, CDN은 안 됨 (사용자별 응답) |
| `no-cache` | 저장은 O, **사용 전에 재검증 필수** (ETag/Last-Modified) |
| `no-store` | 저장 금지 (민감 데이터) |
| `max-age=N` | N초 동안 fresh |
| `s-maxage=N` | 공유 캐시에서 max-age 대체 |
| `must-revalidate` | 만료 후 반드시 재검증 |
| `stale-while-revalidate=N` | 만료 후에도 N초 동안 stale 반환 가능, 뒤에서 갱신 |

```http
Cache-Control: public, max-age=300, stale-while-revalidate=60
```

### ETag와 조건부 요청

강한 검증자를 통한 효율적 캐싱:

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: GET /items/1
    S-->>C: 200 OK<br/>ETag: "v7"<br/>[body]
    Note over C: 캐시에 보관
    C->>S: GET /items/1<br/>If-None-Match: "v7"
    S-->>C: 304 Not Modified<br/>(body 없음)
```

- `ETag`: 리소스 버전 식별자(해시 또는 버전 번호).
- `If-None-Match`: 클라이언트가 가진 ETag를 서버에 전달. 같으면 304.
- `Last-Modified` / `If-Modified-Since`: 시간 기반. ETag보다 약한 검증자.

!!! tip "언제 어떤 캐시 전략인가"
    - **불변 리소스**(이미지, CSS, 해시된 자산): `public, max-age=31536000, immutable`
    - **사용자별 페이지**: `private, no-cache` + ETag
    - **민감 API 응답**: `no-store`
    - **실시간성 중요**: `no-cache` 또는 짧은 max-age + stale-while-revalidate

## Keep-Alive와 커넥션 풀링

HTTP 연결 수립은 비쌉니다.

- TCP 3-way handshake: 1 RTT
- TLS handshake: 1~2 RTT
- 합계: **2~3 RTT의 고정 비용**

매 요청마다 연결을 새로 만들면 이 비용이 RPS만큼 곱해집니다. 해결책은 **연결 재사용(Keep-Alive)** 과 **커넥션 풀**.

### 서버 간 HTTP 호출 규칙

1. **HTTP 클라이언트는 싱글톤**으로 만들어 재사용. 요청마다 `new HttpClient()` 금지.
2. **커넥션 풀 크기**를 업스트림에 맞춰 설정 (기본 20~100).
3. **Keep-Alive timeout**을 업스트림보다 짧게. 안 그러면 서버가 끊은 연결을 모르고 재사용 → 502.
4. **유휴 커넥션 정리**: 장시간 미사용 시 닫기.

!!! example "실무 사례 — Keep-Alive 미스매치"
    AWS ELB의 idle timeout = 60s, 앱의 Keep-Alive = 75s. 앱이 재사용하려는 순간 ELB가 이미 끊어 **간헐 502**. 앱의 Keep-Alive를 55s로 낮춰 해결.

### HTTP/2의 경우

한 연결에 수백 스트림이 다중화되므로 풀 크기가 작아도 됩니다. 그래도 **연결 1개에 모든 트래픽 몰기는 위험** — 적어도 2~4개 유지.

## URL 구조

```
https://api.example.com:443/v1/users/42?expand=profile&limit=20#section
\___/   \_____________/\_/\_________________/\________________/\_____/
 scheme  host            port  path             query              fragment
```

- **쿼리**: 필터·페이지네이션·옵션. 로그·히스토리에 남음 → **민감 정보 X**.
- **경로**: 리소스 식별. 변경되면 SEO·북마크 깨짐 → 신중.
- **프래그먼트**: 서버에 전송 안 됨. 클라이언트 전용.

## 자주 하는 실수

!!! warning "실수 1 — GET에 바디 담기"
    HTTP 스펙은 허용하지만 프록시/CDN/로드밸런서가 **제거**하기도 합니다. 복잡한 조회는 `POST /search` 쓰거나 쿼리 파라미터 조합.

!!! warning "실수 2 — 상태 바꾸는 작업에 GET 사용"
    `GET /users/42/delete` 같은 URL은 **검색 크롤러가 지나가면서 사용자 삭제**하는 사고로 이어집니다. 상태 변경은 POST/PUT/DELETE.

!!! warning "실수 3 — POST 재시도에 멱등성 키 없음"
    타임아웃 후 클라이언트 재시도 → 주문 2건 생성. `Idempotency-Key` 헤더를 받고 서버에서 중복 감지.

!!! warning "실수 4 — CORS를 `*`로 풀기"
    인증 쿠키/토큰을 받는 API에 `Allow-Origin: *`는 치명적입니다. 오리진 allowlist로.

!!! warning "실수 5 — HttpClient를 매 요청마다 새로 생성"
    소켓 고갈(ephemeral port 소진), DNS 재조회 비용, TLS 재핸드셰이크 모두 누적. 싱글톤 + 풀 사용.

!!! warning "실수 6 — 타임아웃 미설정"
    기본 타임아웃이 없거나 수 분인 라이브러리가 많습니다. 연결/읽기 타임아웃을 명시적으로 (권장 2~5s).

## 체크리스트

- [ ] HTTP/2의 멀티플렉싱이 HTTP/1.1과 어떻게 다른지 설명할 수 있다
- [ ] GET/POST/PUT/PATCH/DELETE의 safe·idempotent 성질을 외우고 있다
- [ ] 쿠키의 Secure/HttpOnly/SameSite가 무엇을 막는지 안다
- [ ] CORS preflight가 언제 발생하는지 설명할 수 있다
- [ ] Cache-Control의 public/private/no-cache/no-store의 차이를 안다
- [ ] ETag를 이용한 304 응답 흐름을 설명할 수 있다
- [ ] 우리 서비스의 HTTP 클라이언트가 싱글톤이고 풀을 쓰는지 확인했다
- [ ] 모든 외부 호출에 connect/read 타임아웃이 걸려 있다

## 더 읽을거리

- RFC 9110 (HTTP Semantics), RFC 9111 (HTTP Caching) — 최신 통합 스펙
- MDN Web Docs — HTTP 섹션 (한국어 번역 있음)
- High Performance Browser Networking — Ilya Grigorik (무료 온라인)
- 『HTTP: The Definitive Guide』 David Gourley
- Cloudflare 블로그 — HTTP/3, QUIC 실전 글

---

**Next:** [REST API 설계 →](rest-api.md)
