---
title: 인증·인가와 보안
description: 체크리스트가 아닌 사고방식으로서의 백엔드 보안
---

# 6. 인증·인가와 보안

> "보안은 체크리스트가 아니라 사고방식입니다."

체크리스트는 이미 알려진 실수를 막아 주지만, 처음 보는 상황은 막지 못합니다. 이 챕터는 신입이 **보안적으로 사고할 수 있게** 하는 것을 목표로 합니다. 모든 입력을 의심하고, 모든 권한을 서버에서 검증하고, 모든 비밀은 어디에도 남기지 않는 습관.

## 왜 이게 중요한가

보안 버그는 기능 버그와 성격이 다릅니다.

- **조용히 발생**합니다. 공격자는 알람을 울려주지 않습니다
- **한 번 뚫리면 복구 비용이 큽니다**. 데이터 유출은 돌이킬 수 없습니다
- **규제가 있습니다**. GDPR, PIPA(개인정보보호법), PCI DSS 등은 사후 대응만으로 끝나지 않습니다
- **코드 리뷰로 잡아야 합니다**. 테스트로 "모든 공격이 막혔다"를 증명할 수 없습니다

신입 엔지니어가 보안 실수로 서비스 전체를 위험에 빠뜨리는 가장 흔한 경로는 두 가지입니다: **인가 누락**(BOLA)과 **시크릿 커밋**. 이 챕터는 그 둘을 포함한 주요 항목을 다룹니다.

## 이 챕터의 지도

<div class="grid cards" markdown>

-   :material-account-key: **인증 vs 인가**

    ---

    Authentication과 Authorization, RBAC/ABAC, BOLA, Mass Assignment.

    [:octicons-arrow-right-24: 읽기](auth-vs-authz.md)

-   :material-shield-alert: **OWASP Top 10**

    ---

    2021 기준 10대 위협, 백엔드에서의 흔한 사례와 방어.

    [:octicons-arrow-right-24: 읽기](owasp-top10.md)

-   :material-cookie-lock: **세션과 JWT**

    ---

    세션 쿠키와 JWT의 동작, 장단점, revocation, refresh token.

    [:octicons-arrow-right-24: 읽기](jwt-session.md)

-   :material-lock-question: **비밀번호 해싱**

    ---

    bcrypt/scrypt/argon2id, work factor, NIST 비밀번호 정책.

    [:octicons-arrow-right-24: 읽기](password-hashing.md)

-   :material-key-variant: **시크릿 관리**

    ---

    환경 변수의 한계, 시크릿 매니저, 실수로 커밋한 시크릿 처리 절차.

    [:octicons-arrow-right-24: 읽기](secrets-management.md)

</div>

## OWASP Top 10 (2021) — 한 눈에

| # | 항목 | 한 줄 요약 |
|---|------|-----------|
| A01 | Broken Access Control | 권한 검증 누락·우회 — **가장 흔한** 위협 |
| A02 | Cryptographic Failures | 약한/잘못된 암호화, 평문 저장 |
| A03 | Injection | SQL/Command/XSS 등 인젝션 |
| A04 | Insecure Design | 설계 단계의 위협 모델 부재 |
| A05 | Security Misconfiguration | 기본 계정·오픈 포트·과한 에러 노출 |
| A06 | Vulnerable Components | 패치 누락된 오픈소스 의존성 |
| A07 | Identification & Auth Failures | 약한 인증, 세션 관리 부실 |
| A08 | Software & Data Integrity | 서명 없는 업데이트, CI/CD 파이프라인 공격 |
| A09 | Logging & Monitoring Failures | 침입 탐지 불가 |
| A10 | SSRF | 서버가 내부 네트워크로 요청을 대리 송출 |

세부 내용과 방어 체크리스트는 [OWASP Top 10 페이지](owasp-top10.md) 참고.

## 전제하는 보안 마인드셋

이 챕터 전체가 가정하는 원칙입니다.

1. **모든 입력은 적대적이다** — 클라이언트, 다른 서비스, 환경 변수, DB에서 온 값 모두
2. **권한 검증은 서버에서만 유효하다** — 클라이언트 검증은 UX일 뿐
3. **최소 권한 (Least Privilege)** — 코드·DB 사용자·배포 토큰 모두
4. **Defense in Depth** — 한 겹이 뚫려도 다음 겹이 막도록
5. **Fail Safe** — 오류 시 **허용이 아니라 거부**로 떨어진다
6. **비밀은 분리한다** — 코드에서, 로그에서, 에러 메시지에서
7. **감사 가능성 (Auditability)** — 누가 언제 무엇을 했는지 추적 가능

!!! danger "보안 문제로 간주되는 기본 행동"
    다음은 PR에서 **[blocker]** 로 막히는 기본 규칙입니다.

    - 패스워드·토큰·키·PII를 로그에 남기기
    - `eval`, `exec`, 셸에 사용자 입력 전달
    - SQL에 문자열 보간(`"... WHERE id = " + userId`)
    - CORS `*` + credentials
    - `JWT`의 `alg: none` 수용
    - 환경 변수를 제외한 **모든** .env 파일 커밋
    - 외부 URL을 받아 서버가 대신 fetch (SSRF 방어 없이)

## 이 챕터를 끝내면 할 수 있게 되는 것

- 모든 엔드포인트의 **인증·인가**를 서버 측에서 검증한다
- 리소스 접근 시 **소유자 체크**를 빠뜨리지 않는다 (BOLA 방어)
- **세션과 JWT**의 트레이드오프를 설명하고 상황에 맞게 선택할 수 있다
- 비밀번호를 저장할 때 **argon2id 또는 bcrypt**를 work factor와 함께 적용한다
- 시크릿이 실수로 커밋되었을 때 **즉시 로테이션 + 히스토리 제거** 절차를 실행한다
- PR 리뷰에서 OWASP Top 10 항목을 자연스럽게 떠올린다

## 전제 지식

- HTTP의 기본 (쿠키, 헤더, 메소드) — [4장 HTTP 기초](../04-network-http-api/http-fundamentals.md)
- REST의 리소스 개념 — [4장 REST API 설계](../04-network-http-api/rest-api.md)
- 트랜잭션 기초 — [5장 트랜잭션](../05-database-sql/transactions.md)

## 더 읽을거리

- OWASP Top 10 — [owasp.org/Top10](https://owasp.org/Top10/)
- OWASP Cheat Sheet Series — 주제별 구체 지침
- 『Web Application Hacker's Handbook』 — 공격자 관점
- NIST SP 800-63B — 디지털 인증 가이드라인 (비밀번호 정책의 표준)
- 『The Tangled Web』 — Michal Zalewski (웹 보안의 원리)

---

**Next:** [인증 vs 인가 →](auth-vs-authz.md)
