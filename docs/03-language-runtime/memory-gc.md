---
title: 메모리와 GC
description: 스택/힙, 참조 카운팅과 트레이싱 GC, 그리고 GC pause가 p99에 주는 영향
---

# 메모리와 GC

현대 언어 대부분은 메모리 관리를 런타임이 대신합니다. 이 편리함의 이면에는 **"내가 통제하지 못하는 200ms pause"** 가 있습니다. 이 페이지는 GC가 왜, 언제, 얼마나 멈추는지, 그리고 그것이 API 레이턴시에 어떻게 번지는지를 설명합니다.

## 왜 이게 중요한가

신입 시기에 메모리 문제는 보이지 않습니다. 테스트 환경에서는 메모리가 넉넉하고 실행 시간도 짧습니다. 하지만 프로덕션은 다릅니다.

- 서비스는 **며칠/몇 주 연속**으로 돕니다. 아주 작은 누수도 누적됩니다.
- 트래픽이 몰리면 **동시에 수만 개 객체**가 만들어지고 GC가 쫓아가기 버거워집니다.
- GC pause는 **모든 요청을 동시에** 느리게 만듭니다. p99가 특정 주기로 튀는 형태로 드러납니다.

## 스택 vs 힙

메모리는 크게 두 영역입니다.

| 영역 | 무엇이 들어가나 | 수명 | 할당 비용 | 해제 방식 |
|------|-----------------|------|-----------|-----------|
| 스택 | 함수 로컬 변수, 기본 타입, 프레임 | 함수 리턴까지 | 거의 무료 | 자동(프레임 pop) |
| 힙 | 동적 객체, 크기가 큰 구조 | 명시적으로 남아있는 동안 | 상대적으로 비쌈 | GC 또는 명시 해제 |

```text
# 의사 코드
func create_user(name):
    user = new User(name)  # 힙에 할당
    local_age = 30         # 스택 프레임
    return user            # user는 여전히 도달 가능 → 힙에 남음
# 함수 끝. local_age는 자동 소멸. user는 호출자가 참조하므로 생존.
```

### 값 시맨틱 vs 참조 시맨틱

같은 코드라도 언어마다 의미가 다릅니다.

| 언어 | 기본 타입 | 객체 |
|------|-----------|------|
| Java/Kotlin | 값 | 참조 |
| Python | 모두 참조 | 모두 참조 |
| Go | 값 (기본), 슬라이스/맵은 참조 내포 | 값 or 포인터 |
| JavaScript | 값 | 참조 |
| Rust | 값 (소유권 이동) | 명시 `&`로 참조 |

!!! warning "참조 전달의 함정"
    리스트를 함수에 넘기고 안에서 수정하면 호출자 쪽도 바뀝니다. 의도치 않은 공유 상태의 출발점입니다. 방어적 복사를 하거나, 불변 자료구조를 쓰세요.

## GC의 두 계열

### 참조 카운팅 (Reference Counting)

각 객체가 "몇 군데서 참조되는가"를 세고, 0이 되면 즉시 해제합니다.

- **장점**: 즉시성, 예측 가능한 해제, pause 없음
- **단점**: 순환 참조 해결 불가(추가 수집기 필요), 카운트 증감 자체가 비용
- **대표**: CPython, Swift, Objective-C

```text
# 의사 코드 (CPython)
a = Node()    # refcount(a) = 1
b = a         # refcount(a) = 2
b = None      # refcount(a) = 1
a = None      # refcount(a) = 0 → 해제
```

!!! danger "순환 참조 누수"
    A → B, B → A 가 서로 참조하면 외부 참조가 사라져도 카운트가 0이 되지 않습니다. CPython은 별도 순환 GC로 주기적으로 청소하지만, **closure/callback이 얽힌 구조에서 흔히 발생**합니다.

### 트레이싱 GC (Tracing GC)

"루트(전역, 스택, 레지스터)에서 도달 가능한 객체"만 살려두고 나머지를 쓸어냅니다.

- **장점**: 순환 참조 OK, 할당 자체는 저렴
- **단점**: 수집 시 **pause**, 힙 전체 스캔 비용
- **대표**: JVM, Go, .NET, V8, Ruby MRI 2.1+

## 제너레이셔널 가설과 Young/Old

트레이싱 GC가 고도화한 관찰:

!!! abstract "제너레이셔널 가설"
    **대부분의 객체는 오래 살아남지 못한다.** 수명이 짧거나(요청 단위 임시객체) 매우 길거나(전역 캐시), 중간은 드뭅니다.

이 관찰에 기반해 힙을 세대로 나눕니다.

| 세대 | 특징 | 수집 빈도 | 수집 비용 |
|------|------|-----------|-----------|
| Young (Eden + Survivor) | 새로 할당된 객체 | 자주 (수 초마다) | 짧음 (수 ms) |
| Old (Tenured) | Young에서 여러 번 살아남은 객체 | 드묾 (수 분~시간) | 김 (수백 ms) |

