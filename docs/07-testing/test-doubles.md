---
title: 테스트 더블과 안티패턴
description: Dummy / Stub / Spy / Mock / Fake의 정확한 구분, Fake 선호 이유, mock 남용 안티패턴, 시간 의존성 제거
---

# 테스트 더블과 안티패턴

"Mock"이라는 단어는 테스트에서 가장 많이 쓰이면서 가장 잘못 쓰이는 용어입니다. 실제로는 **다섯 종류의 테스트 더블**이 있고, 각각이 해결하는 문제와 일으키는 문제가 다릅니다. 이 페이지는 Gerard Meszaros의 분류를 기준으로 다섯 종을 정확히 구분하고, mock 남용이 왜 위험한지 다룹니다.

## 왜 이게 중요한가

테스트 더블을 잘못 쓰면 테스트는 **구현 세부를 검증하는 시멘트**가 됩니다. 리팩터링을 할 때마다 테스트가 깨지고, 결국 팀은 "테스트가 있어서 못 고친다"는 결론에 도달합니다. 반대로 잘 쓰면 외부 의존성을 격리해 **빠르고 신뢰할 수 있는** 테스트 스위트를 만들 수 있습니다.

## 다섯 가지 테스트 더블

```mermaid
graph TD
    TD[Test Double]
    TD --> Dummy
    TD --> Stub
    TD --> Spy
    TD --> Mock
    TD --> Fake

    Dummy["Dummy<br/>단지 채워 넣는 것"]
    Stub["Stub<br/>미리 정의된 응답 반환"]
    Spy["Spy<br/>호출 기록"]
    Mock["Mock<br/>기대값을 선언"]
    Fake["Fake<br/>단순화된 실제 구현"]
```

### 1. Dummy — 자리 채우기

파라미터 자리를 채우기 위해서만 존재하고, **절대 호출되지 않는** 객체.

```text
# create에 emailService가 필요하지만, 이 테스트 경로에선 호출 안 됨
dummyEmailer = DummyEmailService()   # 아무 것도 하지 않음
service = UserService(dummyEmailer, repo)
service.validate(request)    # 이 경로는 emailer를 건드리지 않음
```

### 2. Stub — 정해진 값을 돌려준다

질문을 하면 **미리 준비된 답을 반환**하는 더블. 상태 검증에 쓴다.

```text
stubRepo = StubRepo()
stubRepo.returnsForFindById(userId, fakeUser)

result = service.getUserProfile(userId)
assert result.name == fakeUser.name
```

### 3. Spy — 호출을 기록한다

Stub처럼 답을 돌려주면서 **어떻게 불렸는지 기록**하는 더블. 나중에 검증용.

```text
spyEmailer = SpyEmailService()
service = UserService(spyEmailer, repo)

service.signup(email="a@b.com")

assert spyEmailer.sentTo.contains("a@b.com")
```

Spy는 **관찰 가능한 행동만 기록**합니다. "호출이 있었다"는 사실 자체가 도메인상 의미 있을 때 씁니다 (예: "가입 후 환영 메일이 발송되어야 한다").

### 4. Mock — 기대값을 미리 선언한다

Mock은 **"이렇게 불릴 것이다"를 미리 선언**하고, 테스트 끝에 그 기대가 맞았는지 검증합니다.

```text
mockEmailer = mock(EmailService)
expect(mockEmailer.send).toBeCalledWith("a@b.com", "welcome")   # 기대 선언

service.signup(email="a@b.com")

verify(mockEmailer)   # 선언된 기대가 다 맞았는지 확인
```

!!! warning "Mock은 구현에 가장 강하게 결합된다"
    Mock은 "**누가**, **어떤 인자로**, **몇 번** 불렸는지"를 고정합니다. 이게 변하면 테스트가 깨지므로, 내부 리팩터링이 즉시 실패로 이어집니다. Mock을 쓸 때는 정말로 **그 상호작용 자체가 도메인 계약**인지 생각해야 합니다.

