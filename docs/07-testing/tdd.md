---
title: TDD와 리팩터링
description: Red → Green → Refactor, TDD가 맞는 상황과 아닌 상황, 설계 도구로서의 TDD, 리팩터링 안전망
---

# TDD와 리팩터링

TDD(Test-Driven Development)는 "테스트를 먼저 쓰는 개발"이 아니라 **"테스트로 설계를 이끄는 개발"** 입니다. 이 페이지는 TDD 사이클을 설명하고, 언제 쓰고 언제 쓰지 않아야 하는지, 어떻게 리팩터링 안전망으로 활용하는지 다룹니다.

## 왜 이게 중요한가

신입이 "TDD를 해봐라"는 조언을 들으면 흔히 두 가지로 받아들입니다.

1. "모든 코드에 대해 테스트를 먼저 써야 한다" → 과도해서 포기
2. "그냥 테스트를 짜는 것" → TDD의 본질을 놓침

TDD의 본질은 테스트 작성 순서가 아니라 **"원하는 행동을 먼저 서술하고, 그 서술을 만족시키는 최소 코드를 찾는다"** 는 접근법입니다. 이는 자연스럽게 **작은 인터페이스, 적은 의존성, 명확한 책임**을 가진 코드로 이끕니다.

## Red → Green → Refactor 사이클

```mermaid
stateDiagram-v2
    [*] --> Red
    Red --> Green: 최소 코드로 통과
    Green --> Refactor: 중복·냄새 제거
    Refactor --> Red: 다음 테스트
    Red --> [*]: 완료

    note right of Red: 실패하는 테스트를 쓴다
    note right of Green: 통과하는 최소 코드
    note right of Refactor: 행동 유지, 구조 개선
```

### 1. Red — 실패하는 테스트를 쓴다

아직 구현되지 않은 행동을 서술합니다. 테스트는 **컴파일 에러 또는 실패**해야 합니다.

```text
test "should apply 10% discount when coupon is WELCOME10":
    result = calculateDiscount(price: 1000, coupon: "WELCOME10")
    assert result == 900
```

이 시점에 `calculateDiscount` 함수는 아예 없거나, 있어도 900을 반환하지 않습니다.

!!! warning "Red 없이 Green에서 시작하지 말 것"
    "아직 구현이 없어서 테스트가 실행 안 되잖아"라고 스킵하면 **테스트 자체가 잘못 쓰여 있어도** 모르고 지나갑니다. 실패하는 모습을 **눈으로 확인**하는 것이 Red 단계의 핵심입니다. 항상 기대한 이유로 실패하는지 확인하세요.

### 2. Green — 통과시키는 최소 코드

테스트를 통과시키기 위한 **가장 단순한 구현**을 씁니다. 이 단계에서는 "우아함"을 목표로 하지 않습니다.

```text
calculateDiscount(price, coupon):
    if coupon == "WELCOME10":
        return price * 0.9
    return price
```

"`WELCOME10`만 하드코딩했는데요?"라고 의심될 수 있지만, 그게 맞습니다. **현재 테스트를 통과시킨 것 외의 로직을 미리 쓰지 않습니다.** 다음 테스트가 그 로직을 요구할 때 추가합니다.

### 3. Refactor — 행동을 유지하며 구조를 개선

녹색 상태(모든 테스트 통과)를 유지하면서 중복·냄새를 제거합니다. 리팩터링 중에는 **새로운 행동을 추가하지 않습니다**.

```text
DISCOUNTS = {
    "WELCOME10": 0.10,
    "SUMMER20":  0.20,
}

calculateDiscount(price, coupon):
    rate = DISCOUNTS.get(coupon, 0)
    return price * (1 - rate)
```

### 다음 Red로 순환

새 요구(다른 쿠폰, 만료 쿠폰, 최소 구매 금액 등)를 테스트로 서술하며 다시 Red부터.

## TDD는 설계 도구다

TDD의 가장 큰 효용은 **인터페이스를 먼저 쓰게 한다**는 점입니다. 테스트를 쓰는 시점은 곧 "이 기능을 어떻게 **호출**하고 싶은가"를 결정하는 시점입니다.

### 예 — API 서명이 자연스러워진다

테스트를 먼저 쓰면 사용자 입장에서 편한 서명이 나옵니다.

```text
# 쓰기 편한 형태
discount = calculateDiscount(price: 1000, coupon: "WELCOME10")

# ↑ 이렇게 쓰고 싶다는 테스트가 설계를 이끈다
```

구현을 먼저 쓰면 내부 편의에 따른 서명이 나옵니다.