```mermaid
flowchart LR
    Alloc[새 객체 할당] --> Eden
    Eden -->|Minor GC 생존| S0[Survivor]
    S0 -->|계속 생존| S1[Survivor]
    S1 -->|임계 초과| Old[Old Gen]
    Old -->|Major / Full GC| Sweep[회수]
```

### Stop-the-world

대부분의 GC 단계는 **모든 애플리케이션 스레드를 일시 정지**시킵니다(STW). Young GC는 보통 ~10ms, Old/Full GC는 **수백 ms ~ 수 s**까지 늘어날 수 있습니다.

!!! danger "GC pause가 p99에 직접 꽂힙니다"
    요청 100ms SLO인데 Full GC가 500ms 발생하면, 그 순간 **진행 중인 모든 요청이 500ms 이상** 걸립니다. 초당 1000 RPS × 0.5s = 500개 요청이 동시 지연.

현대 GC는 STW 시간을 줄이기 위해 동시 수집(concurrent), 증분 수집(incremental), 리전 단위 수집을 합니다.

| GC | 성격 | 권장 힙 크기 | 지연 목표 |
|----|------|---------------|-----------|
| JVM Parallel | 처리량 우선 | ~수 GB | pause 허용 |
| JVM G1 | 균형 | ~4-32 GB | ~200ms |
| JVM ZGC / Shenandoah | 저지연 | ~TB | <10ms |
| Go GC | 저지연 동시 | 다양 | <1ms 대부분 |
| V8 (Node.js) | 세대별 | ~1-4 GB | ~10-50ms |

## GC pause가 API 레이턴시에 주는 영향

```mermaid
sequenceDiagram
    participant R as Requests
    participant S as App
    participant GC as GC
    R->>S: req 1..10 (50ms 목표)
    S->>S: 처리 중
    GC->>S: STW 시작
    Note over S: 모든 스레드 멈춤 (200ms)
    GC-->>S: STW 종료
    S-->>R: 응답 (req별로 200ms 추가)
```

증상 패턴:

- **p50은 정상**인데 **p99/p99.9만 주기적으로 튐** → GC 강하게 의심
- Young GC는 보통 무해. **Full GC 빈도**가 높아지면 문제
- 인스턴스 메모리의 70% 이상이 **Old Gen**으로 차오름 → 조만간 Full GC 폭발

### 힙 사이징의 기본

- **-Xmx는 컨테이너 메모리의 50~75%** (나머지는 JVM 메타스페이스, 네이티브 메모리, OS)
- 힙을 무작정 키우면 Full GC 시간이 함께 커집니다. 4GB면 pause ~200ms, 16GB면 ~1s.
- 컨테이너 환경에서는 **JVM이 cgroup 메모리를 인식**하는지 확인(`-XX:+UseContainerSupport`)

## 메모리 누수 전형 패턴

GC가 있으니 누수가 없다? 아닙니다. **"도달 가능하지만 쓸모없는 객체"** 는 GC가 회수하지 않습니다.

### 패턴 1 — 무제한 캐시

```text
# 의사 코드
cache = {}   # 전역 해시맵
func get_user(id):
    if id in cache: return cache[id]
    user = db.fetch(id)
    cache[id] = user  # 삭제 로직이 없음
    return user
```

사용자 100만 명이 한 번씩 접속하면 100만 개 객체가 **영원히** 잡혀 있습니다. **LRU/LFU로 크기 상한**을 두거나 **TTL**을 설정하세요. 언어별 `Caffeine`(Java), `cachetools`(Python), `lru-cache`(JS) 사용.

### 패턴 2 — 이벤트 리스너 미해제

```text
# 의사 코드
emitter.on("message", bigHandler)  # 등록만 하고 off 안 함
```

프런트엔드뿐 아니라 백엔드도 동일합니다. 웹소켓, pub/sub, 파일 워처. 리스너가 **캡처한 컨텍스트 전체**가 GC되지 않습니다. 반드시 `off`/`removeListener`를 쌍으로.

### 패턴 3 — Closure가 잡은 큰 객체

```text
func createHandler(bigData):
    return func(req):
        return process(req)  # bigData는 안 쓰지만 closure가 잡고 있음
```

Closure가 변수 하나만 써도 **스코프 전체**를 붙잡는 언어가 있습니다(자바스크립트 등). 필요 없는 참조는 `null`로 끊거나 스코프를 분리하세요.

### 패턴 4 — 스레드 로컬 미정리

스레드 풀 환경에서 `ThreadLocal`에 값만 넣고 **스레드가 재사용**되면 이전 요청 데이터가 남습니다. 보안 이슈까지 될 수 있습니다. 요청 종료 시 반드시 `remove()`.

### 패턴 5 — 큰 컬렉션을 잘라 쓰기만 함

```text
# 잘못
hotItems = allItems[:10]  # 의존 관계에 따라 전체 배열을 참조 유지하는 언어 있음 (e.g. Go 슬라이스)
```

