---
title: 에러 처리 패턴
description: 예외·결과 타입·에러 반환의 차이, 에러 계층 설계, 재시도와 서킷 브레이커
---

# 에러 처리 패턴

신입 코드 리뷰에서 가장 자주 지적되는 것은 비즈니스 로직의 결함이 아닙니다. **"에러가 났을 때 어떻게 되는가"** 에 대한 생각 없음입니다. 해피 패스를 완벽하게 짠 코드도 에러 경로가 비어 있으면 프로덕션에서 터집니다. 이 페이지는 에러를 **1급 시민**으로 다루는 방법을 정리합니다.

## 왜 이게 중요한가

모든 외부 요청은 실패할 수 있습니다. DB가 죽고, 네트워크가 끊기고, 디스크가 찹니다. 심지어 "성공했다"는 응답이 도중에 유실되기도 합니다. 잘 만든 시스템은 에러가 **없는** 시스템이 아니라 에러가 **전파되지 않는** 시스템입니다.

!!! abstract "한 문장 원칙"
    에러는 **언제 생기느냐**가 아니라 **어디서 멈추고 어떻게 변환되느냐**가 설계의 대상이 됩니다.

## 언어별 에러 모델

### 예외(Exception) — Java/Python/Ruby/C#

발생 지점이 직접 처리하지 않아도 호출 스택을 거슬러 올라가 catch 블록까지 전파됩니다.

```text
try {
    user = findUser(id)
    return user
} catch (NotFound e) {
    return null
}
```

**장점**: 해피 패스 코드가 깔끔. 에러 무시가 어려움(catch 안 하면 스택 맨 위까지).
**단점**: "어디서 터질지" 시그니처로 알기 어려움. `throws` 선언이 강제되는 checked 예외는 과할 때 많음.

#### Checked vs Unchecked

| 종류 | 특징 | 언제 |
|------|------|------|
| Checked | 시그니처에 선언 필수, 호출자가 반드시 처리 | 회복 가능한 예측된 에러(파일 없음, 네트워크 실패) |
| Unchecked / Runtime | 선언 불필요, 어디서든 던질 수 있음 | 프로그래머 실수(NPE, IndexOutOfBounds), 복구 불능 상태 |

!!! warning "Checked 예외 남용"
    Java에서 모든 에러를 `throws Exception`으로 던지면 결국 `catch (Exception e)`만 남고 시그니처 정보가 무의미해집니다. 카테고리별로 **명시적 예외**를 만들거나, Kotlin처럼 unchecked 모델을 쓰세요.

### 결과 타입(Result&lt;T, E&gt;) — Rust/Kotlin

"성공 또는 에러"를 타입으로 표현합니다.

```text
// Rust 의사 코드
fn find_user(id: Id) -> Result<User, UserError> { ... }

match find_user(id) {
    Ok(u)  => render(u),
    Err(e) => log(e),
}
```

**장점**: 타입 시스템이 에러 처리를 강제. 어디서 실패할 수 있는지 한눈에.
**단점**: 해피 패스가 지저분해질 수 있음(Rust의 `?` 연산자로 완화).

### 에러 반환 — Go

"값과 에러"를 둘 다 반환합니다.

```go
user, err := findUser(id)
if err != nil {
    return fmt.Errorf("findUser: %w", err)
}
```

**장점**: 실패 가능 함수를 시그니처로 구분(`(T, error)` 패턴). 제어 흐름이 선형.
**단점**: `if err != nil` 반복. 무시가 쉬움(신입이 `_`로 버리는 실수).

### 세 모델의 공통 원칙

모델이 다르더라도 지켜야 할 것은 같습니다.

1. **경계에서 변환**: 라이브러리의 저수준 에러를 그대로 끝까지 올리지 말 것.
2. **상위 문맥 부착**: "어떤 작업 중" 실패했는지 감싸기(wrap).
3. **스택/원인 보존**: 원본 에러를 버리지 말 것(`cause`, `%w`, `Throwable.cause`).

