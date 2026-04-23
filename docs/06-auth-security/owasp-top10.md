---
title: OWASP Top 10 (2021)
description: 백엔드 관점에서 정리한 10대 웹 애플리케이션 보안 위협
---

# OWASP Top 10 (2021)

OWASP Top 10은 웹 애플리케이션 보안 위협을 4년 주기로 **실측 데이터**(수십만 개의 실제 애플리케이션 스캔 결과)를 기반으로 순위화한 목록입니다. 신입 엔지니어는 이 10개를 **코드 리뷰 시 무의식적으로 떠올릴 수준**까지 익혀야 합니다.

## 왜 이게 중요한가

- 모든 보안 취약점을 다 외울 수는 없지만, **이 10개가 실제 사고의 대부분**을 차지합니다
- 팀의 보안 코드 리뷰 가이드·CI 스캐너 룰은 거의 OWASP Top 10을 따릅니다
- "이 코드에서 A03이 터질 수 있나?" 같은 체크리스트를 돌릴 수 있게 됩니다

## 한 눈에 보는 표

| # | 이름 | 한 줄 정의 |
|---|------|-----------|
| A01 | Broken Access Control | 권한 검증 누락·우회 |
| A02 | Cryptographic Failures | 민감 데이터의 약한 암호화·평문 저장 |
| A03 | Injection | 사용자 입력이 코드로 해석됨 |
| A04 | Insecure Design | 설계 단계의 위협 모델 부재 |
| A05 | Security Misconfiguration | 기본값·오픈 포트·과한 에러 노출 |
| A06 | Vulnerable and Outdated Components | 패치 누락 의존성 |
| A07 | Identification & Authentication Failures | 약한 인증·세션 |
| A08 | Software & Data Integrity Failures | 무결성 검증 부재 |
| A09 | Security Logging & Monitoring Failures | 침입 탐지 불가 |
| A10 | Server-Side Request Forgery (SSRF) | 서버가 임의 URL을 대리 요청 |

---

## A01. Broken Access Control

**흔한 사례**

- `GET /orders/{id}`에서 로그인만 확인, 소유자 미검증 (BOLA)
- 관리자 API를 프론트에서만 숨김
- JWT 클레임의 role을 맹신
- 디렉토리 트래버설 (`../../etc/passwd`)

**방어 체크리스트**

- [ ] 모든 리소스 접근에 서버측 소유자/ACL 검증
- [ ] 실패는 fail closed (기본 거부)
- [ ] 403/404 전략 통일 (정보 유출 최소화)
- [ ] 배치·크론·내부 API에도 인가 적용

자세히: [인증 vs 인가](auth-vs-authz.md)

---

## A02. Cryptographic Failures

**흔한 사례**

- 비밀번호를 MD5/SHA-1/SHA-256으로 해시
- 민감 정보(주민번호, 카드번호) 평문 저장
- HTTP로 토큰 전송
- 약한 난수 생성기(`Math.random()`)로 토큰 생성
- 자체 개발 암호화 (`custom crypto`)

**방어 체크리스트**

- [ ] 비밀번호: **argon2id / bcrypt / scrypt** + work factor ([비밀번호 해싱](password-hashing.md))
- [ ] TLS 1.2+ 만 허용, HSTS 설정, 내부 통신도 암호화
- [ ] 민감 필드는 애플리케이션 또는 DB 레벨로 암호화 (key는 KMS/Vault)
- [ ] 난수는 CSPRNG (`crypto.randomBytes`, `secrets` 모듈, `SecureRandom`)
- [ ] 직접 암호 알고리즘을 구현하지 않는다 — 검증된 라이브러리 사용

!!! danger "절대 하지 말 것"
    - 패스워드를 양방향 암호화(DES/AES)로 저장
    - 솔트를 모든 사용자에게 동일한 값으로
    - 자체 JWT 파서/서명 구현
    - AES를 ECB 모드로

---

## A03. Injection

SQL, Command, LDAP, XSS, Template, NoSQL 등 다양합니다. 공통 원인은 **사용자 입력이 코드/쿼리로 해석되는 것**.

### SQL Injection

```
# Bad — 문자열 연결
query = "SELECT * FROM users WHERE email = '" + email + "'"

# Good — Parameterized query
query = "SELECT * FROM users WHERE email = ?"
db.execute(query, [email])
```

- ORM을 쓰더라도 **raw 쿼리**에서 실수 — `session.execute(f"... {user_input} ...")` 금물
- 동적 테이블/컬럼명은 파라미터 바인딩이 안 되므로 **allowlist**로 검증

### Command Injection

```
# Bad
os.system(f"convert {filename} out.png")

# Good — 언어 API로 인자 배열 사용
subprocess.run(["convert", filename, "out.png"], shell=False)
```

사용자 입력을 **셸에 넘기지 않는다**. 언어의 구조적 API 사용.

