---
title: GraphQL과 gRPC
description: REST 외 선택지의 장단점과 "지금 선택을 바꿔야 하는가"에 대한 답
---

# GraphQL과 gRPC

REST를 배우고 나면 "더 좋은 것이 있지 않을까?" 라는 생각이 듭니다. 블로그·컨퍼런스에서 GraphQL과 gRPC가 자주 언급되어 더 그렇습니다. 이 페이지는 세 프로토콜의 **실전 장단점**을 비교하고, 신입 입장에서 **지금 당장 바꿔야 하는가**에 대한 솔직한 답을 드립니다.

## 왜 이게 중요한가

기술 선택은 팀의 2~5년 코스트를 결정합니다. 신입이 "REST는 구식이니 GraphQL로 바꾸자"고 제안했다가 도메인·인프라·팀 역량 부족으로 롤백한 사례가 많습니다. 본인이 쓰게 될 선택을 **타인의 주장이 아니라 원리**로 이해할 수 있어야 합니다.

!!! abstract "결론을 먼저"
    대부분의 팀에, 대부분의 신입에게, **REST가 여전히 맞는 답**입니다. 이유는 도구 성숙도, 인프라 친화성, 문제 해결의 단순성입니다. 단, **특정 문제**에 대해 GraphQL/gRPC가 확연히 유리한 영역이 있습니다.

## 세 프로토콜 비교

| 항목 | REST | GraphQL | gRPC |
|------|------|---------|------|
| 전송 | HTTP/1.1~3 | HTTP/1.1~2 (주로 POST) | HTTP/2 |
| 포맷 | JSON (주로) | JSON | Protobuf (바이너리) |
| 스키마 | OpenAPI (선택) | SDL (필수) | .proto (필수) |
| 오버/언더페치 | 발생 | 없음 (쿼리로 정확히) | 없음 (메시지 정의대로) |
| 캐싱 | HTTP 캐시 그대로 | 어려움 (POST + 동적 쿼리) | 없음 (바이너리, 클라이언트 직접) |
| 브라우저 지원 | 네이티브 | 네이티브 (HTTP) | 제한 (gRPC-Web 필요) |
| 스트리밍 | SSE, 청크 | Subscription (WebSocket) | 양방향 스트리밍 네이티브 |
| 도구 | 풍부 (Postman, curl 등) | 풍부 (Apollo, Relay) | 성장 중 |
| 러닝 커브 | 낮음 | 중간 | 중간~높음 |
| 내부/외부 | 둘 다 | 주로 외부 BFF | 주로 내부 서비스 간 |

## GraphQL

### 무엇을 푸는가

REST의 대표적 불편 두 가지를 해결합니다.

1. **오버페칭**: `GET /users/42`가 40개 필드를 돌려주는데 클라이언트는 2개만 필요.
2. **언더페칭**: 화면 한 번 그리려고 `/users/42` + `/users/42/orders` + `/orders/*/items` — 여러 요청.

GraphQL은 쿼리를 클라이언트가 작성합니다.

```graphql
query {
  user(id: 42) {
    name
    email
    orders(last: 5) {
      id
      total
      items { productName, quantity }
    }
  }
}
```

한 요청에 필요한 데이터만, 필요한 모양으로. 모바일·다양한 화면 대응에 유리합니다.

### 강점

- **정확한 페칭**: 네트워크·배터리 절약. 모바일 BFF 패턴에 적합.
- **강한 스키마**: SDL이 타입을 강제. 클라이언트 코드 생성도 자동.
- **다중 리소스 조합**: 한 엔드포인트(`/graphql`)에서 여러 리소스 조합 응답.
- **점진적 마이그레이션**: 기존 REST를 backing으로 깔고 GraphQL 게이트웨이.

### 약점