## 에러 계층 설계

프로젝트에 **"에러의 어휘"** 를 정의하세요. 모든 팀원이 같은 단어로 말하면, 로그·알람·API 응답이 일관돼집니다.

```text
AppError
├── ValidationError     (400) — 클라이언트 입력이 규칙 위반
├── NotFoundError       (404) — 리소스 없음
├── ConflictError       (409) — 현재 상태와 충돌
├── AuthError
│   ├── Unauthorized    (401) — 인증 안 됨
│   └── Forbidden       (403) — 권한 없음
├── RateLimitError      (429)
├── NetworkError         — 업스트림 일시 실패 (재시도 대상)
├── TimeoutError         — 타임아웃
└── InternalError       (500) — 버그·예상 밖
```

### 어떤 기준으로 나누는가

- **원인의 범주**: 클라이언트 잘못 / 서버 잘못 / 의존 시스템 잘못
- **재시도 가능 여부**: 일시적(NetworkError, Timeout)인가, 영구적(ValidationError)인가
- **사용자에게 보여줄 수 있는지**: 내부 정보 노출 위험이 있는가

!!! tip "표시와 기록의 분리"
    같은 에러라도 **로그에는 풀 컨텍스트**(쿼리, 파라미터, 스택), **응답에는 안전한 메시지**만 담습니다. 이 분리가 [보안](../06-auth-security/index.md)의 기본입니다.

## 재시도 전략

모든 에러를 재시도하면 안 됩니다. **일시적(transient)** 에러만 대상입니다.

| 재시도 대상 | 아님 |
|-------------|------|
| 타임아웃 | 4xx 클라이언트 에러 |
| 503 Service Unavailable | 401/403 |
| 429 Rate Limit (`Retry-After` 존중) | 404 (대부분) |
| 네트워크 연결 끊김 | 422 Unprocessable |
| DB deadlock (재시도 1~2회) | 검증 실패 |

### 지수 백오프 + 지터

고정 간격 재시도는 **동기화된 폭주**를 만듭니다. 지수적으로 늘리고, 랜덤 지터를 더하세요.

```text
# 의사 코드
base = 100ms
max_retry = 3
for attempt in 1..max_retry:
    try: return call()
    catch transient:
        sleep( base * 2^(attempt-1) + random(0, 100ms) )
raise
```

- 시도 1: ~100ms
- 시도 2: ~200ms + jitter
- 시도 3: ~400ms + jitter
- 이후: 포기 (총 대기 ~700ms + jitter)

!!! danger "재시도 폭풍 (retry storm)"
    업스트림이 느려지는 순간 모든 클라이언트가 재시도하면 **부하가 3배로 증폭**됩니다. 다운스트림 장애의 절반은 위에서 내려온 재시도 때문입니다. 최대 재시도 횟수를 고정하고, **서킷 브레이커**로 막으세요.

### 재시도 Budget

고급 기법이지만 개념은 간단합니다. **"전체 요청의 10%까지만 재시도 허용"** 같은 상한을 둬, 시스템 전체 관점에서 증폭을 제한합니다. gRPC·Finagle 등에 내장.

## 서킷 브레이커

전기회로의 차단기와 같은 개념입니다. 업스트림이 연속 실패하면 **잠시 호출 자체를 중단**하고 즉시 실패를 반환합니다.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : 연속 실패 5회 (30s 내)
    Open --> HalfOpen : 30초 경과
    HalfOpen --> Closed : 테스트 호출 성공
    HalfOpen --> Open : 테스트 호출 실패
