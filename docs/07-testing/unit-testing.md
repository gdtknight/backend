---
title: 단위 테스트
description: AAA 패턴, FIRST 원칙, 테스트 네이밍, 팩토리 패턴, 프라이빗 메서드를 직접 테스트하지 않는 이유
---

# 단위 테스트

단위 테스트는 **하나의 단위(함수·클래스)가 외부 의존 없이 주어진 입력에 대해 예측 가능한 출력을 내는지** 검증합니다. 이 페이지는 단위 테스트의 작성 규율을 다룹니다. 문법이 아니라 규율입니다.

## 왜 이게 중요한가

단위 테스트가 잘 쓰여 있으면 세 가지가 동시에 따라옵니다.

1. **회귀 방지 안전망** — 이후 누가 고쳐도 의도된 행동이 깨지면 즉시 알림.
2. **살아 있는 문서** — 코드의 의도를 읽는 사람이 **테스트 이름**만 훑어도 파악 가능.
3. **설계 피드백** — 테스트하기 어려운 코드는 거의 항상 설계 결함.

반대로 잘못 쓰인 단위 테스트는 **리팩터링을 막는 시멘트**가 됩니다. 구현 세부에 달라붙어 있으면, 내부를 바꿀 때마다 테스트를 덩달아 바꿔야 해서 결국 "테스트가 있으니 못 고친다"는 말이 나옵니다.

## AAA 패턴 — Arrange / Act / Assert

모든 단위 테스트는 세 구역으로 명확히 나뉩니다.

```text
// Arrange — 입력과 상태를 준비
user = makeUser(email="a@b.com", status=ACTIVE)
repo = FakeUserRepo([user])
service = UserService(repo)

// Act — 검증 대상 행동을 한 번 수행
result = service.deactivate(user.id)

// Assert — 결과와 상태를 확인
assert result.status == DEACTIVATED
assert repo.findById(user.id).status == DEACTIVATED
```

세 구역 사이에 **빈 줄 한 줄**로 시각적 분리를 두세요. 한 테스트 안에서 Act가 여러 번 나오면 그것은 "여러 개의 테스트를 묶어 쓴 것"입니다. 분리하세요.

!!! tip "Given-When-Then도 같은 것"
    BDD 스타일의 Given-When-Then은 AAA와 거의 동일합니다. 용어만 다릅니다. 팀 컨벤션에 맞춰 하나만 쓰세요.

## FIRST 원칙

단위 테스트가 지켜야 할 다섯 가지 속성입니다.

| 원칙 | 의미 | 위반 시 증상 |
|------|------|--------------|
| **F**ast | 개별 테스트는 밀리초 수준 | 개발자가 테스트를 안 돌림 |
| **I**ndependent | 테스트 간 순서·상태 공유 없음 | 랜덤 실패, 재현 불가 |
| **R**epeatable | 환경과 무관하게 같은 결과 | "내 머신에선 되는데" |
| **S**elf-validating | 성공/실패를 자동 판정 (로그 읽기 X) | 수동 확인 비용 |
| **T**imely | 프로덕션 코드와 같은 시기에 작성 | 영원히 안 쓰게 됨 |

### Independent가 가장 자주 깨진다

전역 상태, 공유 DB, 싱글턴, 정적 변수 — 이런 것들이 테스트 간 격리를 깨뜨립니다. 증상은 늘 같습니다. "혼자 돌리면 통과하는데 전체 실행하면 실패", "순서를 바꾸면 실패". 이런 증상이 보이면 **공유된 mutable 상태**를 찾아내 각 테스트마다 새로 만들도록 고치세요.

## 테스트 네이밍

테스트 이름은 **테스트 실패 메시지에 그대로 뜨는 문서**입니다. 다음 형식을 권장합니다.

```text
should <expected behavior> when <condition>
```

### 나쁜 예 → 좋은 예

| 나쁜 예 | 좋은 예 |
|--------|---------|
| `testDeactivate` | `should mark user as deactivated when user is active` |
| `test1` | `should return empty list when no orders match filter` |
| `userServiceTest` | `should throw NotFoundError when user id does not exist` |
| `happyPath` | `should send welcome email when signup succeeds` |

!!! warning "테스트 이름에 함수명을 넣지 마세요"
    `testCalculateDiscount_case1` 같은 이름은 **구현을 바꾸면 이름도 바꿔야** 합니다. 행동(behavior)을 서술하세요. 구현이 바뀌어도 행동 이름은 유지됩니다.

## 한 테스트 = 하나의 행동