- **N+1 함정**: resolver가 순진하게 DB를 호출하면 쿼리당 수백 개 DB 콜. **DataLoader** 같은 배치 레이어가 필수.
- **복잡도 폭발**: 클라이언트가 임의의 쿼리를 보낼 수 있으면, **서버 비용 예측이 어려움**. Query depth limit, complexity budget으로 방어.
- **캐싱이 어렵다**: HTTP 캐시를 못 씀(POST, 동적 쿼리). Persisted query + CDN 또는 Apollo 수준 캐시로 해결.
- **파일 업로드·스트리밍 복잡**: multipart 스펙 따로, subscription은 WebSocket.
- **보안 경계 설계**: 한 엔드포인트에 모든 필드 접근이 몰려 **필드 단위 권한 검사**가 필요. 안 그러면 Mass-Assignment-like 유출.
- **러닝 커브**: 스키마 설계, resolver 계층, 성능 튜닝 모두 팀 학습 필요.

### 유리한 경우 / 불리한 경우

**유리**

- 모바일 앱 + 웹 + 파트너 API 모두 요구하는 **BFF**
- 복잡한 UI (대시보드, 소셜 피드) — 한 화면 = 다수 리소스
- 제품 팀이 백엔드 팀 대기 없이 **필요한 필드를 직접 추가**하고 싶은 조직

**불리**

- CRUD 중심의 단순 서비스
- 캐싱·CDN 의존도 높은 공개 API
- 모니터링·트러블슈팅 경험이 적은 팀

### N+1 예제

```graphql
query { users { id, name, orders { id, total } } }
```

순진한 구현은 users 1번 + orders N번. DataLoader로 묶어야 2번으로.

```text
# 의사 코드: resolver에서
UserType.orders = (user) => orderLoader.load(user.id)
# orderLoader가 같은 틱의 요청을 모아 1번의 batch 쿼리로
```

!!! warning "GraphQL 도입 전 반드시 점검"
    - DataLoader 또는 동등 배치 레이어가 **모든 관계 resolver에 적용**되는가
    - 쿼리 복잡도/깊이 제한이 있는가
    - 퍼시스턴트 쿼리(persisted query)로 쿼리 화이트리스트를 두는가
    - 필드 단위 권한이 정의되어 있는가

## gRPC

### 무엇을 푸는가

서비스 간 **내부 통신**의 정확성과 성능.

- **Protobuf** 스키마로 메시지를 정의하고, 코드 생성으로 언어 간 타입 안전성 보장.
- **HTTP/2** 위에서 동작해 멀티플렉싱·스트림 활용.
- **바이너리 포맷**으로 JSON 대비 직렬화/전송 크기 절감.

```protobuf
service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc StreamEvents(StreamEventsRequest) returns (stream Event);
}

message User {
  int64 id = 1;
  string email = 2;
}
```

### 강점

- **강한 타입 + 코드 생성**: 폴리글랏 조직(Go + Java + Python 혼재)에서 특히 가치 높음.
- **작은 페이로드 + 빠른 직렬화**: JSON 대비 수 배. 대량 트래픽에 유리.
- **HTTP/2 네이티브**: 멀티플렉싱, 스트리밍, 압축 헤더.
- **양방향 스트리밍**: 실시간 양방향 대화를 네이티브로.

### 약점

- **브라우저 직접 호출 어려움**: gRPC-Web 프록시 필요. 퍼블릭 API에 부적합.
- **디버깅 난이도**: 바이너리라 `curl`로 못 봄. `grpcurl`, 리플렉션 설정 필요.
- **HTTP 캐시 미활용**: CDN/프록시 캐시가 작동 안 함.
- **로드밸런싱**: HTTP/2 장기 연결 특성상 **L7 LB** 또는 클라이언트 사이드 LB가 필요 (L4로는 불균형).
- **스키마 변경 규율**: 필드 번호 재사용·제거 규칙을 어기면 silent corruption.

### 유리한 경우 / 불리한 경우

**유리**

