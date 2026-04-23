---
title: 비밀번호 해싱
description: bcrypt, scrypt, argon2id와 안전한 비밀번호 저장 실무
---

# 비밀번호 해싱

비밀번호를 저장하는 방법 하나만 잘못 골라도, 단 한 번의 DB 유출이 전체 서비스의 모든 사용자 계정을 다른 사이트에서도 뚫리게 만들 수 있습니다. 이 페이지는 비밀번호 저장의 원칙, 알고리즘 선택, 그리고 NIST 800-63B 기반 비밀번호 정책을 정리합니다.

## 왜 이게 중요한가

- DB는 언젠가 유출됩니다. **유출되어도 해시에서 원본을 복구할 수 없어야** 합니다
- 약한 해시(MD5, SHA-1, SHA-256)는 GPU로 **초당 수십억 번** 시도할 수 있어 실질적으로 깨집니다
- 사용자는 **비밀번호를 재사용**합니다 — 우리 서비스의 해시가 깨지면 다른 서비스도 위험
- 비밀번호 정책은 "복잡도를 강요하는 규칙"이 아니라 **2017년 이후 NIST 가이드라인**으로 바뀌었습니다

## MD5/SHA-1/SHA-256 단독 사용 금지

일반 해시 함수(MD5, SHA-1, SHA-2 계열)는 **빠르게 동작하도록 설계**되었습니다. 이건 파일 무결성 검증에는 좋지만, 비밀번호 저장에는 최악입니다.

| 해시 | GPU 공격 속도 (대략, 현대 하드웨어) |
|------|-------------------------------------|
| MD5 | 수백억 해시/초 |
| SHA-1 | 수백억 해시/초 |
| SHA-256 | 수십억 해시/초 |
| bcrypt (cost 12) | 수천~수만 해시/초 |
| argon2id (64MiB, t=3) | 수백~수천 해시/초 |

**전용 비밀번호 해시는 일부러 느리게** 설계됩니다. 공격자의 시도 횟수를 제한하는 것이 방어의 본질입니다.

!!! danger "절대 하지 말 것"
    - MD5, SHA-1, SHA-256 단독으로 비밀번호 저장
    - 자체 "반복 해싱" 구현
    - 같은 salt를 모든 사용자에게 사용
    - 평문 저장 (로그, 캐시, 백업 어디든)
    - 양방향 암호화로 저장 (복호화 가능하면 유출 시 끝)

## 전용 비밀번호 해시 — 비교

| 알고리즘 | 연도 | 특징 | 2026년 권장 여부 |
|---------|------|------|------------------|
| **bcrypt** | 1999 | CPU 비용 (cost factor) | **OK** — 가장 널리 지원, 안정적 |
| **scrypt** | 2009 | CPU + 메모리 비용 | OK — argon2 이전 세대의 최선 |
| **argon2id** | 2015 (PHC 우승) | CPU + 메모리 + 병렬 | **권장** — 현대 기준 최선 |
| **PBKDF2** | 2000 | CPU 비용만 | 허용 (FIPS 필요 시), argon2id가 없으면 |

### bcrypt

```pseudo
# 저장
hash = bcrypt.hashpw(password, bcrypt.gensalt(rounds=12))
# → "$2b$12$...salt+hash..." (60바이트 문자열, salt 포함)

# 검증
bcrypt.checkpw(password, stored_hash)  # true/false
```

- **Cost factor** 12 (2 ^ 12 = 4096 반복) 권장 (2026 기준)
- 서버에서 **100ms 내외** 걸리도록 조정
- 최대 입력 길이 **72바이트** 제한 — 긴 패스프레이즈는 SHA-256 선해시 후 bcrypt 또는 argon2id

### argon2id

argon2는 세 변종(d, i, id)이 있고, **id가 혼합형으로 기본 권장**입니다.

```pseudo
hash = argon2id.hash(
    password,
    memory_cost = 65536,   # 64 MiB
    time_cost = 3,         # 3 iterations
    parallelism = 4        # 4 lanes
)
```

- **2026년 기준 OWASP 최소 권고**: `memory=64 MiB, t=3, p=4`, salt 16B, key 32B
- 메모리 비용 덕에 GPU/ASIC 공격에 강함
- salt와 파라미터가 결과 문자열에 포함되어 검증 시 재사용 가능

