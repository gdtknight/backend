---
title: PR 작성법
description: 400줄 룰, 1 PR = 1 논리 변경, 셀프 리뷰 체크리스트, Draft PR 활용, 스택 PR 쪼개기 전략
---

# PR 작성법

PR(Pull Request)은 단순한 "머지 요청"이 아닙니다. PR은 **코드 변경을 팀이 이해·합의·기록**하는 아티팩트입니다. 잘 쓴 PR은 리뷰가 빠르게 돌고, 6개월 뒤 장애 조사에서도 설명력이 있습니다. 잘못 쓴 PR은 리뷰어를 도망가게 만들고, 머지 후에도 왜 그렇게 바꿨는지 알 수 없습니다.

## 왜 이게 중요한가

- **리뷰 속도는 PR 크기에 비선형적으로 역비례한다.** 100줄 PR은 10분, 500줄 PR은 1시간, 1000줄 PR은 며칠 뒤에야 시작됩니다.
- **신입의 "속도"는 머지된 PR 수로 측정된다.** 큰 PR 하나보다 작은 PR 다섯 개가 팀에 더 많이 기여합니다.
- **PR 설명은 문서다.** "왜 그 결정을 했는가"는 코드에 남지 않습니다. PR 본문에만 남습니다.

## 적정 PR 크기: 400줄 룰

### 왜 400줄인가

다수의 사내 분석과 공개 연구가 비슷한 결론을 내립니다.

- **리뷰어의 결함 검출률은 PR 크기가 커질수록 급격히 감소**합니다. 약 400줄을 넘어가면 리뷰어가 피상적으로 훑게 됩니다.
- 200~400줄 구간은 **리뷰 품질과 머지 속도의 균형점**.
- 생성 파일·lock 파일·snapshot은 이 숫자에서 제외하고 계산하세요. GitHub의 "Files changed" 숫자를 그대로 보지 말고, **"사람이 읽어야 할 라인 수"** 로 판단합니다.

!!! tip "라인 수보다 "심적 부하" 로 보라"
    400줄이어도 단순 문자열 치환이면 리뷰가 금방 끝납니다. 반면 50줄이어도 새 도메인 개념을 도입했다면 리뷰 시간이 깁니다. 숫자는 **상한의 눈금자**일 뿐, 실제 기준은 "리뷰어가 컨텍스트 스위칭 없이 한 번에 소화 가능한가"입니다.

### 큰 PR을 쪼개는 전략

```mermaid
graph TD
    big[1000줄 PR<br/>feat: user signup with email verification] --> split1[PR 1: refactor(auth): extract session store interface]
    big --> split2[PR 2: feat(email): add email sender abstraction]
    big --> split3[PR 3: feat(user): add signup endpoint]
    big --> split4[PR 4: feat(user): wire email verification flow]
    split1 --> split2
    split2 --> split3
    split3 --> split4
```

- **인터페이스 먼저, 구현 나중**. 빈 구현체 PR → 실제 구현 PR.
- **리팩터링과 기능 추가 분리**. "먼저 이렇게 리팩터링한다" → "그 위에 기능 추가".
- **DB 마이그레이션은 단독 PR**. 스키마와 코드를 한 PR에 묶으면 롤백이 위험해집니다.

## 1 PR = 1 논리적 변경

같은 파일을 만졌다고 같은 PR은 아닙니다. **"이 PR이 revert되면 하나의 일이 취소되는가?"** 가 기준입니다.

### Bad vs Good

| 제목 | 평가 |
|------|------|
| `chore: misc cleanup + bug fixes + upgrade dependencies` | Bad — 세 가지 논리 변경 |
| `chore(deps): upgrade @types/node to 20` | Good |
| `refactor: extract SessionStore + fix off-by-one in expiry` | Bad — 리팩터와 버그 수정 섞임 |
| `refactor(auth): extract SessionStore interface` | Good (그리고 버그 수정은 별도 PR) |

