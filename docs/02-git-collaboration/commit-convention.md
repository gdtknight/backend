---
title: 커밋 컨벤션
description: Conventional Commits 포맷, gitmoji × commitlint 충돌 주의, Good/Bad 예시, breaking change 표기
---

# 커밋 컨벤션

커밋 메시지는 **코드에 대한 가장 오래 남는 주석**입니다. 6개월 뒤의 여러분, 장애 대응 중인 온콜, 1년 뒤 이직한 동료 — 모두가 `git log`로 이 메시지를 읽습니다. 컨벤션은 "형식 놀이"가 아니라 **탐색과 자동화를 가능케 하는 구조**입니다.

## 왜 이게 중요한가

- **`git log --oneline` 의 가독성**: 일관된 형식은 히스토리를 스캔 가능하게 만듭니다.
- **자동 릴리스 노트 생성**: `semantic-release`, `changesets` 같은 도구는 커밋 메시지에서 changelog를 뽑습니다. 형식이 없으면 수동 릴리스 노트 작성이 남습니다.
- **자동 버전 범프**: `fix` 는 patch, `feat` 은 minor, `BREAKING CHANGE` 는 major 같은 규칙으로 SemVer를 자동화.
- **회귀 추적**: 장애 시 `git log -S` 로 특정 변경을 찾을 때, 일관된 메시지는 필터를 정교하게 합니다.

## 표준 포맷 (Conventional Commits)

```text
<emoji?> <type>(<scope>): <subject>

<body>

<footer>
```

### 요소별

- **emoji** (선택): gitmoji. 시각 스캔용. 뒤의 "commitlint 충돌" 섹션을 반드시 읽으세요.
- **type** (필수): 변경의 종류.
- **scope** (선택, 권장): 변경이 영향을 주는 모듈. `auth`, `payment`, `api` 등.
- **subject** (필수): 한 줄 요약. **50자 이내**, 명령형, 마침표 없음.
- **body** (선택): **왜** 변경했는가. 72자 wrap.
- **footer** (선택): 이슈 링크, Co-authored-by, BREAKING CHANGE.

### Type × Emoji 매핑

| type | emoji | 의미 | 사례 |
|------|-------|------|------|
| `feat` | :sparkles: | 새 기능 | `feat(auth): add OAuth2 PKCE flow` |
| `fix` | :bug: | 버그 수정 | `fix(payment): correct rounding of tax amount` |
| `docs` | :memo: | 문서만 | `docs(readme): add troubleshooting section` |
| `refactor` | :recycle: | 리팩터링 (동작 변화 없음) | `refactor(user): extract validation into service` |
| `test` | :white_check_mark: | 테스트만 | `test(payment): add cases for negative amount` |
| `build` | :package: | 빌드·의존성 | `build(deps): bump express to 4.19.2` |
| `ci` | :construction_worker: | CI/CD 파이프라인 | `ci: add coverage threshold to pipeline` |
| `chore` | :wrench: | 기타 잡무 | `chore: update .gitignore` |
| `perf` | :zap: | 성능 개선 | `perf(query): add index on orders.user_id` |
| `revert` | :rewind: | 되돌리기 | `revert: feat(auth): add OAuth2 PKCE flow` |
| `hotfix` | :ambulance: | 긴급 프로덕션 수정 | `hotfix(payment): prevent NaN total` |

## gitmoji × commitlint 충돌 — 반드시 먼저 확인

Conventional Commits를 기계가 파싱할 때 쓰는 대표 도구가 `commitlint` 이고, 릴리스 자동화 도구가 `semantic-release`, `release-please` 입니다. 이들의 **기본 파서는 `type(scope): subject` 형식**이며, **앞에 이모지가 붙으면 파싱에 실패**합니다.

```text
# commitlint 기본 파서가 실패하는 예
✨ feat(auth): add OAuth2 PKCE flow

# 기본 파서가 성공하는 예
feat(auth): add OAuth2 PKCE flow
```

### 세 가지 선택지

1. **이모지를 쓰지 않는다** — 가장 단순. 자동화가 기본 설정으로 동작.
2. **이모지를 쓰되 커스텀 파서를 설정한다** — `@commitlint/parser-preset-conventionalcommits` 대신 이모지 허용 정규식 기반 파서. 릴리스 도구도 같이 맞춰야 함.
3. **이모지를 type **뒤** 에 둔다** — `feat ✨ (auth): ...` 같은 변형은 비표준이므로 권장 안 함.

!!! warning "팀에 semantic-release가 있다면 먼저 문서를 확인하세요"
    이모지 없는 메시지를 강제하는 팀이 많습니다. 이모지를 개인 취향으로 넣었다가 **버전 범프가 안 일어나는** 사태가 벌어집니다. **팀의 `commitlint.config.js`** 를 먼저 확인하고, 그 규칙을 따르세요.

### commitlint 예제