```

### 상태

- **Closed**: 정상. 요청 통과.
- **Open**: 차단. 즉시 fail-fast. 다운스트림에 호출 안 감.
- **Half-Open**: 차단 해제 직전. 제한된 테스트 호출만 허용.

### 권장 파라미터 (기본값)

| 파라미터 | 기본값 | 설명 |
|----------|--------|------|
| failure_threshold | 5회 / 30초 | 이 조건을 넘기면 Open |
| open_duration | 30초 | Open 유지 시간 |
| half_open_max | 1~3개 | Half-Open에서 허용할 테스트 호출 |
| success_threshold | 2개 성공 | Closed로 복귀 조건 |

!!! note "업스트림별로 다르게 튜닝"
    결제 API는 민감 → threshold를 낮춰 빨리 차단. 비필수 추천 API → 오래 버티고 fallback을 사용. 업스트림 SLO에 맞춰 조정하세요.

### 라이브러리

- Java/Kotlin: Resilience4j (표준)
- Go: sony/gobreaker, Hystrix-Go(deprecated)
- Node.js: opossum
- Python: pybreaker, circuitbreaker

## 전파 vs 변환

에러를 어디까지 그대로 올리고 어디서 바꿀지 결정하세요.

### 레이어별 변환 규칙

```mermaid
flowchart TB
    DB[Repository — DBException, IOException]
    DB --> DOM[Domain — NotFoundError, ConflictError]
    DOM --> APP[Application — UseCase specific errors]
    APP --> API[API Handler — HTTP status + error code]
    API --> CLI[Client — user-safe message]