!!! warning "리팩터링을 기능 PR에 묻어 넣지 마세요"
    "기능 추가하다 보니 관련 코드 정리도 같이" 는 리뷰어를 혼란시킵니다. 기능 diff와 리팩터 diff가 섞이면 **검토의 초점**이 흐려지고, 회귀를 놓칠 확률이 올라갑니다. 리팩터는 선행 PR로 분리하세요.

## PR 제목·설명 템플릿

### 제목

커밋 컨벤션과 동일한 포맷.

```text
feat(auth): add OAuth2 PKCE flow for mobile clients
```

70자 이내. 스쿼시 머지 팀은 **PR 제목이 그대로 main의 커밋 메시지**가 되므로 더욱 주의.

### 설명(본문) 템플릿

```markdown
## What

이 PR이 하는 일을 2-4문장으로 요약. 코드가 아니라 **동작**의 변화를 설명.

## Why

비즈니스·기술적 이유. Issue/티켓 링크.

## How to test

리뷰어가 로컬에서 검증하는 절차. 스크린샷/로그/cURL 예시 포함.

## Out of scope

이 PR에서 **의도적으로 하지 않은** 작업. 후속 이슈 링크.

## Checklist

- [ ] 테스트 추가/갱신
- [ ] 문서 업데이트
- [ ] DB 마이그레이션 필요 시 별도 확인
- [ ] 보안/PII 영향 검토
- [ ] 로그·메트릭 추가 (해당 시)
```

### 각 섹션의 의도

- **What**: 읽는 사람이 30초 안에 "무엇을 하는 PR인가"를 이해하게.
- **Why**: diff만 보면 알 수 없는 맥락. 6개월 뒤의 `git blame`이 이 섹션으로 이어집니다.
- **How to test**: 리뷰어를 움직이게 만드는 가장 실용적 섹션. 없으면 리뷰가 지연됩니다.
- **Out of scope**: "이건 왜 안 했어요?" 질문을 선제적으로 차단.
- **Checklist**: 자동화하지 못한 팀 규칙의 리마인더.

!!! example "How to test 섹션이 실제로 차이를 만든다"
    리뷰어는 보통 매일 3~5개 PR을 봅니다. "How to test"가 없는 PR은 **리뷰어가 직접 재현 절차를 상상**해야 해서 시간이 3배 듭니다. cURL 한 줄, 스크린샷 하나, `make test-e2e` 한 명령 — 이 한 줄이 리뷰 SLA를 절반으로 줄입니다.

## 셀프 리뷰 체크리스트

PR을 올리기 전에 **반드시 자기 자신이 먼저 리뷰**합니다. GitHub의 "Files changed" 탭을 그대로 쭉 훑어 보세요.

- [ ] **관련 없는 포맷 변경**이 섞여 있지 않은가 (에디터가 자동으로 수정한 공백·줄바꿈)
- [ ] **`console.log`, `print`, 임시 디버그 코드**가 남아 있지 않은가
- [ ] **`TODO:`/`FIXME:`** 가 이번 PR에서 처리됐어야 하는지 다시 확인
- [ ] **하드코딩된 시크릿·URL·비밀번호** 가 없는가
- [ ] **새 의존성**이 있다면 `package.json`/`go.mod`/`requirements.txt`에 정확히 반영됐는가
- [ ] **테스트**가 새 동작을 실제로 검증하는가 (커버리지만 채우는 테스트 아님)
- [ ] **에러 핸들링**: try/catch 빈 블록, 무시된 에러가 없는가
- [ ] **로깅**: 민감 정보를 찍고 있지는 않은가, 로그 레벨이 적절한가
- [ ] **N+1 쿼리**: 루프 안에서 DB 호출이 있는가
- [ ] **하위 호환**: API 응답 필드를 제거했다면 버전 전략은 있는가
- [ ] **마이그레이션**: 스키마 변경이 있다면 후방 호환되는가

