---
title: Git 내부와 기본기
description: blob/tree/commit/refs의 실제 구조, 필수 명령어 20개, reflog 복구, rebase와 merge의 결정 기준
---

# Git 내부와 기본기

Git을 **"명령어 암기"** 로 배우면 1년이 지나도 `reset --hard` 를 두려워합니다. 반면 **"데이터 모델로서의 Git"** 을 이해하면, 본 적 없는 명령어도 `--help` 만으로 추론할 수 있습니다. 이 페이지는 Git을 "그래프를 조작하는 도구"로 보는 관점을 먼저 세우고, 그 위에 실무 명령어를 쌓습니다.

## 왜 내부 모델을 먼저 배우는가

- **명령어가 하는 일을 예측할 수 있다.** `rebase`가 그래프를 어떻게 바꾸는지, `reset`이 HEAD와 index와 working directory 중 무엇을 바꾸는지 — 모델을 알면 자명합니다.
- **실수를 복구할 수 있다.** 잃어버린 커밋의 거의 전부는 `reflog`로 회수됩니다. 이유는 모델을 이해하면 자연스럽습니다.
- **Git 에러 메시지가 읽힌다.** "detached HEAD", "non-fast-forward", "would be overwritten by merge" 가 무서운 경고가 아니라 **정확한 진단**으로 보입니다.

## Git의 데이터 모델

Git의 핵심은 4가지 객체입니다: **blob, tree, commit, tag**. 그리고 그들을 가리키는 **refs**.

```mermaid
graph TD
    commit[Commit<br/>author, message, parent] -->|points to| tree1[Tree /]
    tree1 -->|entry| blob1[Blob: README.md]
    tree1 -->|entry| tree2[Tree /src]
    tree2 -->|entry| blob2[Blob: main.py]
    tree2 -->|entry| blob3[Blob: utils.py]
    commit -->|parent| prev[Previous Commit]
    HEAD -->|ref| branch[refs/heads/main]
    branch -->|ref| commit
```

- **Blob**: 파일 내용. 파일명을 모름. SHA-1(또는 SHA-256) 해시가 ID.
- **Tree**: 디렉토리. 파일명·모드·blob/tree 참조 목록을 담음.
- **Commit**: `(tree, parent(s), author, committer, message)` 의 스냅샷. 메시지를 빼면 **트리와 부모의 포인터 묶음**.
- **Tag**: 특정 커밋에 이름을 붙인 주석 객체.
- **Ref**: 커밋의 "별명". `refs/heads/main` (브랜치), `refs/tags/v1.0` (태그), `HEAD` (현재 위치).

### 왜 해시 기반인가

각 객체의 ID는 내용의 SHA-1 해시입니다. **같은 내용은 같은 ID**를 가지므로 중복 저장되지 않습니다. 그리고 커밋이 tree와 parent를 포함하므로, 커밋 해시는 **전체 히스토리의 체크섬**이 됩니다. 누군가 과거 커밋을 위조하려 하면 해시가 바뀌고, 뒤따르는 모든 해시가 연쇄적으로 바뀝니다. Git의 무결성 보장은 여기서 나옵니다.

### `.git/` 디렉토리 구조

```text
.git/
├── HEAD               # 현재 체크아웃된 ref 또는 커밋
├── config             # 로컬 설정
├── objects/           # 모든 blob/tree/commit 객체 (해시의 앞 2자로 폴더)
│   ├── 1a/
│   │   └── 2b3c...    # 객체 1a2b3c...
│   └── pack/          # 압축된 패킹 파일
├── refs/
│   ├── heads/         # 로컬 브랜치
│   │   └── main
│   ├── remotes/
│   │   └── origin/main
│   └── tags/
├── logs/              # reflog
│   └── HEAD
└── index              # staging area (바이너리)
```

!!! example "실무 사례 — 해시로 직접 객체 보기"
    ```bash
    git cat-file -t <hash>   # 객체 타입 (blob/tree/commit)
    git cat-file -p <hash>   # 객체 내용을 사람이 읽을 수 있게
    ```
    커밋 해시를 `-p` 하면 tree·parent·message를, tree 해시를 `-p` 하면 디렉토리 목록을 볼 수 있습니다. Git이 단순한 **객체 저장소 + 그래프** 라는 감이 여기서 옵니다.

