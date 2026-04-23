---
title: 브랜치 전략
description: Git Flow / GitHub Flow / Trunk-based 비교, 조직·제품 유형별 선택 기준, hotfix 싱크 절차
---

# 브랜치 전략

브랜치 전략은 **"팀이 변경을 통합·배포·롤백하는 약속"** 입니다. 틀린 답은 없지만, **조직 크기·배포 빈도·제품 유형**에 맞지 않는 전략은 분명 있습니다. 이 페이지는 세 가지 주요 전략을 비교하고, 신입이 새 팀에 합류했을 때 **어느 전략인지 빠르게 식별**할 수 있도록 돕습니다.

## 왜 이게 중요한가

- **머지 지옥은 전략의 실패다.** 2주짜리 feature 브랜치가 main과 3000줄 차이 나는 상황은 대부분 잘못된 전략 선택의 결과입니다.
- **배포 빈도가 전략을 결정한다.** 하루 20회 배포하는 팀이 Git Flow를 쓰면 release 브랜치 관리에 질식합니다. 3개월에 한 번 배포하는 팀이 trunk-based를 쓰면 배포 안정성이 흔들립니다.
- **신입이 전략을 오해하면 PR이 잘못된 브랜치로 올라간다.** 머지가 꼬이고, 되돌리기가 어려워집니다.

## 3대 전략 비교

| 항목 | Git Flow | GitHub Flow | Trunk-based Development |
|------|----------|-------------|-------------------------|
| 주요 브랜치 | `main` + `develop` + `release/*` + `hotfix/*` | `main` + feature | `main` (짧은 feature만) |
| 릴리스 모델 | 버저닝된 릴리스 (v1.2.0, v1.3.0) | 지속 배포 | 지속 배포, 기능 플래그 |
| 브랜치 수명 | feature: 수일~수주 / release: 수일 | feature: 수시간~수일 | feature: **1~2일**, 이상적으로 1일 이내 |
| 머지 빈도 | 낮음 | 중간 | 매우 높음 (하루 수 회) |
| 기능 플래그 의존 | 낮음 | 중간 | 높음 (필수) |
| 롤백 방식 | 이전 release 태그로 | revert 커밋 | 플래그 off |
| 배포 빈도 | 주·월 단위 | 일 단위 | 시간 단위 |
| 맞는 팀 | 버저닝된 SDK/모바일/온프레미스 | 웹 서비스·소규모팀 | 대규모·CI/CD 성숙도 높은 팀 |

!!! tip "어떤 전략을 쓰는지 모르면 먼저 관찰하세요"
    팀의 브랜치 목록(`git branch -r`)을 보면 전략이 드러납니다.
    - `develop`, `release/*` 가 있으면 Git Flow.
    - `main` 과 수많은 feature 브랜치만 있으면 GitHub Flow.
    - `main` 뿐이고 모두가 거기서 짧게 분기한다면 Trunk-based.

## Git Flow

```mermaid
gitGraph
   commit id: "init"
   branch develop
   checkout develop
   commit id: "dev-1"
   branch feature/login
   commit id: "feat-1"
   commit id: "feat-2"
   checkout develop
   merge feature/login
   branch release/1.0
   commit id: "release-fix"
   checkout main
   merge release/1.0 tag: "v1.0.0"
   checkout develop
   merge release/1.0
   checkout main
   branch hotfix/critical
   commit id: "hotfix-1"
   checkout main
   merge hotfix/critical tag: "v1.0.1"
   checkout develop
   merge hotfix/critical
```

### 브랜치 규칙

| 브랜치 | 생성 기준 | 머지 대상 |
|--------|-----------|-----------|
| `feature/*` | `develop` | `develop` (squash 권장) |
| `release/*` | `develop` | `main` (merge commit) **+** `develop` |
| `hotfix/*` | `main` | `main` (merge commit) **+** `develop` |

- `main` 은 **언제나 프로덕션에 배포 가능한 상태**.
- `develop` 은 **다음 릴리스의 통합 브랜치**.
- 릴리스 주비는 `release/1.2.0` 브랜치로 분리 — QA·문서 작업이 진행되는 동안 develop에서는 다음 사이클이 계속 진행됩니다.

### 맞는 팀

- **모바일 앱, SDK, 온프레미스 설치형 제품**처럼 **명시적 버전 태깅**이 중요한 경우.
- QA 단계가 분리되어 있고 QA 리드 타임이 며칠인 조직.
- 한 버전을 릴리스하는 동안 다음 버전의 개발을 병행해야 하는 경우.

### 단점

- 브랜치가 많아 **상시 배포**에는 오버헤드.
- `release` 브랜치와 `develop`이 자주 어긋남 → hotfix 싱크 누락으로 회귀.
- 모든 hotfix를 **main과 develop 양쪽에** 반영해야 함.

!!! warning "hotfix를 main에만 머지하고 develop에 잊는 실수"
    Git Flow에서 신입이 가장 자주 하는 실수입니다. 다음 릴리스에 hotfix가 포함되지 않아 **같은 버그가 재등장**합니다. PR 템플릿에 "develop에도 머지했는가" 체크박스를 넣어 두세요.