### XSS (Cross-Site Scripting)

서버가 사용자 입력을 **이스케이프 없이** HTML/JS로 출력하면 공격자가 임의 스크립트 실행.

- 프레임워크의 자동 이스케이프 사용 (Jinja2, React JSX, Thymeleaf 등 기본)
- 탈출구(`dangerouslySetInnerHTML`, `v-html`, `|safe`)는 **DOMPurify** 등으로 정제 후
- CSP (Content Security Policy) 헤더로 2차 방어 — nonce 기반, `unsafe-inline` 금지

### Template Injection / SSTI

사용자 입력이 서버 템플릿 엔진에 그대로 들어가면 RCE로 확장 가능. 사용자 제공 문자열은 **데이터**로만, 템플릿으로 해석되지 않게.

**방어 체크리스트**

- [ ] 파라미터 바인딩(prepared statements)만 사용
- [ ] 셸 호출 시 인자 배열 + `shell=False`
- [ ] HTML 출력은 프레임워크 자동 이스케이프
- [ ] CSP nonce 기반 (`script-src 'nonce-xxx' 'strict-dynamic'`)

---

## A04. Insecure Design

설계 단계에서 **위협 모델**을 만들지 않아 구조적으로 취약한 경우.

**흔한 사례**

- 비밀번호 재설정 플로우에서 예측 가능한 토큰
- "비밀번호를 잊어버렸나요?" 에서 사용자 존재 여부를 노출
- 다이렉트 객체 참조가 기본 설계 (BOLA 유발)
- 과도한 재시도 허용 (크리덴셜 스터핑)

**방어 체크리스트**

- [ ] 주요 기능에 **위협 모델링** (STRIDE 등) 적용
- [ ] 비즈니스 로직 단위 테스트에 **남용 시나리오** 포함 (abuse case)
- [ ] 보안 레벨별 레이트 리밋 (로그인 5회/15분, 일반 API 별도)
- [ ] 설계 리뷰에 보안 관점을 포함

---

## A05. Security Misconfiguration

**흔한 사례**

- Debug 모드로 프로덕션 배포 (스택 트레이스 노출)
- CORS `*` + credentials
- 기본 관리자 계정 (admin/admin)
- 오픈된 관리 포트 (6379/27017/9200 등 인증 없이)
- 필요 없는 HTTP 메서드 허용
- 디렉토리 리스팅 활성화

**방어 체크리스트**

- [ ] 프로덕션에서 debug off, 스택 트레이스는 로그에만
- [ ] CORS: 명시적 허용 오리진만
- [ ] 보안 헤더: HSTS, X-Content-Type-Options, X-Frame-Options, CSP
- [ ] 관리 포트는 내부망 + 인증 + 네트워크 ACL
- [ ] 컨테이너 이미지에 불필요한 서비스 없이 (minimal base image)
- [ ] IaC로 설정 관리, 수동 변경 금지

---

## A06. Vulnerable and Outdated Components

**흔한 사례**

- 수개월 밀린 의존성
- 라이선스 미검증 패키지
- 내부 포크를 방치

**방어 체크리스트**

- [ ] CI에서 `npm audit` / `pip-audit` / `trivy` / `snyk` — high/critical 에서 실패
- [ ] Dependabot/Renovate로 PR 자동 생성, 주간 리뷰
- [ ] 패치 릴리스는 CI 통과 시 바로, 마이너/메이저는 계획적으로
- [ ] 컨테이너 베이스 이미지도 정기 업데이트 (scratch/distroless 선호)
- [ ] SBOM(Software Bill of Materials) 생성·보관

---

## A07. Identification and Authentication Failures

**흔한 사례**

- 비밀번호 복잡도 규칙만 강요하고 차단 목록 없음
- 2FA 미지원
- 세션 ID 재생성 없음 (고정 세션 공격)
- 크리덴셜 스터핑(다른 사이트에서 유출된 ID/PW 세트로 시도)에 대한 방어 없음

**방어 체크리스트**

- [ ] 로그인 실패 5회/15분 이상 시 lock-out 또는 캡차
- [ ] 로그인·비밀번호 변경 시 **세션 ID 재발급**
- [ ] 2FA 선택 제공 (TOTP)
- [ ] HaveIBeenPwned API로 차단 목록 필터
- [ ] 비밀번호 변경·이메일 변경 알림 메일

자세히: [세션과 JWT](jwt-session.md), [비밀번호 해싱](password-hashing.md)

---

## A08. Software and Data Integrity Failures

**흔한 사례**

- 업데이트를 서명 검증 없이 수용 (자동 업데이트 공격 벡터)
- CI/CD 파이프라인의 시크릿 도난
- 외부 스크립트 로드 시 SRI(Subresource Integrity) 없음
- 신뢰 경계를 넘는 역직렬화(`pickle`, Java `ObjectInputStream`)에 사용자 입력

**방어 체크리스트**