### scrypt

argon2가 나오기 전 최선이었던 선택. 아직 쓰이는 곳이 많지만 신규 시스템은 argon2id 권장. 파라미터는 구현마다 다름 (`N=2^15, r=8, p=1` 등).

### PBKDF2

FIPS 140 인증이 필요한 환경에서 선택. 반복 수 **600,000 이상** (SHA-256 기준, 2023 OWASP 권고), HMAC-SHA-256.

## 솔트는 해시 함수가 알아서

bcrypt, scrypt, argon2 모두 **자체 salt**를 생성해 결과 문자열에 포함합니다. 별도로 salt 컬럼을 두거나 관리할 필요가 없습니다.

```
$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>
└─ 알고리즘 ─┘└── 파라미터 ──┘└─ salt ┘└─ hash ┘
```

- Salt는 **사용자마다 다르게**, CSPRNG로 생성 (라이브러리가 처리)
- 해시 비교는 라이브러리 `verify()` 함수로 — 직접 문자열 비교 금지 (timing attack)

## Work Factor의 조정

시간이 흐르면 하드웨어가 빨라집니다. **현재 파라미터가 너무 빨라지면 공격도 쉬워집니다.**

### 점진적 업그레이드 전략

1. 현재 저장된 해시에 **파라미터가 함께** 있음 → 언제 업그레이드 필요한지 판단 가능
2. 로그인 성공 시:
   - 저장된 파라미터가 현재 목표보다 낮으면
   - 입력받은 평문 비밀번호로 **새 파라미터로 재해싱** → 저장
3. 수년에 걸쳐 자연스럽게 전환

```pseudo
def login(email, password):
    user = find(email)
    if not verify(user.password_hash, password):
        raise Unauthorized
    if needs_rehash(user.password_hash, current_params):
        user.password_hash = hash(password, current_params)
        save(user)
    return issue_token(user)
```

## NIST 800-63B — 현대 비밀번호 정책

2017년 NIST가 "복잡도 강요" 정책을 폐기하고 사용자 경험 기반으로 재편한 이후, 많은 표준이 이를 따릅니다.

### 해야 할 것

- **최소 길이 8자** (관리자는 12자 이상)
- **최대 길이는 64자 이상 허용** (긴 패스프레이즈 지원)
- **모든 ASCII 출력 가능 문자** 허용 (공백 포함), 유니코드 권장
- **차단 목록**(compromised passwords) 필터링 — HaveIBeenPwned 같은 유출 사전 조회
- **레이트 리밋** + lock-out (5회 실패 / 15분 등)

### 하지 말아야 할 것

- ❌ "영문 대소문자 + 숫자 + 특수문자" 강요 → 사용자는 `Password1!` 같은 예측 가능한 조합 생성
- ❌ 정기 변경 강요 (3/6개월마다) → 사용자는 `Spring2026!`, `Summer2026!` 로 순환
- ❌ 최대 길이 8~16자 제한 → 패스프레이즈 차단, 보안 저하
- ❌ 비밀번호 힌트
- ❌ 지식 기반 질문("어머니 성함")

!!! tip "정기 변경은 유출 확증 시에만"
    유출이 확인되거나 의심될 때만 변경을 강제. 주기적 변경은 오히려 패턴 재사용을 유발.

### 레이트 리밋과 lock-out

| 기능 | 권장 |
|------|------|
| 로그인 실패 | 5회/15분 → 캡차 또는 일시 잠금 |
| 비밀번호 재설정 링크 요청 | 3회/시간 (이메일 bombing 방지) |
| 2FA 코드 검증 실패 | 5회 → 코드 무효화 |

- 계정 단위 + IP 단위 **둘 다** (크리덴셜 스터핑은 여러 계정을 한 IP에서 시도)
- 실패 응답 시간을 **일정하게** (user-exists 여부 노출 방지)

## 비밀번호 재설정 플로우