## GitHub Flow

```mermaid
gitGraph
   commit id: "main-1"
   branch feature/a
   commit id: "a-1"
   commit id: "a-2"
   checkout main
   merge feature/a tag: "deploy"
   branch feature/b
   commit id: "b-1"
   checkout main
   merge feature/b tag: "deploy"
```

### 규칙

1. `main` 은 언제나 배포 가능.
2. 기능을 작업할 땐 **설명적 이름의 브랜치**에서 분기.
3. 로컬 커밋 + 원격 push.
4. PR을 열고 리뷰.
5. 통과 → `main` 에 머지 → **즉시 배포**.

### 맞는 팀

- **웹 서비스·SaaS** 처럼 지속 배포가 가능한 제품.
- 2~10인 규모의 프로덕트 팀.
- CI/CD가 안정적이고, main 머지가 자동 배포로 이어지는 환경.

### 단점

- **여러 릴리스를 동시에 유지**해야 하는 제품엔 맞지 않음(버전 브랜치가 없음).
- main에 문제가 생기면 바로 프로덕션 장애. 자동 롤백·카나리아가 필수.

## Trunk-based Development (TBD)

```mermaid
gitGraph
   commit id: "m1"
   branch short-a
   commit id: "a"
   checkout main
   merge short-a
   branch short-b
   commit id: "b"
   checkout main
   merge short-b
   commit id: "m2"
   commit id: "m3"
```

### 규칙

- 모든 개발자가 **직접 `main` 에 가까이 붙어** 작업.
- feature 브랜치는 있되 **1~2일 수명**.
- 미완성 기능은 **기능 플래그(feature flag)** 뒤에 배포.
- `release/1.2` 브랜치를 만들 수는 있으나, 이는 **릴리스 시점에만** 만들고 develop 같은 장기 브랜치는 없음.

### 맞는 팀

- 수백 명의 엔지니어가 같은 모노레포에 커밋하는 대규모 조직.
- 하루 여러 번 배포하는 성숙한 CI/CD.
- 기능 플래그 플랫폼(LaunchDarkly, Unleash, 자체 구현)을 쓰는 팀.

### 전제 조건

- **높은 테스트 커버리지와 빠른 파이프라인** (PR 체크 15분 이내).
- **기능 플래그가 코드와 제품 양쪽에 통합**되어 있어야 함.
- 리뷰 SLA가 짧음 (수 시간 이내).

!!! abstract "요약 — 선택 기준 한 줄"
    - 버전을 태깅해 **릴리스하는 제품** → Git Flow
    - 매일 배포하는 **웹 서비스** → GitHub Flow
    - 대규모·고빈도 배포·기능 플래그 보유 → Trunk-based

## 브랜치 네이밍 컨벤션

이름은 **기계도 사람도 읽는 메타데이터**입니다.

### 추천 포맷

```text
<type>/<short-description>
<type>/<ticket-id>-<short-description>
```

| 타입 | 용도 | 예시 |
|------|------|------|
| `feature` | 새 기능 | `feature/user-signup`, `feature/PROJ-123-oauth` |
| `fix` | 버그 수정 | `fix/null-pointer-on-login` |
| `hotfix` | 프로덕션 긴급 수정 | `hotfix/payment-timeout` |
| `release` | 릴리스 브랜치 | `release/1.4.0` |
| `chore` | 잡무 (리팩터링·업데이트) | `chore/upgrade-node-20` |
| `docs` | 문서만 변경 | `docs/readme-quickstart` |

### 규칙

- **kebab-case**. 공백·언더스코어 금지.
- 영문 소문자. 한국어·이모지 금지 (Git은 허용하지만 CI 툴이 깨지는 경우 있음).
- **동사+목적어 또는 명사구**. `feature/update` 같은 모호한 이름 금지.
- **이슈 트래커 ID 포함**: Jira/Linear/GitHub Issue 링크와 연결.

```bash
# 현재 브랜치명에 이슈 ID가 있으면 커밋 메시지에 자동 prefix 붙이는 훅도 유용
# .git/hooks/prepare-commit-msg 에서 구현 가능
```

!!! warning "개인 이름이 붙은 브랜치는 피하세요"
    `yoshin/feature` 같은 네임스페이스는 **소유권을 사유화**합니다. 휴가 중 누구도 이어 작업하기 어렵고, 퇴사 후 어떻게 할지 모호해집니다. 브랜치는 **작업의 이름**을 가져야 합니다.

## Hotfix 처리 절차 (Git Flow 기준)

hotfix는 **"현재 배포된 버전의 긴급 수정을 develop의 진행 중 작업과 격리"** 하기 위해 있습니다.

