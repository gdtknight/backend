---
title: 버저닝과 하위 호환
description: URL/헤더/쿼리 버저닝 비교, SemVer, breaking change 정의, Deprecation 프로세스
---

# 버저닝과 하위 호환

API는 공개되는 순간 **계약**이 됩니다. 한 번 내보낸 응답 형태를 바꾸면 사용자의 클라이언트가 깨집니다. 그렇다고 영원히 바꾸지 않을 수도 없습니다. 이 페이지는 API를 **깨지 않고 바꾸는 법**과, 정말 깨야 할 때 **언제·어떻게** 하는지를 다룹니다.

## 왜 이게 중요한가

사내 API와 공개 API 모두 예외가 없습니다. 모바일 앱은 배포 후에도 구버전이 몇 달간 돕니다. 파트너사 통합은 한 번 붙이면 몇 년간 안 바꿉니다. 서버만 바꾸면 되는 것처럼 느껴지지만, **실제로는 수만 대 클라이언트와의 협상**입니다.

!!! abstract "원칙"
    **바꾸지 말고 더하라 (add, don't change).** 바꿔야 한다면 구·신을 **공존**시킨 뒤 구를 서서히 거둔다.

## 버저닝 방식 비교

| 방식 | 예 | 장점 | 단점 |
|------|-----|------|------|
| URL 경로 | `/api/v1/users` | 가시성 최고, 캐시 친화적, 디버깅 쉬움 | URL 변경 = 엔드포인트 이동 |
| Accept 헤더 | `Accept: application/vnd.example.v1+json` | URL 그대로 유지, 이론적으로 깔끔 | 디버깅 어려움, 캐시·CDN 까다로움 |
| 쿼리 파라미터 | `/api/users?version=1` | 구현 쉬움 | 캐시 오염, 잘못 빠뜨리기 쉬움 |
| 서브도메인 | `v1.api.example.com` | 인프라 분리 가능 | DNS·TLS 관리 복잡 |

### 실무의 기본값: URL 경로

대부분의 공개 API는 **URL 경로 버저닝**을 씁니다. Stripe, GitHub v3/v4, Twitter, AWS 등 대부분.

이유:

- curl/Postman으로 바로 테스트 가능 (헤더 설정 없이)
- CDN 캐시 키에 자동 반영
- 로그·모니터링에서 버전별 트래픽 즉시 파악
- 클라이언트가 잊어도 알아챌 확률이 낮음

!!! tip "어떤 방식을 쓰든 "일관성"이 최우선"
    URL·헤더·쿼리 중 하나를 선택해 **프로젝트 전체에서 고정**. 한 API는 URL로, 다른 API는 헤더로 혼재는 최악입니다.

## 버전을 올리는 기준 — Breaking vs Non-breaking

아무 변경이나 버전을 올리는 게 아닙니다. **Breaking change**에만 올립니다.

### Breaking change (버전 올림)

클라이언트가 이전처럼 코드를 짜면 **깨지는** 변경.

- **필드 제거**: `user.nickname` 삭제
- **필드 타입 변경**: `amount: string → number`
- **필드 의미 변경**: `status` 값 집합이 `{A,B}` → `{X,Y}`
- **필수 파라미터 추가**: `POST /users`가 `country` 필수화
- **Enum 값 제거** 또는 **재정의**
- **엔드포인트 삭제** 또는 경로 변경
- **에러 코드 체계 변경**
- **기본값 변경** (응답에 기본적으로 포함되던 필드가 빠짐)

### Non-breaking (버전 유지)

기존 클라이언트가 **영향 없이** 쓸 수 있는 변경.

- 응답에 **새 필드 추가** (기존 필드 유지)
- 새 엔드포인트 추가
- 새 **선택** 파라미터 추가 (기본값 동작이 기존과 같음)
- **새 enum 값 추가** (클라이언트가 tolerant reader로 작성된 경우)
- 필드 **설명/문서** 개선
- 성능 개선 (응답 시간 단축 등)

!!! warning "새 enum 값이 항상 non-breaking은 아닙니다"
    클라이언트가 `switch(status) { ... default: throw }` 식으로 엄격히 짜놨다면, 새 값을 받자마자 터집니다. 클라이언트 가이드에 **tolerant reader 원칙**을 명시해야 안전합니다.

## Semantic Versioning (SemVer)

`MAJOR.MINOR.PATCH`

- **MAJOR**: breaking change. `v1 → v2`.
- **MINOR**: 하위 호환되는 기능 추가
- **PATCH**: 하위 호환되는 버그 수정

REST API URL에는 보통 MAJOR만 노출합니다: `/v1/`, `/v2/`. MINOR/PATCH는 내부 릴리즈 노트에서 관리.

### 제품 성숙도와 버전 전략

| 단계 | 권장 |
|------|------|
| 실험/알파 (v0.x) | Breaking 자유, 문서에 명시 |
| 안정 (v1+) | Breaking은 메이저 버전 |
| 성숙 | v1, v2 병행 운영 6개월~2년 |

## 하위 호환을 지키는 설계

### 1. Tolerant Reader 원칙

**서버/클라이언트 모두** 알지 못하는 필드를 **무시**하고 동작합니다.

```text
# 잘못
response = parse_strict(json)  # 알 수 없는 필드 만나면 예외

# 올바름
response = parse_lenient(json)  # 아는 필드만 쓰고 나머지 통과
```

JSON 라이브러리 대부분이 기본적으로 tolerant지만, 일부(엄격 모드)는 아닙니다. 팀 컨벤션에 "**응답 파싱은 unknown 필드 무시**"로 못 박으세요.

### 2. 필드 추가는 OK, 제거는 NOT OK

- **기존 필드는 남겨두고** 새 필드 추가.
- 정말 제거해야 한다면:
    1. Deprecated 마킹 + 문서 공지 (N개월)
    2. 호출 모니터링
    3. 사용량 0에 근접하면 제거
    4. 완전 제거는 메이저 버전 bump와 함께

### 3. 기본값은 현상 유지

새 파라미터의 기본값은 **이전 동작과 같아야** 합니다. 예: 새 `include_drafts` 옵션의 기본값 `false`(이전 동작 = 드래프트 제외).

### 4. Enum은 "open"으로 간주

서버는 언제든 새 enum 값을 추가할 수 있다고 가정. 클라이언트는 unknown 값을 만나도 **합리적 fallback**(예: 원본 문자열 그대로 표시, "기타"로 처리).

### 5. 응답은 객체, 배열 아님

Top-level이 배열이면 필드 추가가 불가능합니다. **항상 객체로 감싸기**:

```json
// 나중을 위해 확장 가능
{ "data": [...], "pagination": {...} }

// 이후 확장 불가능
[...]
```

## Deprecation 프로세스

없앨 시그널을 공식화하는 절차.

### 1. 사전 공지 (최소 6개월)

- 공개 API: 6~12개월
- 사내 API: 1~3개월
- 파트너 직결: 별도 협의

### 2. HTTP 응답 헤더로 마킹

```http
Deprecation: true
Sunset: Wed, 01 Jan 2027 00:00:00 GMT
Link: <https://docs.example.com/api/migration-v2>; rel="deprecation"
```

- `Deprecation`: 값 `true` 또는 deprecation 시작 HTTP 날짜. (RFC 9745)
- `Sunset`: 제거 예정일. (RFC 8594)
- `Link` with `rel="deprecation"` 또는 `rel="sunset"`: 마이그레이션 가이드.

### 3. 문서에 Deprecated 배지

OpenAPI의 `deprecated: true` 플래그. 클라이언트 SDK가 경고 생성.

### 4. 호출량 모니터링

deprecated 엔드포인트의 호출량을 **요청 주체별**(API key/JWT 기반)로 로깅. 줄어드는 추이를 대시보드로.

### 5. 알림

- Sunset 3개월 전, 1개월 전, 1주 전에 **개별 이메일/슬랙** (주요 소비자).
- 릴리스 노트에 반복 공지.

### 6. 제거

- 제거 시점에 410 Gone 또는 404로 내림.
- 410이 더 정확: "여기 있었지만 이제 영구히 없다" 신호.

```http
GET /v1/deprecated-endpoint
→ 410 Gone
{
  "error": {
    "code": "ENDPOINT_REMOVED",
    "message": "이 엔드포인트는 2027-01-01에 제거되었습니다. /v2/new-endpoint를 사용하세요.",
    "details": [{ "migration_guide": "https://..." }]
  }
}
```

!!! danger "예고 없는 제거는 신뢰를 영구히 잃습니다"
    한 번의 "말없이 제거"가 수년간 쌓은 API 신뢰를 무너뜨립니다. 사내 API도 마찬가지. **Deprecation 절차는 생략하지 마세요.**

## 버전 공존 운영

v1과 v2를 동시에 운영할 때의 고려.

### 코드 조직

- **완전 분리**: `v1/`, `v2/` 디렉터리 분리. 유지보수 간단하지만 공통 변경(버그 수정)이 이중작업.
- **공통 + 버전별 어댑터**: 도메인 로직 공유, API 변환만 버전별. 유지보수 효율적이지만 설계 부담.

중간 규모에서는 후자가 일반적입니다.

### 데이터 스키마 공유

DB는 보통 하나이고 API만 버전 분기. 스키마 변경 시 **두 버전 모두의 관점에서** 영향 평가.

### 모니터링 분리

- 버전별 RPS, p99, 에러율 대시보드를 분리.
- 전환 추이(v1→v2 이동)를 트래킹.

## Breaking을 피하는 패턴

"차라리 추가로 풀자"가 대부분 가능합니다.

### 패턴 1 — 새 필드로 보강

필드 의미가 바뀌려 한다면 **새 필드**를 추가:

```json
// v1 시절: amount는 원 단위
// v2 이후: amount_cents 추가해 정수로 제공
{ "amount": 1000.00, "amount_cents": 100000 }
```

기존 필드 유지. 새 클라이언트는 새 필드 사용. 구 클라이언트 계속 동작.

### 패턴 2 — 옵션 파라미터로 신 동작

```
GET /users?fields=id,email,new_field
GET /users?include_drafts=true
```

기본값은 기존과 동일, 클라이언트가 명시적으로 신 동작 opt-in.

### 패턴 3 — 새 엔드포인트

기존을 그대로 두고 옆에 새 엔드포인트:

```
GET /v1/orders    # 구 포맷 유지
GET /v1/orders-v2 # 기간 한정 과도기용 (후에 /v2로)
```

### 패턴 4 — Content negotiation

같은 URL에 `Accept` 헤더로 다른 버전 표현:

```http
Accept: application/vnd.example.v2+json
```

가능하지만 **디버깅 난이도**가 높아 권장도는 URL 버저닝보다 낮습니다.

## 클라이언트 쪽 준비

하위 호환 유지는 **서버와 클라이언트의 공동 책임**입니다. 클라이언트 SDK 작성 시:

- Unknown 필드 무시 (tolerant reader)
- Unknown enum 값 안전한 fallback
- 버전 핀 필수 (구 버전이 무한 동작하리라 믿지 말 것)
- 서버의 `Deprecation`/`Sunset` 헤더 존중 (로그/알림)

```text
# 의사 코드
if response.header("Deprecation"):
    log.warn("Using deprecated endpoint {url}; sunset={sunset}")
```

## 실제 사례로 보는 버전 전략

### Stripe

`Stripe-Version: 2023-10-16` 헤더로 **날짜 기반 버전**. URL은 그대로 `/v1/`. 사용자는 계정 설정에서 기본 버전 고정. 신규 기능은 신 버전에만 추가, 구 버전은 10년 가까이 살아있음. 안정성의 극단적 예.

### GitHub

v3 (REST) + v4 (GraphQL) 공존. 특정 리소스는 v3에만, 일부는 v4에만. 전면 교체 대신 **점진적 공존**.

### Kubernetes API

`v1`, `v1beta1`, `v1alpha1` 등 alpha/beta/stable 단계 구분. alpha는 경고 없이 변경 가능, beta는 deprecation 절차, stable은 강한 호환 보장.

## 버전 관리 체크리스트

- [ ] URL 경로에 메이저 버전이 포함되어 있다 (`/v1/`)
- [ ] OpenAPI/SDL 스키마가 버전별로 관리된다
- [ ] 응답 객체가 top-level 배열이 아니다 (확장성)
- [ ] 새 엔드포인트 추가 시 기존을 건드리지 않는다
- [ ] Deprecation 시 `Deprecation`/`Sunset` 헤더를 사용한다
- [ ] Deprecated 엔드포인트의 호출량을 모니터링한다
- [ ] 최소 6개월의 deprecation 기간을 지킨다
- [ ] 제거 후에는 410 Gone + 마이그레이션 링크로 응답한다
- [ ] 클라이언트 SDK/가이드에 "unknown 필드 무시" 원칙을 명시한다

## 자주 하는 실수

!!! warning "실수 1 — Patch 업데이트에 URL 버전 올림"
    버그 수정마다 `/v2/`, `/v3/`을 만들면 클라이언트가 지옥. URL에는 메이저만.

!!! warning "실수 2 — 예고 없이 필드 제거"
    "안 쓰는 것 같아서" 제거 → 실제로 쓰던 한 명의 클라이언트가 터짐. 호출량 0 확인 + 공지.

!!! warning "실수 3 — Enum에 값 추가하고 클라이언트 안 알림"
    tolerant reader가 아닌 클라이언트가 깨집니다. 확장 가능성을 클라이언트 가이드에 사전 공지.

!!! warning "실수 4 — 필드 타입을 "몰래" 바꿈"
    `amount: int → string`은 breaking. 응답 구조 변화는 **반드시** 문서 + 새 필드로.

!!! warning "실수 5 — Sunset 헤더만 달고 실제 제거를 잊음"
    운영 부담은 공존 기간에 비례합니다. 정해진 sunset에 맞춰 실제 제거하지 않으면 v1/v2/v3가 무한 공존.

!!! warning "실수 6 — 공개 전에 "v0" 건너뜀"
    실험 단계에선 v0를 의도적으로 쓰세요. v1을 찍는 순간 호환 보장 시계가 시작됩니다.

## 체크리스트

- [ ] 우리 API의 버전 표기 방식(URL/헤더/쿼리)이 문서화되어 있다
- [ ] Breaking change와 non-breaking change를 정확히 구분해서 말할 수 있다
- [ ] 최근 변경이 어느 카테고리인지 PR에서 논의된다
- [ ] Deprecation 프로세스(헤더, 공지, 기간, 제거) 전체 흐름을 안다
- [ ] 기존 필드를 건드리지 않고 새 기능을 추가하는 데 익숙하다
- [ ] 응답 최상단이 배열이 아닌 객체로 설계되어 있다
- [ ] 클라이언트 가이드에 tolerant reader 원칙이 명시되어 있다

## 더 읽을거리

- RFC 9745 — The Deprecation HTTP Response Header Field
- RFC 8594 — The Sunset HTTP Header Field
- Semantic Versioning 공식 (semver.org)
- Stripe API 버저닝 블로그 — "API Upgrades"
- Microsoft REST API Guidelines — Versioning 섹션
- Martin Fowler, "Tolerant Reader" 블로그 포스트

---

**Next:** [GraphQL과 gRPC →](graphql-grpc.md)