- **서비스 메시 내부 통신** (Kubernetes + Istio 등)
- 다언어 조직, IDL 기반 코드 생성 혜택이 큰 경우
- 실시간 스트리밍 (로그, 메트릭, 채팅)
- 고트래픽 내부 API (수 KQPS 이상)

**불리**

- 브라우저 직접 호출하는 공개 API
- 팀 경험이 부족하고 트러블슈팅 비용이 부담인 경우
- 디버깅·모니터링 인프라가 gRPC를 지원하지 않는 환경

### 네 가지 스트리밍 모드

| 모드 | 설명 | 예 |
|------|------|-----|
| Unary | 일반 요청/응답 | GetUser |
| Server streaming | 한 번 요청, 여러 응답 | 파일 다운로드, 로그 스트림 |
| Client streaming | 여러 요청, 한 번 응답 | 청크 업로드 |
| Bidirectional | 양쪽 다수 | 채팅, 협업 편집 |

## REST vs GraphQL vs gRPC — 선택 기준

```mermaid
flowchart TD
    Q1{클라이언트가 브라우저 포함?}
    Q1 -->|Yes| Q2{한 화면에 많은 리소스 조합?}
    Q1 -->|No, 내부 서비스 간| Q3{성능·스트리밍 중요?}

    Q2 -->|Yes| GraphQL
    Q2 -->|No, CRUD 중심| REST

    Q3 -->|Yes, 다언어 조직| gRPC
    Q3 -->|보통| REST
```

### 결론 표

| 상황 | 권장 |
|------|------|
| 공개 API (외부 개발자 대상) | REST |
| CRUD 중심 서비스 | REST |
| 모바일 + 웹 동시 대응 BFF | GraphQL or REST + 신중한 응답 설계 |
| 내부 마이크로서비스 간 통신 | gRPC (조직 성숙도 충분 시) or REST |
| 실시간 스트리밍/양방향 | gRPC 또는 WebSocket |
| 복잡한 관리자 대시보드 | GraphQL이 강점 있음 |
| 초기 스타트업 MVP | REST 고정 |

## 흔한 오해

### "GraphQL은 REST보다 빠르다"

**틀렸습니다.** GraphQL은 **네트워크 왕복 수**를 줄이지만, 서버에서는 순진한 구현이면 더 많은 DB 호출을 냅니다. DataLoader + 쿼리 분석 + 캐시 최적화까지 해야 REST 수준 성능.

### "gRPC가 REST보다 모든 면에서 낫다"

**아닙니다.** 작은 규모·단순 서비스에서는 gRPC의 운영 부담(관찰성 툴링, 디버깅, 로드밸런싱)이 REST 단순함을 압도합니다. 트래픽이 많지 않으면 JSON/HTTP의 오버헤드도 체감 불가.

### "REST는 구식이다"

**아닙니다.** REST는 HTTP의 네이티브 설계에 가장 가까운 형태이고, 대부분의 실패는 "REST가 구식이라서"가 아니라 **"REST를 제대로 설계하지 않아서"** 입니다. REST를 제대로 하면 대부분의 요구를 커버합니다.

## 혼용 전략

현실의 시스템은 대부분 **섞어 씁니다.**

- **외부 API**: REST (공개·파트너)
- **모바일/웹 BFF**: GraphQL 또는 REST (팀 선택)
- **내부 서비스 간**: gRPC (고성능 내부), REST (단순 내부)
- **실시간**: WebSocket 또는 gRPC streaming

이것은 "한 가지로 통일" 보다 **문제에 맞는 도구**를 쓰는 실용적 접근입니다.

## 신입 입장에서 — 지금 바꿔야 할까?

거의 **아닙니다.** 이유:

1. **현재 프로젝트의 병목이 REST 때문인 경우가 드묾.** 병목은 보통 DB 쿼리·캐시·배치 미숙에 있습니다.
2. **프로토콜 전환은 재작성이 아니라 병행.** 최소 6개월 ~ 1년의 준비가 필요합니다.
3. **팀 역량의 중심이 이동해야 함.** 한 명이 밀어서 도입했다가 이직하면 방치됩니다.
4. **신입의 첫 가치는 "팀의 도구를 완전히 마스터하는 것"** 입니다. 바꾸자는 주장은 **측정된 문제**와 함께 와야 설득력이 생깁니다.