```mermaid
sequenceDiagram
    participant main
    participant hotfix as hotfix/*
    participant develop
    participant release as release/*

    main->>hotfix: 1. main에서 분기
    hotfix->>hotfix: 2. 최소 수정 + 테스트
    hotfix->>main: 3. merge (태그 v1.0.1)
    main->>main: 4. 프로덕션 배포
    hotfix->>develop: 5. 동일 변경을 develop에 머지
    hotfix->>release: 6. 진행 중 release 브랜치가 있으면 거기도 머지
```

### 단계별

1. **`main` 에서 `hotfix/<short-name>` 을 분기**.
2. 최소한의 변경 + 회귀 테스트 추가.
3. `main` 으로 머지 (보통 `--no-ff` 로 머지 커밋 유지) → **새 패치 버전 태그** (`v1.0.1`).
4. 프로덕션 배포·검증.
5. **같은 변경을 `develop` 에도 머지**. 충돌 나면 develop 기준으로 조정.
6. 진행 중 `release/*` 브랜치가 있다면 그것에도 머지.

!!! danger "hotfix는 기능을 추가하지 않는다"
    "어차피 한 김에 이것도" 는 hotfix의 가장 흔한 오염입니다. 배포 창을 늘리고, 롤백 리스크를 키웁니다. hotfix PR은 **한 줄, 많아야 수십 줄** 이어야 합니다. 그 이상은 별도 feature로 분리.

### GitHub Flow/Trunk-based의 hotfix

- **GitHub Flow**: `main` 에서 분기 → 수정 → PR → main 머지 → 자동 배포. 별도 hotfix 절차가 없음.
- **Trunk-based**: 기능 플래그로 **문제 기능 비활성화**가 1차 대응. 코드 수정은 평소와 동일한 짧은 PR.

## 기능 플래그(Feature Flag)와 브랜치

기능 플래그는 **"배포와 릴리스를 분리"** 하는 장치입니다.

```mermaid
graph LR
    deploy[배포 = 코드를 프로덕션에 올림] -->|flag off| hidden[사용자에겐 보이지 않음]
    release[릴리스 = 사용자에게 노출] -->|flag on| visible[사용자가 사용 가능]
```

- **장기 feature 브랜치의 대안**: 미완성 기능을 `main` 에 머지하되 플래그로 가림.
- **A/B 테스트·점진적 롤아웃**: 1% → 10% → 100%.
- **긴급 킬 스위치**: 장애 시 **재배포 없이** 기능을 끌 수 있음.

!!! warning "플래그를 지우는 것도 작업입니다"
    "100% 롤아웃 완료"된 플래그는 **반드시 제거**해야 합니다. 남겨두면 코드가 분기투성이가 되고, 2년 뒤 누구도 지우지 못합니다. 팀 규칙에 "롤아웃 완료 후 2주 내 플래그 제거" 를 두세요.

## 자주 하는 실수

!!! warning "실수 1 — 장수 feature 브랜치"
    2주 넘게 살아 있는 feature 브랜치는 main과 거리가 멀어져 충돌이 복합화됩니다. **가능하면 1주 이내에 머지**되도록 쪼개세요. 쪼갤 수 없는 기능은 기능 플래그로 작게 나누세요.

!!! warning "실수 2 — feature 브랜치에서 main을 가끔 rebase 안 함"
    리뷰가 길어질수록 main과 벌어집니다. **매일 아침 `git fetch && git rebase origin/main`** 이 개인 브랜치의 위생법입니다.

!!! warning "실수 3 — release 브랜치에 신규 기능 넣기"
    release 브랜치는 **버그 수정과 릴리스 노트 작성**만 허용됩니다. 새 기능이 필요하면 develop으로, 그리고 다음 release로 밀어야 합니다.

!!! warning "실수 4 — hotfix를 develop에서 분기"
    hotfix는 **반드시 main에서** 분기해야 합니다. develop에서 분기하면 아직 릴리스되지 않은 기능이 섞여 들어갑니다.

## 체크리스트

- [ ] 우리 팀의 브랜치 전략이 어느 것인지 **한 줄로 설명할 수 있다**.
- [ ] 세 전략의 차이와 각각의 트레이드오프를 설명할 수 있다.
- [ ] feature 브랜치의 수명을 1주 이내로 유지한다.
- [ ] 브랜치 이름에 type prefix와 이슈 ID가 있다.
- [ ] hotfix를 main·develop 양쪽(+ 활성 release)에 머지하는 절차를 안다.
- [ ] 기능 플래그를 **장수 브랜치의 대안**으로 고려해본 적이 있다.
- [ ] 머지 후 원격·로컬에서 브랜치를 삭제한다 (`git branch -d`, `git push -d`).

## 더 읽을거리

- Vincent Driessen — *A successful Git branching model* (Git Flow 원문, 2010)
- Scott Chacon — *GitHub Flow* (githubflow.github.io)
- Paul Hammant — *Trunk Based Development* (trunkbaseddevelopment.com)
- *Accelerate* — Nicole Forsgren, Jez Humble, Gene Kim (DORA 지표와 TBD의 상관)

---

**Next:** [커밋 컨벤션 →](commit-convention.md)