## 3개의 영역 — working directory, index, repository

```mermaid
graph LR
    wd[Working Directory<br/>실제 파일] -->|git add| idx[Index / Staging Area<br/>다음 커밋 예약]
    idx -->|git commit| repo[Repository<br/>.git/objects]
    repo -->|git checkout| wd
    repo -.->|git reset| idx
    idx -.->|git restore --staged| wd
```

- **Working Directory**: 지금 편집 중인 파일들.
- **Index (Staging Area)**: `git add` 로 **다음 커밋에 포함될 스냅샷**을 예약하는 곳. 바이너리 파일 `.git/index`.
- **Repository**: `.git/objects/` 의 불변 객체 저장소.

각 명령은 이 3개 중 **어디에서 어디로** 바이트를 옮기는지로 이해할 수 있습니다.

| 명령 | working | index | repository |
|------|---------|-------|-----------|
| `git add <file>` | → | ✎ | — |
| `git commit` | — | → | ✎ |
| `git restore <file>` | ✎ | — | → (HEAD → working) |
| `git restore --staged <file>` | — | ✎ | → (HEAD → index) |
| `git reset --soft HEAD^` | — | — | ✎ (HEAD만 이동) |
| `git reset --mixed HEAD^` | — | ✎ | ✎ |
| `git reset --hard HEAD^` | ✎ | ✎ | ✎ |

!!! warning "`reset --hard` 는 working directory까지 덮어씁니다"
    커밋되지 않은 변경을 잃습니다. 대부분의 "되돌리기"는 `--hard` 가 아니라 `--soft` 또는 `git restore`로 충분합니다.

## 필수 명령어 20개

아래는 **매일 또는 매주** 쓰는 명령입니다. 도움말 없이 흐름 속에서 연결해 쓸 수 있어야 합니다.

### 상태 확인·조회

```bash
git status           # 변경 요약
git status -sb       # 짧은 형식 + 브랜치 (alias 추천: gs)
git diff             # 워킹 트리와 index 비교
git diff --cached    # index와 HEAD 비교 (= 커밋될 내용)
git log --oneline --graph --decorate -n 20
git reflog           # HEAD 이동의 전체 기록
```

### 변경 적용·해제

```bash
git add -p <file>    # 헝크(hunk) 단위로 선별 추가 — 신입이 가장 덜 쓰는 기능이자 가장 배워야 할 기능
git restore <file>               # 워킹 트리의 변경 취소 (HEAD로 되돌림)
git restore --staged <file>      # index에서만 내리기
git commit -m "msg"
git commit --amend               # 방금 한 커밋 수정 (push 전에만)
```

### 브랜치·전환

```bash
git branch -vv            # 로컬 브랜치 + 원격 추적 정보
git switch <branch>       # 브랜치 전환 (checkout보다 명확)
git switch -c <new>       # 새 브랜치 생성 + 전환
git checkout <file>       # 특정 파일만 되돌리기 (레거시 호환)
```

### 통합 — merge / rebase / cherry-pick

```bash
git merge <branch>
git rebase <upstream>
git rebase -i HEAD~5      # 최근 5개 커밋 편집 (squash, reword, drop)
git cherry-pick <hash>    # 특정 커밋을 현재 브랜치에 복제
```

### 임시 저장·되돌리기

```bash
git stash                 # 현재 변경을 잠깐 치워두기
git stash pop             # 다시 꺼내기
git revert <hash>         # 해당 커밋의 변경을 취소하는 **새 커밋**을 만듦
git reset --soft HEAD^    # 직전 커밋을 취소하되 변경은 index에 남김
```

### 원격·태그

```bash
git fetch                    # 원격 업데이트 수신 (머지 안 함)
git pull --rebase            # fetch + rebase
git push
git push --force-with-lease  # 안전한 force (다음 경고 참고)
git tag v1.2.3
git tag -s v1.2.3 -m "Release 1.2.3"   # GPG/SSH 서명 태그
```