```

- **Repository 레이어**: 저수준 예외(SQLException)를 **도메인 에러**로 변환. `UserNotFoundError`.
- **도메인 레이어**: 비즈니스 에러 생성. `InsufficientBalanceError`.
- **API 레이어**: 도메인 에러 → HTTP 상태 코드로 매핑.
- **클라이언트로 내보내기 직전**: 메시지를 사용자용으로 정제, 민감 정보 제거.

!!! warning "원본 에러 삼키지 말 것"
    변환할 때 원본을 `cause`로 반드시 보관. 안 그러면 장애 분석 시 "어디서 시작됐는지" 영영 모릅니다.

```text
# Java 의사 코드
catch (SQLException e) {
    throw new UserRepositoryError("findByEmail failed", e);  // cause 보존
}
```

## 빈 catch는 금지

가장 흔하고 가장 나쁜 패턴입니다.

```text
# 절대 금지
try {
    doSomething()
} catch (Exception e) {
    // 무시
}
```

에러를 아무도 모르게 삼키면 **데이터가 조용히 망가집니다**. 의도적으로 무시해야 한다면 **왜인지 주석**과 **로그**를 남기세요.

```text
try {
    cleanupTempFile()
} catch (IOException e) {
    log.warn("temp file cleanup failed, non-critical", e)  // 의도 명시
}
```

## 사용자용 메시지 vs 내부 로그

| 대상 | 포함 | 제외 |
|------|------|------|
| 내부 로그 | 요청 ID, 사용자 ID, 스택, 파라미터 요약, 업스트림 응답 | — |
| API 응답 | 에러 코드, 사용자용 메시지, 요청 ID | 스택, SQL, 내부 경로, 토큰 |
| 사용자 UI | "잠시 후 다시 시도해주세요" 등 액션 가능한 문구 | 기술 세부 |

### 응답 포맷 (권장)

```json
{
  "error": {
    "code": "USER_EMAIL_TAKEN",
    "message": "이미 사용 중인 이메일입니다.",
    "details": [
      { "field": "email", "issue": "already_exists" }
    ],
    "request_id": "req_01H9XKJ..."
  }
}
```

- `code`: 기계가 읽는 안정적 키 (`USER_NOT_FOUND`), 메시지와 독립적.
- `message`: 사람이 읽는 한 줄.
- `details`: 필드별 에러(validation에 유용).
- `request_id`: 로그·트레이스와 상관관계. 사용자가 지원팀에 전달할 키.

!!! danger "스택/SQL/경로 노출 금지"
    `DEBUG` 모드로 띄운 앱을 그대로 프로덕션에 배포해서 SQL·스택이 응답으로 나가는 사고가 아직도 일어납니다. 명시적으로 `isProduction`에서 상세 정보 차단.

## 타임아웃 — 에러 처리의 기반

모든 외부 호출에 **반드시** 타임아웃을 거세요. 타임아웃 없는 호출은 **"영원히 안 끝나는 장애"** 로 번집니다.

| 호출 종류 | 권장 기본값 |
|-----------|-------------|
| DB 쿼리 (웹 요청) | 3s |
| DB 쿼리 (배치) | 30s |
| 외부 HTTP API | 2~5s |
| 캐시 get/set | 100~200ms |
| 메시지 큐 publish | 1s |

!!! warning "타임아웃은 계층적으로 맞춰야 합니다"
    내부 호출 타임아웃(3s)이 상위 호출 타임아웃(2s)보다 크면 아무 의미 없습니다. 상위부터 역산해 내려오세요. 그리고 **클라이언트 타임아웃 < 게이트웨이 타임아웃 < 업스트림 타임아웃**이 되어야 retry 로직이 꼬이지 않습니다.

## 자주 하는 실수

!!! warning "실수 1 — 모든 Exception을 catch"
    `catch (Exception)` 또는 `except:`는 **의도를 숨깁니다**. 특정 타입만 잡고, 나머지는 위로 올리세요.

!!! warning "실수 2 — 4xx 에러 재시도"
    400/401/403/422는 재시도해도 똑같이 실패합니다. 오히려 외부 API 쿼터만 태웁니다. **일시적 에러(5xx, 네트워크, 타임아웃)만** 재시도 대상.

!!! warning "실수 3 — 타임아웃 없는 외부 호출"
    라이브러리 기본값에 맡기지 마세요. 기본값이 없거나(무한 대기) 비현실적(수 분)인 경우가 많습니다. 명시적으로 설정.

!!! warning "실수 4 — 에러 메시지에 PII/SQL 포함"
    로그에도 PII는 마스킹. 응답에는 **절대** SQL·스택·경로 포함 금지.

!!! warning "실수 5 — 에러 코드 없이 메시지만 반환"
    "이메일이 중복입니다"라는 문자열만 있으면 클라이언트가 i18n·분기를 못 합니다. `USER_EMAIL_TAKEN` 같은 안정된 코드를 함께.

!!! warning "실수 6 — try 블록이 너무 큼"
    50줄을 한 try로 감싸면 **어디서 터졌는지** 모릅니다. 실패 가능 지점 근처로 좁히세요.

!!! warning "실수 7 — DB 트랜잭션 안에서 외부 API 호출"
    외부 호출이 느리면 **DB 락이 그 시간만큼 잡힙니다**. 트랜잭션 밖으로 빼거나, [Outbox 패턴](../05-database-sql/index.md)을 쓰세요.

## 체크리스트

- [ ] 우리 프로젝트의 에러 계층(Validation/NotFound/Auth/Network/Internal)을 말할 수 있다
- [ ] 모든 외부 호출에 타임아웃이 걸려 있다
- [ ] 재시도 대상 에러와 아닌 에러를 구분해서 코딩한다
- [ ] 지수 백오프 + 지터를 쓴다 (고정 간격 금지)
- [ ] 서킷 브레이커의 기본 파라미터(5회/30s)를 설명할 수 있다
- [ ] 빈 catch/except 블록이 없다 (grep으로 확인)
- [ ] 에러 응답에 `code`, `message`, `request_id`가 포함된다
- [ ] 스택/SQL/경로가 응답에 나가지 않는다
- [ ] 원본 에러의 cause를 보존하며 상위로 전파한다

## 더 읽을거리

- Release It! — Michael Nygard (서킷 브레이커 원전)
- AWS Builders' Library — Timeouts, retries, and backoff with jitter
- Google SRE Book — Handling Overload, Addressing Cascading Failures
- Resilience4j 공식 문서
- Effective Java — Exception 관련 항목

---

**Next:** [4장 — 네트워크와 API →](../04-network-http-api/index.md)
