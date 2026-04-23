---
title: 백엔드 신입 온보딩 매뉴얼
description: 10년차 시니어가 정리한, 신입 백엔드 엔지니어가 반드시 알아야 할 핵심 지식
---

# 백엔드 신입 온보딩 매뉴얼

> "좋은 백엔드 엔지니어는 코드를 잘 짜는 사람이 아니라, **왜 그 코드가 운영 환경에서 안전하게 돌아가는지**를 설명할 수 있는 사람입니다."

이 매뉴얼은 갓 입사한 신입 백엔드 엔지니어가 **첫 3~6개월 동안 반드시 내재화해야 할 지식**을 10개의 챕터로 정리합니다. 언어·프레임워크에 종속되지 않는 **원리·원칙 중심**으로 작성되었으며, 각 챕터는 실무에서 가장 자주 마주치는 실수와 교정 패턴을 함께 다룹니다.

!!! tip "이 문서의 사용법"
    - **순서대로 읽을 필요는 없습니다.** 지금 하고 있는 업무와 관련된 챕터부터 열어 보세요.
    - 각 챕터 끝의 "체크리스트"는 **리뷰·1on1에서 스스로 점검**하는 용도로 쓰입니다.
    - "자주 하는 실수" 섹션은 시니어가 실제 코드 리뷰에서 반복해서 지적한 내용만 모았습니다.

## 챕터 맵

<div class="grid cards" markdown>

-   :material-laptop: **1. 개발 환경과 도구**

    ---

    셸, 에디터, 패키지 매니저, dotfiles — 첫 주에 세팅해야 할 모든 것.

    [:octicons-arrow-right-24: 시작하기](01-dev-environment/index.md)

-   :material-source-branch: **2. Git과 협업**

    ---

    Git 내부 모델부터 브랜치 전략, PR 작성, 코드 리뷰까지.

    [:octicons-arrow-right-24: 시작하기](02-git-collaboration/index.md)

-   :material-code-braces: **3. 언어와 런타임**

    ---

    자료구조, 동시성, 메모리/GC, 에러 처리 패턴.

    [:octicons-arrow-right-24: 시작하기](03-language-runtime/index.md)

-   :material-api: **4. 네트워크와 API**

    ---

    HTTP 기초, REST 설계, 상태 코드, 버저닝, GraphQL/gRPC 개요.

    [:octicons-arrow-right-24: 시작하기](04-network-http-api/index.md)

-   :material-database: **5. 데이터베이스와 SQL**

    ---

    인덱스 원리, 트랜잭션 격리 수준, N+1, 마이그레이션.

    [:octicons-arrow-right-24: 시작하기](05-database-sql/index.md)

-   :material-shield-lock: **6. 인증·인가와 보안**

    ---

    OWASP Top 10, 세션 vs JWT, 비밀번호 해싱, 시크릿 관리.

    [:octicons-arrow-right-24: 시작하기](06-auth-security/index.md)

-   :material-test-tube: **7. 테스트와 품질**

    ---

    테스트 피라미드, 단위·통합·E2E, TDD, 테스트 더블.

    [:octicons-arrow-right-24: 시작하기](07-testing/index.md)

-   :material-chart-line: **8. 관찰성**

    ---

    구조화 로깅, 메트릭·SLO, 분산 트레이싱, 알람 설계.

    [:octicons-arrow-right-24: 시작하기](08-observability/index.md)

-   :material-rocket-launch: **9. 배포와 CI/CD**

    ---

    컨테이너, 파이프라인, 롤링·블루/그린·카나리아, IaC.

    [:octicons-arrow-right-24: 시작하기](09-deployment-cicd/index.md)

-   :material-fire: **10. 장애 대응과 성장**

    ---

    인시던트 프로토콜, 온콜·포스트모템, 시니어 로드맵.

    [:octicons-arrow-right-24: 시작하기](10-incident-career/index.md)

</div>

## 이 매뉴얼이 전제하는 것

- **쓰는 언어는 바뀌지만 원리는 바뀌지 않는다.** 이 문서는 특정 언어(Java/Kotlin, Go, Python, Node.js, Rust 등) 문법을 다루지 않습니다. 예시는 최소한의 의사 코드(pseudo code)로 등장합니다.
- **"동작하게" 만드는 것과 "운영 가능하게" 만드는 것은 다릅니다.** 이 문서의 절반 이상은 운영(observability, 장애, 보안)에 할애됩니다.
- **혼자 잘하는 것보다 팀으로 잘하는 것이 중요하다.** Git 협업, 커밋 컨벤션, PR/코드 리뷰 등을 단순한 절차가 아니라 **팀의 사고 속도를 결정하는 레버리지**로 다룹니다.

## 매뉴얼 밖에서 꼭 같이 읽어야 할 것

| 분야 | 권장 자료 |
|------|-----------|
| 시스템 설계 | 『Designing Data-Intensive Applications』 — Martin Kleppmann |
| 분산 시스템 SRE | Google SRE Book (무료 공개) |
| DB 내부 | 『Database Internals』 — Alex Petrov |
| 코드 품질 | 『A Philosophy of Software Design』 — John Ousterhout |
| 커리어 | 『The Staff Engineer's Path』 — Tanya Reilly |

## 3개월 후의 나를 위한 체크리스트

입사 후 3개월이 지났을 때 아래 항목을 자신있게 "예"라고 답할 수 있다면, 이 매뉴얼이 제 역할을 한 것입니다.

- [ ] 우리 서비스의 주요 API를 HTTP 레벨에서 설명할 수 있다.
- [ ] 내가 만든 엔드포인트가 **어떤 인덱스를 타는지** 알고 있다.
- [ ] 장애가 발생했을 때 **어떤 로그·메트릭·트레이스를** 봐야 하는지 안다.
- [ ] 내 코드가 **롤백될 수 있는** 방식으로 배포되고 있다.
- [ ] 시크릿을 코드·로그에 남기지 않는다. (그리고 팀의 누구에게도 그렇게 하지 않게 한다.)
- [ ] PR 리뷰에서 **[blocker] / [suggestion] / [nit]** 을 구분해서 달 수 있다.

---

**Next:** [1장 — 개발 환경과 도구 →](01-dev-environment/index.md)