### 탐색·검색

```bash
git blame <file>             # 라인별 마지막 변경자·커밋
git log -S "functionName"    # 그 문자열이 추가/제거된 커밋
git log -p <file>            # 파일의 변경 내역
git bisect start             # 이진 탐색으로 버그 도입 커밋 찾기
```

!!! tip "`git add -p` 는 코드 리뷰의 시작"
    헝크 단위로 추가하면서 **본인의 diff를 먼저 검토**하게 됩니다. 실수(테스트 코드에 남은 `console.log`, 관련 없는 포맷 변경)를 커밋 전에 잡는 가장 값싼 방법입니다. "PR 전에 diff를 다시 보라"는 조언의 실행 형태입니다.

## `reflog` — 잃어버린 커밋 복구

Git은 **HEAD가 가리키는 모든 이력**을 `.git/logs/HEAD` 에 기록합니다. 이것이 reflog입니다. 기본 보존 기간은 90일(reachable)·30일(unreachable).

```bash
git reflog
# 예시 출력
# d4f2a1c HEAD@{0}: reset: moving to HEAD~2
# 9b7e3f8 HEAD@{1}: commit: feat(auth): add refresh token
# 2a1d5e6 HEAD@{2}: commit: test: add unit tests for auth
```

"실수로 커밋 2개를 reset 했다" → `git reset --hard 9b7e3f8` 또는 `git branch recovered 9b7e3f8`.

### `reflog`가 못 살리는 경우

- `git gc --prune=now --aggressive` 직후 (수동 GC는 흔치 않음)
- 커밋이 한 번도 만들어지지 않은 변경 (commit하지 않고 `reset --hard`한 워킹 트리 변경)
- 90일이 지난 이력

!!! danger "`git push --force` 는 팀원의 reflog에 접근할 수 없게 만듭니다"
    여러분이 force push한 순간, 원격에서 이전 커밋이 접근 불가능해집니다. 팀원이 이미 그 브랜치를 체크아웃했다면 그들의 reflog엔 남지만, 발견이 늦으면 GC될 수 있습니다. 공유 브랜치에 `--force` 는 **거의 금지**, 개인 기능 브랜치에는 **`--force-with-lease`** 를 기본으로.

### `--force-with-lease` 가 하는 일

force push하지만, **원격의 현재 tip이 내가 마지막으로 fetch한 값과 같을 때만** 성공합니다. 그 사이 동료가 push했다면 실패합니다. 이걸 쓰면 동료의 커밋을 실수로 덮어쓸 가능성이 대폭 줄어듭니다.

```bash
git config --global alias.pushf 'push --force-with-lease'
```

## rebase vs merge — 언제 무엇을

```mermaid
gitGraph
   commit id: "A"
   commit id: "B"
   branch feature
   commit id: "C"
   commit id: "D"
   checkout main
   commit id: "E"
   commit id: "F"
```

### merge

main을 feature로 합치거나, feature를 main으로 합치는 **merge commit**을 만듭니다. 히스토리는 그래프가 됩니다.

```bash
git switch feature
git merge main        # feature 안에 main을 통합 (merge commit 생성)
```

**장점**: 비파괴적. 원본 커밋 해시가 보존됨.
**단점**: 그래프가 복잡해져 `git log` 가 읽기 어려워짐.

### rebase

feature의 커밋들을 main의 끝에 **재적용**합니다. 커밋 해시가 **새로 만들어집니다**.

```bash
git switch feature
git rebase main       # feature의 C,D 를 main의 F 위에 재적용
```

**장점**: 선형 히스토리. `git log --oneline` 이 깔끔.
**단점**: 이미 push된 브랜치에서 rebase 하면 동료가 혼란. 커밋 해시가 바뀌므로.

### 결정 기준

