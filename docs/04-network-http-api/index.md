---
title: 4. 네트워크와 API
description: HTTP 프로토콜, REST 설계, 상태 코드, 버저닝, 대안 프로토콜 개관
---

# 4. 네트워크와 API

백엔드 엔지니어가 매일 가장 많이 만지는 레이어는 API 경계입니다. API는 단순히 "요청을 받아 응답을 주는 창구"가 아니라, **서비스와 서비스를, 서비스와 사용자를 연결하는 계약**입니다. 계약이 일관되지 않으면 신뢰도가 떨어지고, 변경이 어려워지고, 장애가 전파됩니다.

## 왜 API 설계부터 공부해야 하는가

신입 시기에 API는 "프레임워크가 알아서 해주는 것"처럼 느껴집니다. `@GetMapping("/users")` 하나면 끝나니까요. 하지만 다음과 같은 질문이 들어올 때 대부분 얼어붙습니다.

- 이 API의 타임아웃은 얼마로 잡혀 있는가?
- 클라이언트가 재시도해도 안전한가(멱등한가)?
- 요청이 1초 넘게 걸리면 어떻게 되는가?
- v2 모바일 앱이 배포되어도 v1을 쓰는 기존 사용자는 안전한가?
- 200을 돌려주는데 사실은 실패한 케이스는 없는가?

이 질문들에 답하려면 **HTTP 프로토콜 자체**, **REST의 의도**, **상태 코드의 의미론**, **버저닝 전략**을 안정적으로 알고 있어야 합니다.

!!! abstract "이 챕터의 한 줄 요약"
    **API는 UI가 아니라 계약이다.** 계약서는 모호하지 않아야 하고, 바꿀 때 기존 서명자를 고려해야 한다.

## 하위 페이지 맵

<div class="grid cards" markdown>

-   :material-protocol: **HTTP 기초**

    ---

    HTTP/1.1 → /2 → /3의 변화, 메서드 시맨틱, 헤더, 쿠키, CORS, 캐싱, 커넥션 풀링.

    [:octicons-arrow-right-24: 읽기](http-fundamentals.md)

-   :material-api: **REST API 설계**

    ---

    리소스 네이밍, CRUD 매핑, 페이지네이션, 필터링, 응답 envelope, 에러 포맷.

    [:octicons-arrow-right-24: 읽기](rest-api.md)

-   :material-traffic-light: **상태 코드와 에러**

    ---

    2xx/4xx/5xx 의미론, 400 vs 422, 401 vs 403, 자주 틀리는 케이스, Retry-After.

    [:octicons-arrow-right-24: 읽기](status-codes.md)

-   :material-source-branch: **버저닝과 하위 호환**

    ---

    URL vs 헤더 vs 쿼리 비교, SemVer, breaking change 정의, Deprecation 프로세스.

    [:octicons-arrow-right-24: 읽기](versioning.md)

-   :material-graphql: **GraphQL과 gRPC**

    ---

    REST 외 선택지. 언제 유리하고 언제 불필요한가. 신입 입장에서 지금 바꿔야 할까?

    [:octicons-arrow-right-24: 읽기](graphql-grpc.md)

</div>

## 이 챕터를 읽는 순서

1. **웹 API를 처음 만든다** → [HTTP 기초](http-fundamentals.md) → [REST API 설계](rest-api.md) → [상태 코드](status-codes.md)
2. **기존 API에 기능을 추가한다** → [버저닝](versioning.md) → [REST API 설계](rest-api.md)
3. **다른 조직/팀과 API 통합** → [상태 코드](status-codes.md) → [버저닝](versioning.md)
4. **"REST 말고 다른 거 쓸까?" 고민 중** → [GraphQL과 gRPC](graphql-grpc.md)

## 계약으로서의 API

좋은 API를 만들기 위한 공통 원칙입니다. 이후 페이지들은 이 원칙을 구체적으로 풀어갑니다.

!!! tip "좋은 API의 다섯 가지 속성"
    1. **예측 가능하다** — 유사한 리소스는 유사한 방식으로 조작된다.
    2. **멱등성이 명시된다** — 같은 요청을 두 번 보내도 되는지 클라이언트가 안다.
    3. **변경이 안전하다** — 기존 클라이언트를 깨뜨리지 않고 추가할 수 있다.
    4. **실패가 구조화된다** — 에러도 성공만큼 명확한 형태로 돌아온다.
    5. **문서가 코드와 동기화된다** — OpenAPI/SDL 같은 스키마가 출처다.

## 선행 지식 체크

- [ ] HTTP 요청/응답 한 번을 브라우저 개발자 도구로 읽을 수 있다
- [ ] JSON 구조를 이해하고 작성할 수 있다
- [ ] 클라이언트와 서버가 TCP 연결 위에서 주고받는다는 것을 안다
- [ ] curl 또는 Postman으로 API를 호출해본 적 있다

## 이 챕터를 마치면

- 내가 만드는 API에 **왜 이 상태 코드인지** 근거를 댈 수 있다
- 페이지네이션 방식(offset vs cursor)을 데이터 성격에 맞게 선택한다
- Breaking change와 non-breaking change를 구분하고, 배포 순서를 설계한다
- REST 외 선택지(GraphQL, gRPC)를 필요한 상황에서 제안할 수 있다
- 타임아웃, 재시도, 멱등성이 API 경계에서 어떻게 맞물리는지 설명한다

## 관련 챕터

- 에러를 API 경계로 바꿔 내보내는 규칙 → [에러 처리 패턴](../03-language-runtime/error-handling.md)
- 동시 요청에 따른 중복/유실 처리 → [동시성](../03-language-runtime/concurrency.md)
- API 뒤에서 돌아가는 DB 설계 → [데이터베이스와 SQL](../05-database-sql/index.md)
- API의 인증·인가 경계 → [인증·인가와 보안](../06-auth-security/index.md)

---

**Next:** [HTTP 기초 →](http-fundamentals.md)