"한 테스트 = 한 assertion"이 아닙니다. **한 테스트 = 한 행동**입니다. 같은 행동을 여러 각도에서 검증하는 assertion은 여러 개 있어도 괜찮습니다.

### 올바른 예 (여러 assertion, 같은 행동)

```text
# 행동: 사용자 생성 성공
result = service.createUser(name="Alice", email="a@b.com")

assert result.id != null
assert result.name == "Alice"
assert result.email == "a@b.com"
assert result.createdAt is not null
```

### 잘못된 예 (한 테스트에 여러 행동)

```text
# 행동이 뒤섞여 있음: 생성 + 삭제 + 검색
result = service.createUser(...)
assert result.id != null

service.deleteUser(result.id)
assert service.findUser(result.id) == null

# ← 세 개의 별도 테스트로 분리해야 함
```

## 순수 함수가 테스트하기 쉬운 이유 — 설계 피드백

**순수 함수**(pure function)는 같은 입력에 대해 같은 출력을 내고, 외부 상태를 바꾸지 않습니다.

```text
# 순수 — 테스트 쉬움
calculateDiscount(price, couponType) → discountedPrice

# 불순 — 테스트 어려움
applyDiscount(orderId)
    order = db.findOrder(orderId)              # 외부 상태 읽기
    order.price = computeDiscount(order.price)
    db.save(order)                              # 외부 상태 쓰기
    emailService.send(order.userEmail, ...)     # 부수 효과
    return order
```

아래 형태는 테스트하기 위해 DB mock, email mock, 시간 고정이 모두 필요합니다. 위 형태는 입력 두 개와 기대 출력만 쓰면 끝입니다.

!!! abstract "테스트를 쓰기 어려우면 설계를 의심하라"
    단일 함수를 테스트하기 위해 mock을 4개 이상 만들어야 한다면, 그 함수는 **너무 많은 책임**을 지고 있습니다. 순수 로직과 부수 효과를 분리하고, 부수 효과는 경계(어댑터·리포지토리)로 밀어내세요. 이를 **functional core, imperative shell** 패턴이라고 부릅니다.

## 테스트 데이터 팩토리

테스트마다 객체를 매번 손으로 만들면 필드가 추가될 때마다 수십 군데를 고쳐야 합니다. 팩토리 함수를 두세요.

```text
# 공용 팩토리
makeUser(overrides = {}) =
    defaults = {
        id: "usr_001",
        name: "Alice",
        email: "alice@example.com",
        status: ACTIVE,
        createdAt: fixedTime("2024-01-01T00:00:00Z"),
    }
    return User({...defaults, ...overrides})

# 각 테스트는 관심 있는 필드만 덮어씀
user = makeUser(status: SUSPENDED)
```

### 팩토리 규칙

- **고정 시드 사용** — `Random()`, `DateTime.now()`, `Math.random()` 금지. 재현 불가능.
- **현실적 기본값** — 이메일은 실제 형식, 금액은 양수 등. 잘못된 기본값은 감춰진 버그를 만든다.
- **표현력 있는 이름** — `makeActiveAdminUser()`, `makeExpiredSubscription()` 등 **테스트 의도가 팩토리 이름에 드러나도록**.

!!! danger "Random/Now를 테스트에 쓰지 마라"
    `userId = randomString()`, `createdAt = DateTime.now()` 같은 코드는 **플레이키 테스트의 씨앗**입니다. 특정 날짜·시간 의존 버그가 있을 때 "금요일에만 실패"처럼 재현 불가능한 상황이 됩니다. 시간이 필요하면 `Clock` 인터페이스를 주입해서 고정하세요 (→ [테스트 더블](test-doubles.md)).

## 프라이빗 메서드를 직접 테스트하지 않는다

"프라이빗 메서드는 어떻게 테스트하나요?"는 신입의 단골 질문이고, 대답은 항상 같습니다. **테스트하지 마세요.** 프라이빗 메서드는 공개 API를 통해 간접적으로 검증되어야 합니다.

이유는 두 가지입니다.

1. **프라이빗은 구현 세부입니다.** 리팩터링 시 언제든지 바뀌거나 사라질 수 있습니다. 직접 테스트하면 리팩터링을 막습니다.
2. **프라이빗이 너무 복잡해서 따로 테스트해야 한다면, 그것은 별도 클래스로 분리하라는 신호입니다.** 분리하면 그 새 클래스의 공개 API를 테스트하게 됩니다.