!!! tip "셀프 리뷰는 PR 올린 직후 10분 뒤에 하세요"
    "방금 작성한 코드"는 본인 눈에 다 맞아 보입니다. 차 한 잔 마시고 돌아와 "Files changed"를 열면 놀랍게도 실수가 보입니다. 리뷰어에게 보내기 전 여러분이 먼저 잡을 실수가 3-5개는 반드시 있습니다.

## Draft PR 활용

GitHub의 **Draft PR** (GitLab: "Mark as draft", Bitbucket: "work in progress")은 **"리뷰는 아직 받지 않지만, CI는 돌리고 싶은"** 중간 상태를 위한 기능입니다.

### 언제 Draft로 여는가

- **CI가 긴 테스트**를 도는데 로컬보다 CI에서 빨리 확인하고 싶을 때.
- **설계 방향을 미리 공유**하고 피드백을 받고 싶을 때 (방향성 리뷰).
- **동시 작업 중인 팀원에게 내 진행 상황**을 알리고 싶을 때.

### Ready for review로 전환

구현이 끝났다고 판단되면 **"Ready for review"** 를 누릅니다. 이때 셀프 리뷰 체크리스트를 돌립니다. 리뷰어는 Draft 상태의 PR을 "아직 볼 필요 없음" 으로 스킵할 수 있어야 합니다.

!!! warning "Draft 상태로 방치 금지"
    1주일 넘게 Draft 상태인 PR은 **죽은 PR** 입니다. 팀에 "내가 잊어버렸거나 포기했다"는 신호를 줍니다. 한 주 내에 Ready로 전환하거나 close 하세요.

## 스택 PR — 큰 변경을 여러 PR로

"큰 변경을 나누긴 했는데, PR 2는 PR 1에 의존한다" 상황을 스택 PR이라 부릅니다.

```mermaid
graph LR
    main --> pr1[PR 1: refactor base<br/>branch: refactor-session-store]
    pr1 --> pr2[PR 2: add email sender<br/>branch: feat-email-sender<br/>based on: refactor-session-store]
    pr2 --> pr3[PR 3: wire signup<br/>branch: feat-signup<br/>based on: feat-email-sender]
```

### 기본 패턴

1. `refactor-session-store` 를 `main` 에서 분기해 PR 1 생성.
2. `feat-email-sender` 를 **`refactor-session-store`** 에서 분기해 PR 2 생성. PR 2의 base는 `main`이 아니라 `refactor-session-store`.
3. 리뷰·머지는 **PR 1 → PR 2 → PR 3 순서**.
4. PR 1이 머지되면 PR 2의 base를 `main` 으로 바꿉니다 (GitHub에서 "Edit → Base" 로).

### 도구

- **GitHub 기본**: base branch 수동 변경. 간단하지만 관리 귀찮음.
- **Graphite**, **spr**, **git-spice** 같은 CLI가 스택 PR 관리를 자동화.
- **Gerrit**: 구글·안드로이드가 쓰는 코드 리뷰 도구. 커밋 단위 리뷰 + 자동 체이닝.

### 스택 PR 쓰는 이유

- **리뷰어 부하 분산**: 각 PR이 독립적으로 작고 명확.
- **병렬 리뷰 가능**: PR 1이 리뷰 중일 때 PR 2를 쓸 수 있음.
- **부분 롤백 가능**: 문제가 있는 PR만 revert.

!!! tip "스택이 4단 이상 깊어지면 통합이 힘들어집니다"
    깊은 스택은 rebase 지옥을 부릅니다. 3단 이내를 권장하고, 넘어가면 기능을 더 잘게 쪼개거나 기능 플래그로 단순화하세요.

## PR 머지 옵션 — merge / squash / rebase

GitHub/GitLab은 세 가지를 제공합니다.

| 옵션 | 결과 | 장점 | 단점 |
|------|------|------|------|
| **Create a merge commit** | feature의 커밋 + 머지 커밋 | 원본 커밋 해시 보존, 브랜치 시점 명확 | `main` 로그가 복잡 |
| **Squash and merge** | feature의 모든 커밋이 1개로 합쳐져 main에 | 선형 히스토리, 한 줄 요약 | 커밋 단위 정보 손실 |
| **Rebase and merge** | feature 커밋이 main의 끝에 재적용 | 선형 + 커밋 보존 | 커밋 해시 변경, 리뷰 시 보던 커밋과 달라짐 |