```text
# 구현 편의 — 파라미터 순서가 호출자에게 직관적이지 않음
discount = DiscountEngine.instance().apply(coupon, price, currentUser, db)
```

이런 서명은 테스트를 쓸 때 "왜 `currentUser`·`db`를 여기서 넘겨야 하지?"라는 의문으로 드러나고, 리팩터링의 출발점이 됩니다.

!!! abstract "TDD를 잘 돌리면 의존성이 드러난다"
    한 함수를 테스트할 때 **어떤 의존성을 주입해야 하는지**가 명확해지고, 그 의존성이 너무 많다면 함수의 책임이 과대하다는 신호입니다. TDD는 단위가 작아지는 방향으로 압력을 가합니다.

## 언제 TDD가 맞는가 — 언제 아닌가

TDD가 만능은 아닙니다. 모든 상황에 동일하게 적용하면 오히려 생산성을 떨어뜨립니다.

| 상황 | TDD 적합도 | 이유 |
|------|------------|------|
| 도메인 로직 (할인, 금리, 상태 전이) | 높음 | 요구가 명확, 순수 로직 |
| 알고리즘 구현 | 높음 | 입출력 명세가 분명 |
| 버그 수정 | 높음 | 재현 테스트를 먼저 쓴 뒤 고친다 |
| 탐색적 프로토타입 | 낮음 | 요구 자체가 불확실, 나중에 버릴 코드 |
| UI 레이아웃·시각적 조정 | 낮음 | 자동 테스트로 "예쁨"을 검증 어려움 |
| 프레임워크 boilerplate | 낮음 | 로직 없는 설정 코드 |
| 외부 시스템 탐색 (API spike) | 낮음 | 먼저 실물을 만져봐야 함 |

### 신입에게 권하는 적용 범위

- **도메인 로직**은 TDD로 써라. 인터페이스 설계 훈련과 안전망 효과가 크다.
- **컨트롤러·DI 설정·DTO 매핑**은 TDD로 쓰지 마라. 이런 코드는 통합 테스트에서 간접 검증된다.
- **버그 수정은 항상 재현 테스트 먼저**. 이게 가장 쉬운 TDD 적용 시점이다.

!!! tip "Spike → Stabilize"
    탐색이 필요할 때는 먼저 **스파이크(Spike)** 로 한두 시간 실험 코드를 짠 뒤, 감이 잡히면 **버리고 TDD로 다시 작성**하는 것도 좋은 전략입니다. 스파이크 코드를 그대로 프로덕션에 올리지 마세요.

## 리팩터링 안전망으로서의 테스트

리팩터링의 정의: **외부 행동을 바꾸지 않고 내부 구조를 개선한다.**

이 정의가 성립하려면 "외부 행동"이 무엇인지 **테스트로 고정**되어 있어야 합니다. 테스트 없이 하는 변경은 리팩터링이 아니라 "기도하는 재작성"입니다.

### 리팩터링 전 체크

- [ ] 변경 대상 모듈의 **공개 API에 대한 테스트**가 있는가?
- [ ] 그 테스트가 현재 녹색인가?
- [ ] 커버리지가 부족하다면 **먼저 characterization test**로 현재 행동을 고정시키는가?

### Characterization Test — 레거시를 건드리기 전에

테스트가 없는 레거시 코드를 리팩터링하려면, 먼저 **현재 동작을 그대로 기록하는 테스트**를 작성합니다.

```text
# 현재 함수가 뭘 하는지 모른다. 일단 입력을 넣어 출력을 기록
test "captures current behavior for input (10, 'A')":
    result = legacyFunction(10, "A")
    assert result == <현재 실제 반환값>  # 일단 찍어본 값
```

이 테스트가 잡아주는 것은 **"이전과 같은가"** 입니다. 이후 리팩터링 과정에서 행동이 바뀌면 알아챌 수 있습니다. Michael Feathers의 『Working Effectively with Legacy Code』가 이 주제의 고전입니다.

## TDD의 전형적 안티패턴

### 안티패턴 1 — 테스트를 구현에 맞추기

실패하는 테스트가 나왔는데 "내 구현이 맞는 것 같으니 테스트를 수정하자"는 유혹. **테스트의 의도가 먼저**입니다. 구현이 테스트를 만족시키도록 바꿔야 합니다.

예외는 단 하나: **테스트 자체가 요구사항을 잘못 해석했다는 것이 리뷰에서 드러난** 경우. 이 경우 테스트 수정의 **정당화**가 먼저 있어야 합니다.

### 안티패턴 2 — Mock을 먼저 쓴다