### 5. Fake — 단순화된 실제 구현

실제로 **동작하는 단순 버전**. 메모리에 데이터를 저장하는 리포지토리, 즉시 답변하는 로컬 HTTP 서버 등.

```text
class InMemoryUserRepo:
    users = {}

    save(user):
        users[user.id] = user

    findById(id):
        return users.get(id)
```

Fake는 **실제 인터페이스를 준수**하므로 교체해도 소비자 코드가 그대로 돌아갑니다.

## 다섯 종 비교 표

| 더블 | 응답을 돌려주나? | 호출을 기록하나? | 검증 방식 | 구현 결합도 |
|------|------------------|------------------|-----------|-------------|
| Dummy | 아니오 | 아니오 | 없음 | 낮음 |
| Stub | 예 (고정) | 아니오 | 상태(state) 검증 | 낮음 |
| Spy | 예 (고정) | 예 | 테스트 후반에 확인 | 중간 |
| Mock | 예 | 예 | 미리 선언한 기대 | **높음** |
| Fake | 예 (동작 로직) | 상태로 관찰 가능 | 상태 검증 | 낮음 |

## Fake가 가장 선호되는 이유

대부분의 경우 **Fake를 쓰는 쪽이 Mock보다 유지보수가 쉽습니다.** 이유는 세 가지입니다.

1. **구현 세부에 덜 종속** — Fake는 인터페이스만 구현합니다. 호출 순서·횟수에 의존하지 않습니다.
2. **여러 테스트에서 재사용** — 한 번 잘 만든 `InMemoryUserRepo`는 수백 개 테스트가 공유할 수 있습니다.
3. **리팩터링 내성** — 프로덕션 코드의 내부가 바뀌어도, 인터페이스만 유지되면 Fake 기반 테스트는 깨지지 않습니다.

### Fake 예 — 메모리 리포지토리

```text
class InMemoryOrderRepo extends OrderRepo:
    orders = {}

    save(order):
        orders[order.id] = copy(order)   # 방어적 복사 — 외부 변경 방지

    findById(id):
        return copy(orders.get(id))

    findByStatus(status):
        return [copy(o) for o in orders.values() if o.status == status]
```

이 Fake는 모든 주문 테스트에서 재사용됩니다. Mock으로 같은 것을 흉내 내려면 매 테스트마다 수십 줄의 설정이 필요합니다.

!!! tip "계약 테스트로 Fake와 실제 구현의 동작이 같음을 보장"
    Fake가 실제 구현과 어긋나면 위험합니다. 해결책은 **같은 테스트 슈트를 Fake와 실제 구현 모두에 돌리는 것**입니다(contract test). 두 구현이 같은 계약을 만족함을 CI가 보장합니다.

## Mock을 해야 할 것은 "외부"

Mock(또는 Fake)으로 대체해야 할 대상은 다음입니다.

| 대상 | 이유 |
|------|------|
| 외부 HTTP API | 느림, 불안정, 비용, 결제·전송 사이드이펙트 |
| 데이터베이스 (단위 테스트에서) | 느림 — 통합 테스트에선 실제 DB를 쓴다 |
| 파일 시스템 | 플레이키, 환경 의존 |
| 시간 (`now()`) | 비결정성 |
| 랜덤 | 비결정성 |
| 메시지 큐 | 인프라 의존 |
| 이메일·푸시 발송 | 부수 효과 |

### 반대로 Mock하지 말아야 할 것

- **내가 만든 도메인 객체** — 진짜를 그대로 쓰세요.
- **값 객체(Value Object)** — Mock할 가치가 없습니다.
- **프레임워크의 표준 컬렉션** — List, Map 등.

!!! danger "Don't mock what you don't own"
    Martin Fowler의 오래된 원칙입니다. **내가 제어하지 않는 외부 라이브러리의 내부 인터페이스를 직접 mock하지 마라.** 외부 라이브러리가 업데이트되면 mock이 현실과 어긋납니다. 대신 **내 코드에 얇은 래퍼**를 두고, 그 래퍼 인터페이스를 mock하세요.