```javascript
// commitlint.config.js
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    'type-enum': [2, 'always', [
      'feat', 'fix', 'docs', 'refactor', 'test',
      'build', 'ci', 'chore', 'perf', 'revert',
    ]],
    'subject-case': [2, 'never', ['sentence-case', 'start-case', 'pascal-case', 'upper-case']],
    'subject-max-length': [2, 'always', 50],
    'body-max-line-length': [2, 'always', 72],
    'header-max-length': [2, 'always', 72],
  },
};
```

## 주요 규칙

### Subject: 50자, 명령형, 마침표 없음

- **명령형(imperative)**: "Add", "Fix", "Remove" — 커밋이 적용됐을 때 무엇을 **하는가**.
  - Good: `fix(auth): prevent null pointer on missing token`
  - Bad: `fixed null pointer error` (과거형), `fixing null pointer` (진행형)
- **50자 제한**: GitHub/GitLab UI·`git log --oneline` 에서 잘리지 않는 길이.
- **마침표 금지**: 제목은 문장이 아닙니다.

### Body: 72자 wrap, **왜(why)** 를 설명

- Git은 본문을 자동으로 줄 바꾸지 않습니다. 편집기에서 `gq` / format-on-save를 설정하세요.
- 본문은 **무엇(what)** 이 아니라 **왜(why)** 를 설명해야 합니다. diff가 이미 what을 보여줍니다.

```text
# 좋은 본문 예
fix(auth): prevent null pointer on missing token

Token refresh logic assumed `res.token` always exists, but
Keycloak can return 200 with an empty body when the refresh
token is revoked server-side. We now treat empty bodies as
a re-auth signal instead of dereferencing null.

Reproduced on staging with `AUTH-342`.

Refs: AUTH-342
```

### Footer: 이슈 링크·BREAKING CHANGE·Co-author

```text
Refs: AUTH-342
Closes: #1024
Co-authored-by: Jane Doe <jane@example.com>
BREAKING CHANGE: `GET /api/users` no longer returns email;
                 use `GET /api/users/:id` to fetch full profile.
```

### Breaking change 표기

두 가지 표기를 **함께** 씁니다.

1. type 뒤에 `!` 를 붙임: `feat(api)!: remove v1 endpoints`
2. footer에 `BREAKING CHANGE: <설명>` 문단을 넣음.

둘 중 하나만 있어도 도구는 major 범프를 감지하지만, **명시성**을 위해 둘 다 쓰는 것이 관례입니다.

## Good vs Bad 예시

=== "Bad"
    ```text
    update
    ```
=== "Good"
    ```text
    refactor(user): extract email validation into utility module
    ```

=== "Bad"
    ```text
    fix bug
    ```
=== "Good"
    ```text
    fix(payment): handle zero-amount refund idempotency key collision
    ```

=== "Bad"
    ```text
    WIP
    ```
=== "Good"
    ```text
    feat(search): add fuzzy matching on product name

    Uses trigram index on `products.name_normalized`. Measured
    p95 of 34ms on dataset of 2M rows.
    ```

=== "Bad"
    ```text
    asdf
    ```
=== "Good"
    ```text
    chore(deps): bump @types/node to 20.11.30
    ```

=== "Bad"
    ```text
    Fixed the thing that Alice asked about in review
    ```
=== "Good"
    ```text
    fix(order): reject negative quantity in cart add endpoint

    Closes: ORD-128
    ```

=== "Bad"
    ```text
    refactor + fix login + update tests
    ```
=== "Good"
    ```text
    # 커밋을 3개로 쪼갭니다
    refactor(auth): extract session store interface
    fix(auth): clear session on logout
    test(auth): add session lifecycle tests
    ```

!!! example "실무 사례 — 장애 조사에서 드러나는 차이"
    "결제 금액이 가끔 0원으로 찍힌다"는 장애를 추적할 때, `git log --oneline -- src/payment/` 로 5분 만에 원인 커밋을 찾을 수 있는 이유는 `fix(payment): handle rounding in currency conversion` 같은 스캔 가능한 메시지 덕분입니다. 같은 이력이 `update`, `fix`, `wip`, `asdf` 로 채워져 있으면, 30분간 `git show` 를 반복하며 파일을 열어봐야 합니다.

## WIP 커밋을 푸시 전 squash

개인 기능 브랜치에서는 `wip`, `save before lunch` 같은 커밋을 자유롭게 만들어도 좋습니다. 단, **PR을 올리기 전**에 정리합니다.

### 대화형 rebase로 정리

```bash
# main 기준 내 브랜치의 커밋을 정리
git fetch origin
git rebase -i origin/main
```

편집기가 열립니다.

```text
pick 1a2b3c feat(search): add base handler
pick 4d5e6f wip
pick 7g8h9i wip 2
pick abcd12 fix typo
pick efgh34 test(search): add unit tests

# Commands:
# p, pick    = 그대로 사용
# r, reword  = 커밋 사용, 메시지만 수정
# e, edit    = 커밋 사용, 중간에 편집
# s, squash  = 이전 커밋에 합치고 메시지 합치기
# f, fixup   = 이전 커밋에 합치되 메시지는 버림
# d, drop    = 커밋 제거
```