!!! tip "전환을 진지하게 검토해야 하는 시그널"
    - 같은 화면을 위해 **5개 이상의 REST 엔드포인트**를 순차 호출 중 → GraphQL 검토
    - 서비스 간 **JSON 직렬화**가 프로파일링에서 상위 → gRPC 검토
    - 수십 개의 언어/플랫폼이 혼재하고 IDL 필요성 높음 → gRPC 검토
    - 제품 팀이 백엔드 작업 없이 **필드 추가**하고 싶어 함 → GraphQL 검토

이 시그널 없이 "다른 데서 좋다니까 우리도"는 주의하세요.

## 실전 팁 — 어떤 프로토콜을 쓰든

- **스키마가 출처다.** OpenAPI / SDL / .proto를 버전 관리하고 CI에 포함.
- **코드 생성 활용.** 타입 불일치를 컴파일 타임에 잡는 것이 런타임 디버깅보다 쌉니다.
- **계약 테스트.** Pact, Protobuf validation. 양쪽의 기대를 기계적으로 검증.
- **모니터링은 공통**: 요청률, 에러율, p50/p95/p99. 프로토콜과 무관.
- **타임아웃·재시도·서킷 브레이커는 공통**: [에러 처리 패턴](../03-language-runtime/error-handling.md).

## 자주 하는 실수

!!! warning "실수 1 — GraphQL을 도입하면 자동으로 빨라진다고 믿음"
    DataLoader 없으면 오히려 느려집니다.

!!! warning "실수 2 — gRPC를 브라우저 공개 API로 쓰려 함"
    gRPC-Web 프록시·번거로운 설정이 뒤따릅니다. 공개 API는 REST/GraphQL.

!!! warning "실수 3 — 프로토콜 변경으로 도메인 문제 해결 시도"
    "REST가 복잡하니 GraphQL로" → 도메인 모델이 문제. 스키마를 먼저 정리하세요.

!!! warning "실수 4 — Protobuf 필드 번호 재사용"
    삭제된 필드 번호를 다른 의미로 재사용하면 옛 클라이언트가 **묵시적 데이터 오염**. 번호는 **영구 예약**.

!!! warning "실수 5 — GraphQL 필드 단위 권한 없이 공개"
    단일 엔드포인트에 모든 필드가 노출. 민감 필드에 resolver 레벨 인가 필수.

## 체크리스트

- [ ] REST·GraphQL·gRPC의 핵심 장단점을 한 문장씩 말할 수 있다
- [ ] 각 프로토콜이 "무슨 문제를 푸는가"를 설명할 수 있다
- [ ] 우리 팀이 현재 REST를 쓴다면 **제대로 쓰고 있는지**를 먼저 점검한다
- [ ] 프로토콜 변경을 주장할 때는 **측정된 문제**를 근거로 제시한다
- [ ] GraphQL 도입 시 N+1 방지책(DataLoader)을 갖춘다
- [ ] gRPC 도입 시 디버깅·LB·관찰성 툴링이 준비되었는지 확인한다
- [ ] 혼용을 두려워하지 않는다 (외부 REST + 내부 gRPC 등)

## 더 읽을거리

- GraphQL 공식 가이드 (graphql.org/learn)
- Apollo 『Principled GraphQL』 백서
- gRPC 공식 문서 + gRPC best practices
- Netflix Tech Blog — GraphQL Federation 경험
- 『Designing Data-Intensive Applications』 4장 — 인코딩과 진화
- Google Cloud API Design Guide — RPC vs REST 비교 섹션

---

**Next:** [5장 — 데이터베이스와 SQL →](../05-database-sql/index.md)
