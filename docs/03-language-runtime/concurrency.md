---
title: 동시성과 비동기
description: 프로세스/스레드/코루틴/이벤트 루프의 차이와 백엔드에서 마주치는 경합 패턴
---

# 동시성과 비동기

싱글 스레드 코드는 정확함을 가정하기 쉽습니다. 동시성이 들어오는 순간, **"코드가 맞는데 결과가 틀린"** 현상이 시작됩니다. 이 페이지는 백엔드가 매일 마주치는 동시성 문제를 원리 → 현상 → 대처 순으로 정리합니다.

## 왜 이게 중요한가

백엔드는 본질적으로 **동시 접속**을 처리하는 시스템입니다. 요청 100개가 1초 안에 들어오면 그 100개가 같은 row, 같은 캐시 키, 같은 외부 API를 두드립니다. 그 사이에서 벌어지는 간섭을 이해하지 못하면, **작동하는 것처럼 보이지만 가끔씩 데이터를 망가뜨리는 시스템**을 만들게 됩니다.

## 동시 실행의 네 가지 모델

| 모델 | 격리 단위 | 비용 | 통신 수단 | 전형 언어/런타임 |
|------|-----------|------|-----------|------------------|
| 프로세스 | OS 프로세스 | 생성 ~수 ms, 메모리 MB 단위 | IPC(파이프·소켓·공유 메모리) | UNIX 서버, PHP-FPM |
| 스레드 | OS 스레드 | 생성 ~수십 µs, 스택 ~1MB | 공유 메모리 + 동기화 | Java, C++, .NET |
| 코루틴/그린 스레드 | 런타임이 스케줄 | 수 KB, 수십만 개 가능 | 채널·공유 메모리 | Go goroutine, Kotlin coroutine |
| 이벤트 루프 | 단일 스레드 + 콜백/await | 거의 무료 | 콜백/Promise/await | Node.js, Python asyncio |

### 어느 모델이 무엇을 해결하는가

- **프로세스**: 격리가 강합니다. 하나가 죽어도 다른 하나에 영향이 없습니다. 대신 IPC 오버헤드가 큽니다. 컨테이너 경계, 워커 모델에서 이용됩니다.
- **스레드**: 공유 메모리로 빠르게 통신합니다. 하지만 **공유가 곧 위험**입니다. 락·아토믹·메모리 순서를 정확히 알아야 합니다.
- **코루틴**: 스레드보다 훨씬 가볍게 수십만 개를 띄웁니다. I/O 바운드에 특히 강합니다.
- **이벤트 루프**: 싱글 스레드이므로 경합이 거의 없지만, **한 번 CPU를 잡으면 전체가 멈춥니다.** CPU 바운드 작업은 별 스레드/프로세스로 빼야 합니다.

!!! note "CPU 바운드 vs I/O 바운드"
    - **I/O 바운드**: 대기 시간이 대부분. DB 쿼리, HTTP 호출, 디스크. 코루틴/이벤트 루프가 유리.
    - **CPU 바운드**: 계산이 대부분. 암호화, 이미지 처리, 직렬화. 스레드·프로세스 풀이 유리.

## 경합의 네 가지 얼굴

### Race Condition — "누가 먼저 이겼는가"

두 실행 흐름이 같은 자원을 **비원자적으로** 읽고 쓸 때 일어납니다. 가장 흔하고 가장 교묘합니다.

```text
# 의사 코드: 잔액에서 출금
balance = read(account.balance)   # 둘 다 100을 읽음
balance = balance - 50
write(account.balance, balance)   # 둘 다 50을 씀 → 한 번의 출금이 사라짐
```

두 요청이 동시에 들어왔을 때 `read → write` 사이에 다른 쪽이 끼어들면 **업데이트가 유실**됩니다. 이걸 **lost update** 라고 부르며, 은행·재고·포인트 시스템의 전형 버그입니다.

### Deadlock — 서로 기다림

A가 자원 X를 잡고 Y를 기다리고, B가 Y를 잡고 X를 기다립니다. 영원히 풀리지 않습니다.