```mermaid
sequenceDiagram
    participant U as User
    participant S as Server
    participant E as Email
    participant DB as Token Store

    U->>S: POST /password/reset (email)
    S->>S: 사용자 찾기 (존재 여부 응답 동일화)
    S->>DB: SAVE token=<random 32B>, user_id, exp=+30m
    S->>E: 메일 전송 (link with token)
    S-->>U: 200 "링크를 보냈습니다" (항상 동일)

    U->>S: GET /password/reset?token=<>
    S->>DB: CHECK token valid?
    alt 만료/무효
        S-->>U: 400
    end

    U->>S: POST /password/reset { token, new_password }
    S->>DB: CHECK + INVALIDATE token (1회용)
    S->>S: 새 비밀번호 argon2id 해싱
    S->>DB: UPDATE password_hash
    S->>S: 기존 세션/리프레시 토큰 전부 무효화
    S->>E: "비밀번호가 변경되었습니다" 알림
    S-->>U: 200
```

### 핵심 원칙

- **토큰은 CSPRNG로 생성** (최소 32바이트)
- **짧은 만료** (30분~1시간)
- **1회용** — 사용 즉시 무효화
- **토큰은 해시해서 저장** (DB 유출 시 토큰 자체 사용 방지 — 옵션)
- **이메일 존재 여부 노출 금지** — "해당 이메일이 있다면 발송했습니다"
- **변경 완료 시 모든 세션·refresh token 무효화**
- **변경 알림 메일** 발송

## 비밀번호 정책 체크리스트 — 프론트엔드 노출

- 금지 패턴에 해당할 때 **구체적 이유**를 보여주기 (너무 짧음, 유출된 비밀번호)
- 강도 표시는 참고용, **서버에서 최종 검증**
- 복사·붙여넣기를 **막지 마세요** (패스워드 매니저 지원)
- `type="password"` 토글 가능하게 (`input-type-password + show`)

## 2FA/MFA

비밀번호만으로는 부족한 경우 (관리자, 금융).

- **TOTP** (Google Authenticator, Authy): RFC 6238. 시드를 서버에 저장, 30초 윈도우 코드 검증
- **WebAuthn / Passkey**: 피싱 저항 강한 최신 표준 — 가능하면 도입
- **SMS OTP**: SIM swap 공격에 취약, 대안이 없을 때만

## 자주 하는 실수

!!! warning "실수 1 — 로그에 비밀번호 남기기"
    요청 로깅 미들웨어가 POST body 전체를 찍는 경우. 비밀번호·토큰 필드는 **마스킹**.

!!! warning "실수 2 — 에러 메시지로 사용자 존재 여부 노출"
    "해당 이메일로 가입된 계정이 없습니다" vs "비밀번호가 틀렸습니다" → 공격자가 계정 열거 가능.
    **"이메일 또는 비밀번호가 올바르지 않습니다"** 로 통일.

!!! warning "실수 3 — bcrypt에 긴 패스프레이즈 입력"
    72바이트 초과분은 무시됨. 긴 입력은 SHA-256으로 먼저 축약 후 해싱하거나 argon2id 사용.

!!! warning "실수 4 — 파라미터 하드코딩 후 방치"
    5년 전 cost 10이 지금은 약함. 주기적으로 점검하고 **점진적 재해싱** 적용.

!!! warning "실수 5 — 세션을 비밀번호 변경 후 유지"
    비밀번호가 바뀌었다면 기존 세션은 **전부 끝내야** 합니다. 공격자가 이미 들어와 있을 수 있음.

## 체크리스트

- [ ] 비밀번호는 **argon2id 또는 bcrypt**로 저장한다
- [ ] bcrypt cost는 **12 이상**, argon2id는 **64MiB / t=3** 이상
- [ ] salt는 라이브러리가 관리하게 두고 직접 관리하지 않는다
- [ ] 로그인 성공 시 파라미터가 오래됐으면 재해싱한다
- [ ] 로그인 실패 응답 시간은 일정하게 (user enumeration 방지)
- [ ] 레이트 리밋과 lock-out이 설정되어 있다
- [ ] 비밀번호 재설정 토큰은 CSPRNG, 짧은 만료, 1회용
- [ ] 비밀번호/토큰을 로그·에러 메시지에 남기지 않는다
- [ ] 비밀번호 변경 시 기존 세션을 모두 무효화한다
- [ ] 관리자 계정은 2FA 필수

## 더 읽을거리

- NIST SP 800-63B — 디지털 인증 가이드라인
- OWASP Password Storage Cheat Sheet
- PHC (Password Hashing Competition) — argon2 선정 과정
- Troy Hunt — HaveIBeenPwned API 사용법
- OWASP Authentication Cheat Sheet