Go 슬라이스나 일부 문자열 구현은 원본 버퍼를 공유합니다. 10 GB를 읽어 10바이트만 슬라이싱하면 10 GB가 살아있을 수 있습니다. **명시적 복사**가 해법.

## 힙 덤프 — 언제 어떻게

힙 덤프는 **특정 시점의 힙 전체 스냅샷**입니다. 누수·비정상 객체 분포를 분석할 때 씁니다.

### 언제 뜨는가

- **OOM 직전/직후**: JVM `-XX:+HeapDumpOnOutOfMemoryError`로 자동.
- **주기적 메모리 증가 중**: 2~3일 간격으로 두 번 떠서 **증분 비교**.
- **특정 릴리스 이후 메모리 패턴 변화**

### 어떻게 뜨는가 (개념)

| 런타임 | 도구 | 비고 |
|--------|------|------|
| JVM | `jmap -dump:format=b,file=heap.hprof <pid>` | 운영에서 짧은 STW 발생 |
| Go | `pprof /debug/pprof/heap` | 저렴, 거의 항상 안전 |
| Node.js | Inspector → Take Heap Snapshot | 대용량은 몇 초 블로킹 |
| Python | `tracemalloc`, `objgraph` | 네이티브 힙까지는 못 봄 |

!!! warning "운영 환경 힙 덤프 주의"
    1. **크기가 큼** (힙만큼). 디스크 공간·업로드 대역 확인.
    2. **STW 발생** 가능 — 트래픽이 적은 인스턴스에서.
    3. **개인정보 포함** 가능 — 덤프 파일 접근 권한 엄격히.

### 분석 도구

- **JVM**: Eclipse MAT, VisualVM, JProfiler
- **Go**: `go tool pprof -http=:8080 heap.pb.gz`
- **Node.js**: Chrome DevTools → Memory 탭

"같은 클래스의 인스턴스가 수백만 개 + dominator tree에 대형 컬렉션" 이면 누수 거의 확정입니다.

## Off-heap / Native 메모리

힙만 메모리가 아닙니다. **잊히기 쉬운 영역**들입니다.

- **다이렉트 버퍼 / NIO**: JVM 힙 밖. OOM 원인인데 힙 덤프엔 안 보임.
- **JNI / CGO**: 네이티브 라이브러리가 쓰는 메모리.
- **컨테이너의 RSS**: `kubectl top pod`의 수치는 네이티브까지 포함.

컨테이너 OOMKilled 시 `-Xmx` 만으로는 부족합니다. **메타스페이스, 스레드 스택, 네이티브 버퍼**까지 계산에 넣으세요.

## 자주 하는 실수

!!! warning "실수 1 — "메모리 넉넉하면 해결된다""
    힙을 키우면 Full GC pause도 비례해서 커집니다. **지연이 중요한 서비스는 힙을 오히려 작게** 유지하고 Young GC 중심으로 돌립니다.

!!! warning "실수 2 — 캐시에 TTL/사이즈 제한 없음"
    `HashMap`을 캐시로 쓰는 코드가 리뷰에서 자주 나옵니다. 반드시 라이브러리(Caffeine, cachetools)를 써서 상한을 두세요.

!!! warning "실수 3 — ThreadLocal 정리 안 함"
    요청 스코프 정보를 ThreadLocal에 담고 `remove()`를 잊으면 스레드 재사용 시 데이터 오염. 미들웨어 `finally`에서 정리.

!!! warning "실수 4 — 힙 덤프를 프로덕션 피크 시간에 뜸"
    수 GB 덤프는 수 초 STW를 유발합니다. 피크 후, 또는 부하 제외한 한 인스턴스에서 뜨세요.

!!! warning "실수 5 — 네이티브 메모리 무시"
    JVM 힙 모니터만 보고 "메모리 여유있다"고 판단. 컨테이너 RSS가 한계에 닿아 OOMKilled. 네이티브/메타스페이스까지 측정.

## 체크리스트

- [ ] 스택과 힙의 차이, 함수 로컬이 어디에 사는지 설명할 수 있다
- [ ] 참조 카운팅 GC와 트레이싱 GC의 대표 언어/장단점을 안다
- [ ] Young/Old 세대 구분과 Full GC가 왜 비싼지 설명할 수 있다
- [ ] 우리 서비스의 GC 로그·메트릭을 볼 줄 안다 (`-Xlog:gc*`, runtime metrics)
- [ ] 캐시에는 반드시 크기 상한 또는 TTL을 둔다
- [ ] 힙 덤프를 뜨는 법과 주의사항을 안다
- [ ] 컨테이너 메모리 한계와 힙 크기의 관계를 계산할 수 있다

## 더 읽을거리

- 『Java Performance』 Scott Oaks — JVM GC 튜닝 정석
- Go 공식 『A Guide to the Go Garbage Collector』
- Node.js V8 블로그 — Orinoco/세대별 GC
- 『The Garbage Collection Handbook』 Jones/Hosking/Moss — 이론 전반
- Eclipse MAT 공식 튜토리얼

---

**Next:** [에러 처리 패턴 →](error-handling.md)