## 시간 의존성 제거 — Clock 주입

가장 자주 발생하는 비결정성 원인입니다. `DateTime.now()`를 직접 호출하는 코드는 테스트하기 힘듭니다.

### 나쁜 예

```text
# 테스트 불가능
isExpired(subscription):
    return subscription.endDate < DateTime.now()
```

### 좋은 예 — Clock 주입

```text
class Clock:
    now() → Timestamp

class SystemClock implements Clock:
    now(): return DateTime.now()

class FixedClock implements Clock:
    constructor(time): self.time = time
    now(): return self.time

# 프로덕션 코드
isExpired(subscription, clock):
    return subscription.endDate < clock.now()

# 테스트
clock = FixedClock("2024-03-15T00:00:00Z")
sub = makeSubscription(endDate="2024-03-14T23:59:59Z")
assert isExpired(sub, clock) == true
```

!!! tip "랜덤도 똑같이"
    `Random`도 인터페이스로 주입하세요. 테스트에서는 **시드가 고정된 Fake Random** 또는 아예 결정적 순서로 값을 돌려주는 스텁을 씁니다.

## Mock 남용 안티패턴

### 안티패턴 1 — 모든 것을 mock한다 (Mockery)

```text
# 안티패턴
mockA = mock(A)
mockB = mock(B)
mockC = mock(C)
mockD = mock(D)
when(mockA.foo()).thenReturn(mockB)
when(mockB.bar()).thenReturn(mockC)
when(mockC.baz()).thenReturn("hello")

result = service.doSomething()
assert result == "expected"
```

이런 테스트는 **실제로 무엇을 검증하는지 사람이 읽어도 알 수 없습니다.** 프로덕션 코드가 깨져도 mock이 맞춰주면 통과하고, 거꾸로 프로덕션 코드가 맞아도 mock 설정이 틀리면 실패합니다. 테스트와 현실이 완전히 분리됩니다.

### 안티패턴 2 — 상호작용 검증 과다

```text
verify(mock).methodA()
verify(mock).methodB()
verify(mock, times(3)).methodC(...)
verify(mock, atLeastOnce()).methodD(...)
# ... 15개의 verify ...
```

내부 호출 시퀀스를 15개씩 검증하는 테스트는 **리팩터링 불가능 상태**를 만듭니다. 관찰 가능한 결과(반환값, 저장된 상태, 발행된 이벤트)만 검증하세요.

### 안티패턴 3 — Partial mock / spy 남발

같은 객체의 일부 메서드만 mock하고 나머지는 실제를 쓰는 패턴. 대부분 **설계가 이상하다는 신호**입니다. 그 객체가 책임이 많아서 일부만 대체하고 싶은 것이므로, 책임을 분리하는 것이 올바른 해법입니다.

### 안티패턴 4 — 같은 mock을 여러 테스트에서 재사용

```text
# 클래스 필드에 mock을 두고 모든 테스트가 공유
class ServiceTest:
    mockRepo = mock(Repo)   # 공유됨

    test "a": ...
    test "b": ...
    test "c": ...
```

한 테스트가 mock 상태를 남기면 다음 테스트에 영향을 줍니다. **매 테스트마다 새로 생성**하세요.

## 테스트 더블이 놓이는 자리

아키텍처에서 테스트 더블은 **"경계(boundary)"** 에 놓입니다. 도메인 내부를 mock하지 말고, 외부 시스템과의 경계에 있는 어댑터를 대체합니다.

```mermaid
graph LR
    T[Test] --> D[Domain Logic<br/>실제]
    D --> P[Port / Interface]
    P --> A[Adapter]

    T -.Fake/Stub.-> P
    A --> EXT[External<br/>DB, HTTP, Queue]

    style D fill:#ccffcc
    style P fill:#fff2cc
    style EXT fill:#ffcccc
```