!!! warning "reflection으로 프라이빗 접근은 테스트 냄새"
    언어가 제공하는 reflection 기능으로 private 필드/메서드에 접근해서 테스트하는 것은 설계가 잘못되었다는 신호입니다. 테스트용 accessor를 추가하는 것도 대안이 아닙니다. 분리하세요.

## 잘못된 예 → 올바른 예

### 예 1 — 구현에 달라붙은 테스트

```text
# 잘못됨: 내부 호출 순서·횟수를 검증
test "should call repo.save then publish event":
    spyRepo = spy(Repo)
    spyBus = spy(EventBus)
    service = OrderService(spyRepo, spyBus)

    service.place(order)

    assert spyRepo.save.calledOnce           # ← 구현 세부
    assert spyBus.publish.calledOnce         # ← 구현 세부
    assert spyRepo.save.calledBefore(spyBus.publish)  # ← 순서까지 고정
```

내부 구현을 조금만 바꿔도(예: 저장 전에 검증 단계 추가) 테스트가 깨집니다.

```text
# 올바름: 관찰 가능한 상태·출력을 검증
test "should persist order and emit OrderPlaced event":
    fakeRepo = FakeRepo()
    fakeBus = FakeEventBus()
    service = OrderService(fakeRepo, fakeBus)

    service.place(order)

    assert fakeRepo.findById(order.id) != null     # 저장되었는가
    assert fakeBus.published.contains(OrderPlaced(order.id))  # 이벤트가 발행되었는가
```

Fake를 쓰면 행동을 직접 관찰하고, 순서·횟수라는 구현 세부에 의존하지 않습니다.

### 예 2 — 너무 많은 mock

```text
# 잘못됨: mock이 많아 실제 행동이 뭔지 알 수 없음
mockRepo = mock(Repo)
mockCache = mock(Cache)
mockClock = mock(Clock)
mockLogger = mock(Logger)
mockMetrics = mock(Metrics)

mockRepo.findById.returns(user)
mockCache.get.returns(null)
mockClock.now.returns(fixedTime)
# ... mock 설정 20줄 ...

result = service.doSomething(id)
assert result.isValid   # ← 진짜 로직이 맞는지 보이지 않음
```

mock이 많다는 것은 서비스가 너무 많은 일을 한다는 신호입니다. 책임을 나누고, **도메인 로직을 순수 함수로 뽑아서** mock 없이 테스트하세요.

## 자주 하는 실수

!!! warning "실수 1 — 한 테스트에 Act가 여러 번"
    `service.create(); service.update(); service.delete()`를 한 테스트에서 하면 어느 단계에서 실패했는지 assertion 이름만으로는 불분명합니다. 분리하세요.

!!! warning "실수 2 — 테스트 간 상태 공유"
    클래스 필드에 `testUser`를 두고 모든 테스트가 공유하면, 한 테스트가 그 필드를 변경했을 때 뒤 테스트가 깨집니다. setUp / 팩토리로 **매번 새로 생성**하세요.

!!! warning "실수 3 — assertion 메시지 없는 boolean assert"
    `assert result` 하나만 있으면 실패했을 때 "false였다"만 알 수 있습니다. 기대값·실제값을 모두 드러내는 assertion을 쓰세요: `assertEquals(expected, actual)`.

!!! danger "실수 4 — 테스트가 실패해도 누구도 놀라지 않는다"
    팀이 "어차피 가끔 깨지는 테스트야"라고 말하는 순간 테스트 스위트의 신뢰도는 0이 됩니다. 플레이키 테스트는 **그 주 안에 고치거나 삭제**하세요. 중간은 없습니다.

## 체크리스트

- [ ] AAA 구조를 빈 줄로 분리해 쓴다.
- [ ] 테스트 이름이 "should ~ when ~" 형태다.
- [ ] 한 테스트 안에서 Act가 한 번만 일어난다.
- [ ] 시간·랜덤을 직접 호출하지 않고 주입받는다.
- [ ] 팩토리 함수로 테스트 데이터를 만든다.
- [ ] 프라이빗 메서드를 직접 테스트하지 않는다.
- [ ] mock이 3개를 넘어가면 설계를 의심한다.

## 더 읽을거리

- Robert C. Martin — 『Clean Code』 Chapter 9 (Unit Tests)
- Gary Bernhardt — "Boundaries" (functional core / imperative shell)
- Kent Beck — 『Test Driven Development: By Example』
- 『xUnit Test Patterns』 — Gerard Meszaros

---

**Next:** [통합·E2E 테스트 →](integration-testing.md)