| 상황 | 권장 |
|------|------|
| 내 개인 기능 브랜치에 main 최신을 반영 | `rebase` |
| 여러 명이 함께 체크아웃한 브랜치에 main 반영 | `merge` |
| PR을 머지할 때 (팀 정책) | 대체로 **squash merge** 하나의 커밋으로 |
| 릴리스 브랜치를 main에 머지 | `merge --no-ff` (머지 커밋 남겨 릴리스 지점 기록) |
| hotfix를 main·develop에 반영 | `merge` (각각) |

!!! tip "Golden Rule of Rebase"
    **"한 번이라도 다른 사람에게 공유한 커밋은 rebase하지 않는다."**
    Pro Git 책이 반복해서 강조하는 원칙입니다. 내 이름으로 push했지만 **아직 리뷰도 안 들어갔고 누구도 체크아웃하지 않은** 브랜치는 rebase해도 안전. 반면 `main`, `develop`, 공유 feature 브랜치는 절대 불가.

## `git pull` 의 기본 모드를 rebase로 바꿀지

`git pull` 은 기본적으로 `fetch + merge` 입니다. `rebase`로 바꾸면 로컬 커밋이 원격 커밋 뒤로 재정렬됩니다.

```bash
git config --global pull.rebase true
git config --global pull.ff only    # 더 엄격: 빠른 감기 안 되면 실패
```

팀이 선형 히스토리를 선호하면 `rebase true`, 아니면 `merges`. 어느 쪽이든 **한 팀 안에서는 통일**되어야 합니다.

## 자주 하는 실수

!!! warning "실수 1 — 커밋 없이 `reset --hard`"
    스테이지에도 없는 워킹 트리 변경은 reflog에 없습니다. 확신이 서지 않으면 **`git stash`** 로 임시 저장 후 실험하세요.

!!! warning "실수 2 — 공유 브랜치에 `push --force`"
    실수라면 **즉시** 팀 채널에 알리고, 아직 fetch하지 않은 동료에게 `git fetch --prune` 을 미루게 하세요. force push된 브랜치를 그대로 pull하면 히스토리가 꼬입니다.

!!! warning "실수 3 — `git add .` 으로 불필요한 파일 포함"
    `.env`, `node_modules/`, 빌드 산출물이 조용히 들어갑니다. `git add -p` 또는 명시적 파일명을 쓰고, `.gitignore`를 먼저 잘 챙기세요.

!!! warning "실수 4 — 충돌 해결을 `--theirs` 또는 `--ours` 로 무조건 끝내기"
    충돌은 **두 의도가 만난 지점**입니다. 내용을 읽지 않고 한쪽으로 밀면 다른 팀원의 버그 수정이 사라지는 일이 생깁니다. 시간이 걸리더라도 각 덩어리를 읽고 판단하세요.

!!! warning "실수 5 — `amend`로 남의 커밋 수정"
    `git commit --amend` 는 **HEAD 커밋을 대체**합니다. push된 커밋에 amend하면 force push 필요. 공유 브랜치에서는 하지 마세요.

## 체크리스트

- [ ] blob/tree/commit/refs 의 관계를 그림 없이 설명할 수 있다.
- [ ] working / index / repository 영역의 차이를 명령어와 매핑해 설명할 수 있다.
- [ ] `reflog` 로 과거 HEAD 위치를 복구해본 적이 있다.
- [ ] `git add -p` 를 한 주에 한 번 이상 사용한다.
- [ ] `--force` 대신 `--force-with-lease` 를 쓴다.
- [ ] `rebase` 와 `merge` 를 상황에 맞게 골라 쓸 수 있다.
- [ ] `git log -S`, `git blame`, `git bisect` 를 써서 버그 도입 커밋을 추적해봤다.
- [ ] 개인 브랜치를 `rebase -i` 로 정리한 뒤 PR을 올려본 적이 있다.

## 더 읽을거리

- *Pro Git* — Scott Chacon, 특히 **10장 Git Internals**
- *Git from the Bottom Up* — John Wiegley (PDF 무료)
- [Git Source Code](https://github.com/git/git) — `Documentation/technical/` 디렉토리
- `man gitrevisions` — `HEAD^`, `@{u}`, `..`, `...` 같은 revision 문법 정리

---

**Next:** [브랜치 전략 →](branching-strategy.md)