- [ ] 신뢰 경계를 넘는 역직렬화 금지 — 필요하면 JSON/Protobuf
- [ ] CI/CD: 커밋 서명, 프로덕션 시크릿은 OIDC로 단기 발급
- [ ] CDN 외부 스크립트에 `integrity` 해시 붙이기
- [ ] 배포 아티팩트는 **서명** (cosign 등)

---

## A09. Security Logging and Monitoring Failures

"침입이 있어도 모른다"는 상태.

**흔한 사례**

- 로그인 실패, 권한 거부, 관리자 액션이 로그에 없음
- 로그가 있어도 알람이 없음
- 민감 정보가 로그에 남아 있어 조사 시 또 다른 문제

**방어 체크리스트**

- [ ] 주요 이벤트 로깅: 인증 성공/실패, 권한 거부, 관리자 액션, 데이터 export
- [ ] 구조화 로깅 + 중앙 집중 (ELK/Datadog/CloudWatch)
- [ ] 이상 탐지 알람 (로그인 실패 급증, 관리자 API 비정상 호출)
- [ ] 민감 데이터는 절대 로그에 남기지 않음
- [ ] 로그 보존 기간 정의 (운영 90일, 감사 1년+)

관찰성 일반: [8장 관찰성](../08-observability/index.md)

---

## A10. Server-Side Request Forgery (SSRF)

!!! danger "SSRF는 클라우드 환경에서 특히 치명적"
    공격자가 **서버가 임의 URL을 대리 요청하게** 만드는 공격. 클라우드(AWS/GCP/Azure)에서는 메타데이터 엔드포인트(`http://169.254.169.254/latest/meta-data/`)를 호출해 **IAM 자격 증명을 탈취**당한 사례가 다수.

### 전형 시나리오

```
# 사용자가 이미지 URL을 주면 서버가 다운로드
POST /import
{ "url": "http://attacker.com/image.png" }

# 공격자가 보내는 URL
{ "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials/..." }
```

서버는 내부망에서 돌고 있고, 외부에서 직접 닿을 수 없는 대시보드(`http://internal-admin/`), DB, 메타데이터에 접근 가능.

### SSRF 방어 — 내부 CIDR 차단

```mermaid
flowchart TD
    A[사용자 입력 URL] --> B[DNS 조회]
    B --> C{해석된 IP가 내부?}
    C -->|예| X[차단]
    C -->|아니오| D[요청 실행]
    D --> E{리다이렉트?}
    E -->|예| B
    E -->|아니오| F[응답 반환]
```

- **DNS rebinding** 방어: 해석된 IP를 기억하고 **그 IP로 직접** 연결 (또 해석하지 않게)
- 리다이렉트를 따라갈 때마다 **재검증**

### 차단할 IP 범위 (사설 네트워크)

| 대역 | 범위 | 설명 |
|------|------|------|
| `10.0.0.0/8` | 10.x.x.x | 사설 |
| `172.16.0.0/12` | 172.16~31.x.x | 사설 |
| `192.168.0.0/16` | 192.168.x.x | 사설 |
| `169.254.0.0/16` | 169.254.x.x | Link-local, **클라우드 메타데이터** |
| `127.0.0.0/8` | 127.x.x.x | 로컬호스트 |
| `::1/128`, `fc00::/7`, `fe80::/10` | | IPv6 대응 |

**방어 체크리스트**

- [ ] 외부 URL fetch에 **도메인 allowlist** 우선 고려
- [ ] 불가피하다면 위 CIDR **차단**
- [ ] DNS → IP 고정 후 연결
- [ ] 리다이렉트 추적 시 매 홉마다 재검증
- [ ] 클라우드: IMDSv2 강제(AWS), 메타데이터 접근 제한
- [ ] 타임아웃·응답 크기 제한

---

## 이 10개를 코드 리뷰에서 쓰는 법

PR 리뷰 시 다음 질문을 습관으로:

1. **A01** — 이 엔드포인트는 누가 호출할 수 있나? 리소스 소유자를 검증하나?
2. **A02** — 새로 저장하는 민감 데이터가 있나? 어떻게 암호화하나?
3. **A03** — 사용자 입력이 쿼리/커맨드/템플릿/HTML로 들어가나?
4. **A05** — 디버그 모드·기본 계정·과한 에러 노출은?
5. **A07** — 인증·세션 흐름을 건드리나?
6. **A08** — 역직렬화·외부 아티팩트 신뢰?
7. **A09** — 이 액션이 감사 로그에 남는가?
8. **A10** — 외부 URL을 서버가 fetch 하는가?

## 더 읽을거리

- OWASP Top 10 2021 — [owasp.org/Top10](https://owasp.org/Top10/)
- OWASP API Security Top 10 (API 전용)
- OWASP Cheat Sheet Series — 주제별 구체 지침
- NIST SP 800-53 — 보안 통제 카탈로그