```text
# 안티패턴
test "should ...":
    mockRepo = mock(Repo)
    mockRepo.findById.returns(fakeUser)
    mockEmail = mock(EmailService)
    # ... 10줄의 mock 설정 ...
    service.doSomething(id)
    assert mockEmail.send.calledWith(...)
```

이런 테스트는 **실제 행동이 맞는지는 검증하지 못하고**, "구현이 이 순서로 호출되는가"만 검증합니다. TDD로 이끌리는 설계는 mock이 적고 fake가 많은 쪽이어야 합니다(→ [테스트 더블](test-doubles.md)).

### 안티패턴 3 — 너무 큰 단계

한 번의 Red에서 100줄짜리 기능을 테스트하면 Green으로 가는 과정에서 길을 잃습니다. **한 번에 한 가지 행동**만 추가하세요. 테스트 이름 하나가 너무 많은 것을 약속하면 쪼갤 신호입니다.

### 안티패턴 4 — Refactor를 건너뛴다

Green에서 다음 Red로 바로 넘어가면 중복과 냄새가 쌓입니다. 매 사이클마다 **짧게라도** 리팩터링 시간을 두세요.

!!! warning "TDD가 느리게 느껴지는 이유"
    단기적으로는 코드 양이 더 늘어납니다. 그러나 리팩터링 가능성과 회귀 방지 효과까지 고려하면 **중기적으로는 더 빠릅니다.** 신입 시기에는 TDD를 "기술 훈련"으로 여기고, 도메인 로직에 한정해서라도 몸에 익혀두길 권합니다.

## 실무 적용 예 — 버그 수정 플로우

버그가 접수되었습니다. "사용자 `X`가 쿠폰 `Y`를 쓰면 할인이 음수로 나온다."

### Step 1. 재현 테스트부터 쓴다 (Red)

```text
test "should never return negative discount":
    result = calculateDiscount(price: 100, coupon: "Y")
    assert result >= 0
```

이 테스트는 현재 실패합니다. **버그가 있다는 것을 코드로 증명**한 상태입니다.

### Step 2. 최소 수정 (Green)

```text
calculateDiscount(price, coupon):
    rate = DISCOUNTS.get(coupon, 0)
    discounted = price * (1 - rate)
    return max(discounted, 0)   # ← 추가
```

### Step 3. 리팩터링

중복이나 이름 정리.

### Step 4. 회귀 테스트로 남긴다

이 테스트는 PR에 포함되어 영구 보존됩니다. **같은 버그가 두 번 발생하지 않게 하는 장치**입니다.

## 자주 하는 실수

!!! warning "실수 1 — 실패를 확인하지 않고 Green으로 간다"
    테스트를 쓴 직후 바로 구현을 쓰면, **테스트가 의도한 이유로 실패하는지** 알 수 없습니다. 잘못 쓴 테스트는 항상 통과할 수도 있습니다. 반드시 Red를 눈으로 확인하세요.

!!! warning "실수 2 — 한 Red에 너무 많은 행동"
    하나의 테스트에서 "사용자 생성 + 이메일 발송 + 로깅 + 메트릭"을 모두 검증하려 하면 Green에 도달하기 어렵습니다. 쪼개세요.

!!! warning "실수 3 — 리팩터링 중 새로운 테스트 추가"
    리팩터링 단계에서 새 테스트를 추가하면 "행동을 바꾼 것"이 됩니다. 그건 새 사이클의 Red로 분리하세요.

!!! danger "실수 4 — TDD를 종교처럼 강요한다"
    TDD가 맞지 않는 영역(탐색적 프로토타입, UI 레이아웃)에도 강요하면 팀의 생산성이 떨어지고 반감이 생깁니다. **적용 범위에 대한 판단**이 중요합니다.

## 체크리스트

- [ ] Red → Green → Refactor 사이클을 말로 설명할 수 있다.
- [ ] 도메인 로직에 대해 한 번이라도 TDD로 구현해본 적이 있다.
- [ ] 버그 수정 시 **재현 테스트를 먼저** 쓴다.
- [ ] 리팩터링 전에 해당 모듈의 테스트 커버리지를 확인한다.
- [ ] Refactor 단계에서 새로운 행동을 추가하지 않는다.
- [ ] TDD가 맞지 않는 영역(boilerplate, UI)을 구분할 수 있다.

## 더 읽을거리

- Kent Beck — 『Test Driven Development: By Example』
- Martin Fowler — 『Refactoring』 2판
- Michael Feathers — 『Working Effectively with Legacy Code』
- Sandi Metz — "The Magic Tricks of Testing"

---

**Next:** [테스트 더블과 안티패턴 →](test-doubles.md)