다음처럼 바꿉니다:

```text
pick   1a2b3c feat(search): add base handler
fixup  4d5e6f wip
fixup  7g8h9i wip 2
fixup  abcd12 fix typo
pick   efgh34 test(search): add unit tests
```

저장하면 wip·typo 커밋들이 feat 커밋으로 합쳐지고, 최종적으로 feat + test 두 개의 깔끔한 커밋이 남습니다.

!!! tip "Squash merge 정책이면 PR 안의 커밋은 덜 중요해집니다"
    팀이 PR 머지를 **squash merge** 로 통일한다면, PR 내부의 wip 커밋들은 어차피 하나로 합쳐집니다. 이 경우 굳이 rebase -i 로 정리할 필요는 없습니다. **단, squash merge 시 PR 제목이 합쳐진 커밋 메시지**가 되므로 PR 제목을 컨벤션에 맞게 쓰는 것이 중요합니다.

### Autosquash 활용

작업 중에 "이전 커밋을 고쳐야 하는" 수정이 생기면 `--fixup` 을 쓰세요.

```bash
git commit --fixup=<target-hash>   # "fixup! <target subject>" 메시지로 자동 생성
git rebase -i --autosquash origin/main
```

autosquash가 fixup 커밋을 자동으로 target 뒤에 fixup 으로 정렬합니다. 편집기를 거의 건드릴 필요가 없습니다.

## 서명된 커밋 (signed commits)

회사 repo는 대부분 **서명된 커밋**을 요구합니다(GitHub: "Require signed commits"). 이는 **커밋 작성자 신원의 검증**입니다.

```bash
# SSH 서명 (Git 2.34+)
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

서명은 팀 내부 신뢰가 아니라 **공급망 보안**의 일부입니다. `sudo`·배포 권한이 큰 환경에서는 누가 어떤 커밋을 만들었는지 암호학적으로 증명할 수 있어야 합니다.

## 자주 하는 실수

!!! warning "실수 1 — 한 커밋에 여러 논리적 변경"
    "리팩터링 + 버그 수정 + 테스트 추가" 를 한 커밋에 넣으면, 리뷰와 되돌리기가 모두 어려워집니다. **논리 단위로 쪼개세요**. `git add -p` 로 선별 스테이징하면 자연스럽게 가능합니다.

!!! warning "실수 2 — 본문에 변경 이력을 장황하게 설명"
    "처음엔 A 로 했다가 B 로 바꿨고 C 에서 테스트가 깨져서 다시 A 로 갔습니다..." 는 **코드 리뷰 대화**에 속합니다. 커밋 본문은 **최종 상태를 왜** 그렇게 만들었는가만.

!!! warning "실수 3 — 이모지 덧붙이기 후 자동 릴리스가 안 됨"
    앞서 설명한 commitlint/semantic-release 충돌. 팀 설정을 확인 후 결정하세요.

!!! warning "실수 4 — `git commit --amend` 로 남의 커밋 수정"
    `amend` 는 **HEAD 커밋을 대체**합니다. 내 커밋에만, push 전에만. push된 커밋 amend는 force push를 유발하고 공유 브랜치에선 금지.

!!! warning "실수 5 — 커밋 메시지에 `fixup!` 이 남은 채 PR 병합"
    `git rebase --autosquash` 를 잊고 push하면, PR 히스토리에 `fixup! feat(auth): ...` 같은 자투리가 남습니다. squash merge로 가려지긴 하지만, 스쿼시 안 하는 팀에선 영구 기록됩니다.

## 체크리스트

- [ ] 팀의 `commitlint` 규칙이 무엇인지, 이모지를 허용하는지 확인했다.
- [ ] subject를 50자·명령형·마침표 없이 쓴다.
- [ ] body는 72자 wrap, **왜** 를 쓴다.
- [ ] Breaking change는 `!` + `BREAKING CHANGE:` 로 두 번 표기한다.
- [ ] 개인 브랜치에서 wip 커밋을 만들되, PR 전 `rebase -i` 또는 `--autosquash` 로 정리한다.
- [ ] `git commit --fixup=<hash>` 를 써본 적이 있다.
- [ ] 서명 커밋이 설정되어 있다 (`commit.gpgsign true`).
- [ ] 한 커밋 = 한 논리 변경 원칙을 지킨다.

## 더 읽을거리

- [Conventional Commits 1.0.0 공식](https://www.conventionalcommits.org/)
- [commitlint 공식 문서](https://commitlint.js.org/)
- [semantic-release 공식](https://semantic-release.gitbook.io/)
- *How to Write a Git Commit Message* — Chris Beams (50/72 규칙의 원문)
- [gitmoji.dev](https://gitmoji.dev/) — 이모지 매핑 레퍼런스

---

**Next:** [PR 작성법 →](pull-request.md)