- **도메인 로직은 진짜로 실행**한다.
- **포트(인터페이스)** 만 테스트 더블로 바꿔 끼운다.
- 외부 시스템은 테스트에 포함시키지 않는다(통합 테스트 몫).

## 구현 세부 의존이 왜 위험한가 — 행동 기반 테스트

"구현 세부에 의존하지 말고 행동에 의존하라"는 말을 구체적으로 보면 다음과 같습니다.

### 구현 의존 (나쁨)

```text
# "내부적으로 이 함수가 이렇게 호출되는가"
verify(mockRepo).save(order)
verify(mockBus).publish(any())
verify(mockLogger).info(contains("order placed"))
```

리팩터링: `save` 대신 `insert`·`update`로 분리하거나, 로깅을 제거하면 → 테스트 깨짐.

### 행동 의존 (좋음)

```text
# "바깥에서 관찰할 때 이렇게 보이는가"
service.place(order)

assert fakeRepo.findById(order.id) != null     # 주문이 실제로 저장됨
assert fakeBus.publishedEvents().any(e => e is OrderPlaced)  # 이벤트가 발생함
```

리팩터링: 내부 저장 방식·로깅 형식이 바뀌어도 → 테스트는 그대로.

!!! abstract "테스트는 리팩터링을 막아선 안 된다"
    "리팩터링 때마다 테스트를 덩달아 고친다"면, 그 테스트는 구현에 너무 달라붙어 있다는 신호입니다. 행동 기반으로 다시 쓰세요.

## 자주 하는 실수

!!! warning "실수 1 — mock의 기본 설정에 의존"
    기본 반환값(null, 0, 빈 리스트)에 의존한 테스트는 **의도를 명시적으로 표현하지 않습니다.** 어떤 반환값이 테스트에 중요한지 명시적으로 적어 두세요.

!!! warning "실수 2 — Mock 라이브러리의 `any()` 남발"
    `verify(mock).foo(any(), any(), any())`는 "파라미터는 뭐든 상관없다"를 의미합니다. 진짜로 상관없는 경우는 거의 없습니다. 적절한 matcher를 쓰세요.

!!! warning "실수 3 — Fake 구현과 실제 구현의 drift"
    Fake가 실제와 어긋나면 "테스트는 통과하는데 프로덕션에선 터지는" 상태가 됩니다. Fake에도 **계약 테스트**를 걸어 실제 구현과 동일한 계약을 만족하는지 검증하세요.

!!! danger "실수 4 — 시간/랜덤을 직접 호출"
    `DateTime.now()` 하나 때문에 **금요일 밤에만 터지는 테스트**를 만드는 팀은 수도 없이 봤습니다. Clock·Random은 항상 주입 가능한 인터페이스로 두세요.

## 체크리스트

- [ ] Dummy / Stub / Spy / Mock / Fake를 구분해 설명할 수 있다.
- [ ] Fake로 대체할 수 있는 대상을 굳이 Mock으로 쓰지 않는다.
- [ ] 시간·랜덤을 직접 호출하는 코드가 없다.
- [ ] 테스트가 내부 호출 순서·횟수를 검증하고 있지 않다.
- [ ] 하나의 테스트에서 3개 이상의 mock을 설정하면 설계를 의심한다.
- [ ] 외부 라이브러리를 직접 mock하지 않고 얇은 래퍼로 감싼 뒤 mock한다.
- [ ] 테스트 더블이 도메인 내부가 아닌 **경계**에 놓여 있다.

## 더 읽을거리

- Gerard Meszaros — 『xUnit Test Patterns』 (Dummy/Stub/Spy/Mock/Fake 분류의 원전)
- Martin Fowler — "Mocks Aren't Stubs"
- Martin Fowler — "Test Double"
- Steve Freeman — 『Growing Object-Oriented Software, Guided by Tests』

---

**Previous:** [TDD와 리팩터링 ←](tdd.md) · **Next:** [8장 — 관찰성 →](../08-observability/index.md)