```mermaid
sequenceDiagram
    participant A as Thread A
    participant X as Lock X
    participant Y as Lock Y
    participant B as Thread B
    A->>X: acquire
    B->>Y: acquire
    A->>Y: acquire (blocked)
    B->>X: acquire (blocked)
    Note over A,B: 둘 다 영원히 대기 — deadlock
```

예방책은 **락 획득 순서를 전역으로 고정**하는 것입니다. 항상 id 작은 쪽을 먼저 잡는 식입니다.

### Livelock — 계속 움직이지만 진전 없음

두 흐름이 서로 양보만 하다가 아무도 일을 못 합니다. 재시도 로직이 동기화되어 동시에 실패할 때 자주 발생합니다. [지터(jitter)](error-handling.md#재시도-전략)를 넣어야 하는 이유입니다.

### Starvation — 특정 흐름이 영원히 자원을 못 받음

우선순위 낮은 작업이 밀려나거나, 공정성 없는 락이 특정 스레드만 계속 잡아주지 않는 경우. **fair lock**, **FIFO 큐**로 공정성을 보장하세요.

## 동기화 프리미티브

| 프리미티브 | 용도 | 비용 | 주의 |
|-----------|------|------|------|
| Mutex (lock) | 한 번에 한 흐름만 진입 | 수십 ns ~ µs | deadlock 가능 |
| RWLock | 읽기 다수 / 쓰기 단독 | mutex보다 무거움 | 쓰기 starvation 주의 |
| Semaphore | N개까지 동시 허용 | mutex 수준 | 자원 풀 제한에 유용 |
| Atomic (CAS) | 단일 변수의 원자 연산 | 가장 저렴 | 복합 로직에는 부족 |
| Channel | 값 전달로 공유 대체 | 중간 | Go의 권장 패턴 |
| Barrier | N개 도착까지 대기 | 드묾 | 배치 동기화에 |

!!! tip "Go의 철학"
    *"메모리를 공유하여 통신하지 말고, 통신하여 메모리를 공유하라."* — 채널로 값을 주고받으면 락을 쓸 일이 줄어듭니다. 단, 채널도 잘못 쓰면 deadlock을 만듭니다.

### 코드 예시 — 카운터의 원자 증가

=== "Python"
    ```python
    # 잘못된 방식 — race condition
    counter = 0
    def inc():
        global counter
        counter += 1  # read-modify-write, 비원자

    # 올바른 방식 — Lock
    import threading
    lock = threading.Lock()
    def inc_safe():
        with lock:
            global counter
            counter += 1
    ```

=== "Go"
    ```go
    // 잘못된 방식
    var counter int64
    func Inc() { counter++ } // race

    // 올바른 방식 — atomic
    import "sync/atomic"
    func IncSafe() { atomic.AddInt64(&counter, 1) }
    ```

=== "JavaScript"
    ```javascript
    // Node.js 단일 스레드에서는 일반 변수는 race가 없지만,
    // 비동기 경계(await)에서는 순서 뒤섞임이 발생
    let counter = 0;
    async function inc() {
      const current = await readFromDB();   // await 지점
      await writeToDB(current + 1);         // 다른 요청이 사이에 낄 수 있음
    }
    ```

## 백엔드에서 마주치는 전형 시나리오

### 시나리오 1 — "더블 업데이트" (아이디 중복 생성)

회원가입에서 가장 흔한 버그입니다.

```mermaid
sequenceDiagram
    participant U1 as Request A (email=alice@x.com)
    participant U2 as Request B (email=alice@x.com)
    participant APP as App Server
    participant DB as DB
    U1->>APP: POST /users
    U2->>APP: POST /users
    APP->>DB: SELECT WHERE email=? (A)
    DB-->>APP: (empty)
    APP->>DB: SELECT WHERE email=? (B)
    DB-->>APP: (empty)
    APP->>DB: INSERT user (A)
    APP->>DB: INSERT user (B)
    Note over DB: 같은 email의 row 두 개 생성됨
```

**대처**

1. **DB 유니크 제약**을 먼저 건다. 애플리케이션 체크는 보조일 뿐입니다.
2. INSERT 실패(23505 등)를 409 Conflict로 사용자에게 변환.
3. "멱등성 키(Idempotency-Key)" 헤더를 받아 재시도에도 안전하게 만듭니다.

!!! danger "애플리케이션 레벨 락만으로는 부족합니다"
    여러 인스턴스가 떠 있으면 각 인스턴스의 락은 서로 모릅니다. **DB 제약 또는 분산 락**이 필요합니다.

### 시나리오 2 — "캐시 스탬피드"

인기 캐시 키의 TTL이 만료된 순간, **동시에 들어온 요청 전부가 DB로 몰리는** 현상입니다. 피크 시간에 DB가 5분간 불타는 이유의 절반은 이겁니다.

```mermaid
sequenceDiagram
    participant C as Clients (1000 RPS)
    participant R as Redis
    participant DB as DB
    C->>R: GET key
    R-->>C: MISS (TTL 만료)
    C->>DB: SELECT ... × 1000
    Note over DB: 과부하
    C->>R: SET key (각자 씀)
```

**대처**

- **Single-flight / Request coalescing**: 같은 키에 대한 재생성은 한 번만.
- **뮤텍스 기반 재계산**: Redis `SETNX`로 락을 잡은 쪽만 DB 조회.
- **Stale-while-revalidate**: TTL 지나도 잠시 이전 값을 반환하며 뒤에서 갱신.
- **TTL 지터**: 만료 시각이 동시에 몰리지 않도록 ±10% 랜덤.

### 시나리오 3 — "로그인 동시 세션"

같은 사용자가 PC와 모바일에서 동시에 로그인하는 건 정상입니다. 문제는 **세션 한도 정책**을 비원자적으로 구현했을 때입니다.

```text
# 잘못된 구현
sessions = count_sessions(user_id)
if sessions >= MAX:
    reject()
else:
    create_session()  # 사이에 다른 요청이 끼면 MAX 초과
```

**대처**: 세션 테이블에 `INSERT`할 때 `WHERE (SELECT COUNT(*)...) < MAX`와 같은 조건을 DB 레벨에서 강제하거나, Redis `INCR` 뒤에 초과 시 `DECR`+거절하는 패턴.

## 락 없이 풀기

락은 정확하지만 비싸고 deadlock 위험이 있습니다. 많은 경우 **락 없이 푸는 패턴**이 존재합니다.

### 낙관적 잠금(Optimistic Locking)

"충돌이 드물다"는 가정에서, 읽을 때 버전을 같이 읽고 쓸 때 버전을 조건으로 씁니다.

```sql
-- 읽기
SELECT id, balance, version FROM accounts WHERE id = 1;
-- version=7

-- 쓰기 (애플리케이션에서 balance 계산 후)
UPDATE accounts SET balance = 50, version = 8
WHERE id = 1 AND version = 7;
-- 영향 받은 row = 0 이면 충돌 → 재시도
```

장점: 락 유지 시간이 0. 장애 전파가 적음. JPA `@Version`, MongoDB `$currentDate` 패턴 등.
단점: 충돌이 잦은 핫 키에는 재시도 폭주로 오히려 더 느립니다.

### CAS (Compare-And-Swap)

단일 메모리 변수 수준의 낙관적 잠금입니다. 카운터·플래그·간단한 링 버퍼에 적합.

```text
# 의사 코드
while true:
    current = load(x)
    next    = current + 1
    if cas(x, current, next): break
```

### 큐잉

같은 자원에 대한 쓰기를 **단일 워커 큐**로 직렬화합니다. 동시 접근을 막는 가장 단순한 방법이며, 카운터·재고 서비스에서 자주 씁니다.

!!! example "실무 사례 — 쿠폰 발급"
    선착순 10,000장 쿠폰 발급. 낙관적 잠금은 충돌 너무 많아 전부 실패. 해법은 **Redis `DECR`로 카운트 선점 → 큐로 이벤트 발행 → 워커가 DB에 직렬로 기록**. 수만 동시 요청에도 중복 발급 0건.

## async/await: 블로킹 I/O의 대체

전통적으로 I/O는 스레드 하나를 점유한 채 대기했습니다. 동시 10,000 연결을 받으려면 10,000 스레드가 필요했고, 이는 메모리/스케줄러 한계를 넘겼습니다.

이벤트 루프 + async/await 모델은 **"대기 중인 건 잠시 접어두고 다른 일"** 을 합니다.

```mermaid
sequenceDiagram
    participant L as Event Loop
    participant A as Task A
    participant B as Task B
    participant IO as I/O
    A->>L: start
    L->>IO: fetch (A)
    Note over A: await 상태로 접힘
    L->>B: run B
    B->>IO: fetch (B)
    Note over B: await 상태로 접힘
    IO-->>L: A response ready
    L->>A: resume A
    IO-->>L: B response ready
    L->>B: resume B
```

**규칙**

- async 함수 내부에서 **동기 블로킹 코드(큰 CPU 연산, 동기 파일 I/O)를 돌리면 안 됩니다.** 이벤트 루프가 멈춥니다.
- await 경계에서는 **다른 요청이 실행될 수 있음**을 기억하세요. 요청 스코프 상태는 요청 객체에 담고 전역에 두지 마세요.
- 비동기 코드와 동기 코드는 **섞지 않습니다**. 라이브러리 중 하나라도 동기 블로킹이면 전체가 망가집니다.

!!! warning "Node.js의 `JSON.parse`는 동기입니다"
    100KB JSON은 문제없지만 10MB JSON을 핫패스에서 파싱하면 이벤트 루프가 수백 ms 멈춥니다. 큰 페이로드는 스트리밍 파서를 쓰거나 워커 스레드로 분리하세요.

## 자주 하는 실수

!!! warning "실수 1 — 읽고-쓰는 로직에 트랜잭션·락을 안 걸음"
    `SELECT ... UPDATE` 사이에 아무런 보호가 없으면 동시 요청에 유실이 발생합니다. 트랜잭션 격리 수준과 잠금을 반드시 이해하세요. [트랜잭션](../05-database-sql/transactions.md) 참고.

!!! warning "실수 2 — 멀티 인스턴스에서 프로세스 락을 씀"
    `threading.Lock()`은 같은 프로세스 안에서만 유효합니다. 서비스가 10개 인스턴스로 떠 있으면 락 10개가 서로를 모릅니다. 분산 락(Redis Redlock 등) 또는 DB 유니크 제약으로 풀어야 합니다.

!!! warning "실수 3 — 재시도에 지터를 안 넣음"
    모든 클라이언트가 정확히 100ms 후 재시도하면 또 똑같이 부하가 몰립니다. 지수 백오프 + **0~N ms 랜덤 지터**를 반드시 더하세요.

!!! warning "실수 4 — async 함수 안에서 동기 블로킹 호출"
    `requests.get()`(동기)를 async 컨텍스트에서 그대로 호출하면 이벤트 루프가 막힙니다. 반드시 async 클라이언트(`httpx.AsyncClient`, `aiohttp` 등)를 쓰세요.

!!! warning "실수 5 — 공유 캐시를 요청 간에 생각 없이 씀"
    프로세스 로컬 캐시(메모리 dict)는 여러 요청이 공유합니다. 여기에 요청별 정보를 넣으면 **다른 사용자에게 보입니다**. 요청 스코프와 프로세스 스코프를 명확히 나누세요.

## 체크리스트

- [ ] 프로세스/스레드/코루틴/이벤트 루프의 장단점을 한 문장씩 설명할 수 있다
- [ ] Race condition이 "정확히 어느 줄 사이"에서 생기는지 코드로 표시할 수 있다
- [ ] 우리 서비스의 "중복 생성 방지"가 **어느 레이어**(앱/DB/캐시)에서 보장되는지 안다
- [ ] 캐시 스탬피드를 막는 기법 한 가지 이상을 구현해본 적이 있다
- [ ] 낙관적 잠금과 비관적 잠금을 상황별로 선택할 수 있다
- [ ] async 함수 안에서 동기 I/O를 호출하지 않는다
- [ ] 분산 환경에서 프로세스 로컬 락을 쓰지 않는다

## 더 읽을거리

- 『Java Concurrency in Practice』 Brian Goetz — JVM 기반이지만 개념은 보편
- 『The Art of Multiprocessor Programming』 Herlihy & Shavit
- Go 공식 『Share Memory by Communicating』 블로그 포스트
- Node.js 공식 『Don't Block the Event Loop』 가이드
- Martin Kleppmann, 『DDIA』 7장 — 트랜잭션과 이상 현상

---

**Next:** [메모리와 GC →](memory-gc.md)