### 권장

- **기능 브랜치 → main**: **Squash merge**. main 히스토리가 "PR 단위"로 정리됨. 이 방식이 가장 흔함.
- **release/hotfix → main**: **Merge commit (no-ff)**. 릴리스 지점이 히스토리에 남음.
- **Rebase and merge**: 팀이 선형을 강하게 선호하고 커밋 하나하나가 이미 깔끔할 때.

!!! warning "Squash merge 팀은 PR 제목을 커밋 메시지처럼"
    Squash merge 시 PR **제목**이 main의 커밋 메시지가 되고, PR **본문** 이 그 커밋의 body가 됩니다. 제목은 반드시 Conventional Commits 포맷을 따르고, 본문의 "Why"가 커밋 본문으로 남게 하세요.

## 자주 하는 실수

!!! warning "실수 1 — 리뷰 피드백을 모두 "fix: typo" 단일 커밋으로 처리"
    리뷰어는 이 커밋에서 **무슨 피드백을 반영했는지** 알 수 없습니다. `fix(review): handle empty token response` 처럼 내용을 기술하세요. Squash merge라면 어차피 하나로 합쳐지지만, 리뷰 **중** 의 커밋은 리뷰어의 네비게이션 도구입니다.

!!! warning "실수 2 — 리뷰 중간에 `push --force`"
    리뷰어가 보던 diff가 사라지고, 새로 보게 됩니다. 피드백 반영 중엔 **추가 커밋**만 올리고, 머지 직전에 한 번에 squash 하세요. `--force-with-lease` 가 필요한 상황(예: main rebase)이면 **PR 코멘트로 알립니다**.

!!! warning "실수 3 — 관련 없는 변경이 포함된 "Big PR"을 리뷰어에게 미루기"
    "이것저것 보다 보니 주변도 고쳤어요" 는 신입 PR의 단골. **자기 관리 문제를 리뷰어 부담으로 전가**하는 셈입니다. 주변 개선은 별도 PR로 분리하세요.

!!! warning "실수 4 — PR을 올리고 "ping" 하지 않음"
    리뷰어의 탭은 수십 개의 PR입니다. 여러분의 PR은 알림 스트림에 파묻혀 있습니다. 조용히 기다리지 말고, 필요하면 팀 채널에 간단한 링크와 함께 리마인드하세요. 단, 매 시간 ping은 민폐.

!!! warning "실수 5 — PR 설명을 "title 참고" 로 비워둠"
    제목 한 줄로 설명이 충분한 PR은 극히 드뭅니다. 변경이 의미 있다면 **Why** 와 **How to test** 는 반드시 있어야 합니다.

## 체크리스트

- [ ] PR 크기가 400줄(생성 파일 제외) 이하이다.
- [ ] PR이 "1 논리 변경"을 담고 있다.
- [ ] 제목이 Conventional Commits 포맷이고 70자 이내이다.
- [ ] 본문에 What / Why / How to test / Out of scope / Checklist 가 있다.
- [ ] 셀프 리뷰를 마친 후 Ready for review 로 전환했다.
- [ ] 관련 없는 포맷·공백 변경을 제거했다.
- [ ] 큰 변경은 스택 PR로 쪼갰고, 3단을 넘지 않는다.
- [ ] 리뷰 중에는 force push를 하지 않고, 추가 커밋으로 피드백을 반영한다.
- [ ] 팀의 머지 방식(squash/merge/rebase)을 알고 있다.

## 더 읽을거리

- Google engpractices: *Small CLs* ([링크](https://google.github.io/eng-practices/review/developer/small-cls.html))
- *Code Review Developer Guide* (Google)
- GitHub Docs — *About pull request reviews*
- *Stacked Diffs vs Pull Requests* — Jackson Gabbard

---

**Next:** [코드 리뷰 →](code-review.md)
