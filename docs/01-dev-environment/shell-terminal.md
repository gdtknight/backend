---
title: 셸과 터미널
description: bash/zsh의 차이, 반드시 익힐 20개 명령어, 파이프라인·프로세스 치환, SSH와 tmux의 기본기
---

# 셸과 터미널

셸은 단순한 "명령어 입력창"이 아닙니다. 셸은 **작은 프로그래밍 언어**이자 **운영체제와 대화하는 표준 인터페이스**입니다. 백엔드 엔지니어가 1년 내내 매일 만지는 도구이며, 프로덕션 장애 새벽 2시에 GUI는 없습니다. 이 페이지는 셸을 "나의 외장 근육"으로 만드는 데 필요한 최소 지식을 정리합니다.

## 왜 이게 중요한가

- **원격 서버에 GUI는 없다.** 프로덕션 디버깅, K8s 파드 진입, DB 점검은 모두 SSH + 셸입니다.
- **자동화는 셸에서 시작된다.** CI 스크립트, Dockerfile `RUN` 라인, Makefile 모두 셸 문법 위에 세워져 있습니다.
- **반복 작업의 비용이 다르다.** 마우스로 5번 클릭할 작업을 셸 파이프라인 한 줄로 줄이면, 하루 100번 반복하는 작업에서 하루 1시간이 돌아옵니다.

## bash vs zsh, 그리고 POSIX

### 셸의 계보

```mermaid
graph LR
    sh[Bourne shell sh<br/>1977] --> bash[bash<br/>1989]
    sh --> ksh[ksh]
    ksh --> zsh[zsh<br/>1990]
    sh --> dash[dash<br/>POSIX 최소]
    bash --> fish[fish<br/>비-POSIX]
```

- **POSIX**: `sh`가 만든 "셸 스크립트 표준". `#!/bin/sh`로 시작하는 스크립트는 POSIX 문법만 써야 합니다.
- **bash**: POSIX를 확장한 Linux의 사실상 표준. CI, Docker 컨테이너 대부분이 bash입니다.
- **zsh**: macOS 기본 셸(10.15 Catalina 이후). 자동 완성·프롬프트 확장이 강력하지만, **스크립트 호환성**은 떨어집니다.

!!! warning "스크립트는 bash로, 대화형은 zsh로"
    개인 머신 대화형 셸로 zsh를 쓰는 건 자유지만, `scripts/deploy.sh` 같은 파일에는 반드시 `#!/usr/bin/env bash` 또는 `#!/bin/sh`를 명시하고 해당 문법만 쓰세요. "내 머신에선 되는데" 중 상당수가 zsh 전용 문법을 스크립트에 섞어서 발생합니다.

### 로딩 순서 — `.bashrc`, `.zshrc`, `.profile`

신입이 "alias를 추가했는데 안 먹는다"고 말할 때 95%는 **로딩 순서를 오해한 경우**입니다.

| 상황 | bash가 읽는 파일 | zsh가 읽는 파일 |
|------|------------------|-----------------|
| 로그인 셸 (SSH 접속, `login`) | `/etc/profile` → `~/.bash_profile` → `~/.bashrc`는 **안 읽음** | `/etc/zprofile` → `~/.zprofile` → `~/.zshrc` |
| 비로그인 대화형 셸 (터미널 새 창) | `~/.bashrc` | `~/.zshrc` |
| 스크립트 (`bash script.sh`) | 아무것도 안 읽음 | 아무것도 안 읽음 |

**실무 팁**: bash 사용자는 `~/.bash_profile`에서 `source ~/.bashrc`를 호출해 두 경우 모두 같은 설정을 쓰도록 통일합니다.

```bash
# ~/.bash_profile
[[ -f ~/.bashrc ]] && source ~/.bashrc
```

## 반드시 익힐 명령어 20개

아래 명령어는 "튜토리얼을 보지 않고 손이 자동으로 치는 수준"까지 올려야 합니다.

### 검색·필터

| 명령어 | 용도 | 실무 예시 |
|--------|------|-----------|
| `grep` | 정규식으로 라인 검색 | `grep -rn "TODO" src/` |
| `sed` | 스트림 편집 (치환·삭제) | `sed -i '' 's/foo/bar/g' file.txt` (macOS는 `-i ''`) |
| `awk` | 필드 단위 처리 | `awk '{print $1,$3}' access.log` |
| `find` | 파일시스템 순회 | `find . -name '*.log' -mtime +7 -delete` |
| `xargs` | stdin → 인자 변환 | `find . -name '*.pyc' \| xargs rm` |
| `cut` | 구분자로 필드 추출 | `cut -d',' -f1,3 data.csv` |
| `sort` / `uniq` | 정렬·중복 제거 | `sort access.log \| uniq -c \| sort -rn` |
| `tr` | 문자 치환·삭제 | `echo "A B C" \| tr ' ' '\n'` |
| `wc` | 라인·단어·바이트 수 | `git ls-files \| wc -l` |

### 파일·텍스트 열람

| 명령어 | 용도 | 실무 예시 |
|--------|------|-----------|
| `less` | 대용량 파일 페이징 | `less huge.log` (`/` 검색, `G` 끝으로) |
| `head` / `tail` | 처음/끝 N줄 | `tail -f app.log` (실시간 팔로우) |
| `tee` | stdout과 파일에 동시 출력 | `make build \| tee build.log` |

### 네트워크·프로세스

| 명령어 | 용도 | 실무 예시 |
|--------|------|-----------|
| `curl` | HTTP 요청 | `curl -sS -X POST -d '{...}' -H 'Content-Type: application/json' $URL` |
| `jq` | JSON 파서·변환기 | `curl ... \| jq '.items[].id'` |
| `ssh` | 원격 접속 | `ssh -J bastion user@internal-host` |
| `rsync` | 증분 복사 | `rsync -avz src/ user@host:/dest/` |
| `lsof` | 열린 파일·소켓 | `lsof -i :8080` (포트 점유 확인) |
| `ss` / `netstat` | 소켓 상태 | `ss -tlnp` (리스닝 TCP) |
| `ps` | 프로세스 목록 | `ps aux \| grep postgres` |
| `tmux` | 터미널 멀티플렉서 | 세션 유지, 다음 섹션 참고 |

!!! tip "grep 대신 ripgrep을 쓰세요"
    `rg`(ripgrep)는 `grep -r`보다 수십 배 빠르고 `.gitignore`를 자동으로 존중합니다. 개인 머신에는 `rg`, 프로덕션 서버에는 기본 `grep`이라고 기억하세요. `fd`(find 대체), `bat`(cat+syntax highlight)도 함께 설치할 가치가 있습니다.

## 파이프라인·리다이렉션·프로세스 치환

### 파이프라인

파이프(`|`)는 앞 명령의 **stdout**을 뒤 명령의 **stdin**으로 연결합니다. 셸의 진짜 힘은 여기서 나옵니다.

```bash
# 최근 1시간 access.log에서 상위 10개 IP
tail -n 10000 access.log \
  | awk '{print $1}' \
  | sort \
  | uniq -c \
  | sort -rn \
  | head -10
```

### 리다이렉션

```bash
command > out.txt        # stdout을 파일로 (덮어쓰기)
command >> out.txt       # stdout을 파일에 append
command 2> err.txt       # stderr만 파일로
command > out.txt 2>&1   # stdout+stderr 모두 같은 파일로
command &> out.txt       # 위와 동일한 bash 축약형
command 2>/dev/null      # stderr 버리기
```

!!! warning "2>&1의 순서에 주의"
    `command 2>&1 > out.txt` 는 stderr가 터미널로 새고, stdout만 파일로 갑니다. **리다이렉션은 왼쪽부터 평가**되기 때문입니다. 정답은 `command > out.txt 2>&1`.

### 프로세스 치환 (`<(...)`, `>(...)`)

파일이 필요한 명령에 "명령의 출력"을 파일처럼 넘기는 bash/zsh 문법입니다.

```bash
# 두 디렉토리의 파일 목록을 diff로 비교
diff <(ls dir1) <(ls dir2)

# 두 API 응답을 비교
diff <(curl -s api1/users | jq -S .) <(curl -s api2/users | jq -S .)
```

## 히스토리를 제대로 쓰기

- <kbd>Ctrl</kbd>+<kbd>R</kbd>: 히스토리 역방향 검색. 여러 번 누르면 다음 매치로.
- `!!`: 직전 명령어. `sudo !!` 는 "어 sudo 빼먹었네"의 구원.
- `!$`: 직전 명령의 마지막 인자. `mkdir foo && cd !$` 패턴.
- `!*`: 직전 명령의 모든 인자.
- <kbd>Ctrl</kbd>+<kbd>A</kbd> / <kbd>Ctrl</kbd>+<kbd>E</kbd>: 라인 처음 / 끝으로 이동.
- <kbd>Alt</kbd>+<kbd>.</kbd>: 직전 명령의 마지막 인자를 현재 라인에 삽입 (반복 호출 가능).

!!! example "실무 사례 — 히스토리 찾기의 차이"
    시니어 A는 "3주 전에 썼던 그 kubectl 명령어"를 `Ctrl+R kubectl exec` 로 3초 만에 찾습니다. 신입 B는 과거 노션 페이지를 뒤져 2분을 씁니다. 이 차이가 장애 대응 타임라인에서 체감되는 차이입니다. `HISTSIZE=10000`, `HISTFILESIZE=20000` 으로 히스토리 크기를 키워 두세요.

## SSH 기본기

### `~/.ssh/config`

`ssh user@host -p 2222 -i ~/.ssh/key` 를 매번 치지 마세요. 설정은 파일에 둡니다.

```ssh-config
# ~/.ssh/config
Host bastion
    HostName bastion.example.com
    User ops
    IdentityFile ~/.ssh/id_ed25519_work

Host internal-*
    ProxyJump bastion
    User appuser
    IdentityFile ~/.ssh/id_ed25519_work
    ForwardAgent yes
```

이제 `ssh internal-db-01` 한 줄로 점프 호스트(bastion)를 거쳐 내부 DB 서버에 붙습니다.

### SSH Agent와 키 포워딩

- `ssh-add ~/.ssh/id_ed25519_work` 로 agent에 키를 올리면, 접속 때마다 passphrase를 묻지 않습니다.
- `ForwardAgent yes` 는 **신뢰할 수 있는 호스트에만** 켜세요. bastion에서 내부 호스트로 점프할 때 쓰이지만, bastion이 침해되면 여러분의 키가 함께 노출됩니다.
- 키는 반드시 **ed25519** (또는 rsa 4096+). DSA·ECDSA·rsa 1024는 지금 만들면 코드 리뷰에서 반려당합니다.

!!! danger "개인 키 형식 — passphrase 없는 키는 금지"
    `ssh-keygen -t ed25519 -C "you@company.com"` 를 **passphrase 없이** 생성하면, 노트북을 분실했을 때 공격자가 즉시 프로덕션에 접근할 수 있습니다. passphrase는 반드시 설정하고, agent로 캐싱하세요.

## tmux 기본기

tmux는 "세션이 유지되는 가상 터미널"입니다. SSH 연결이 끊겨도 세션은 서버에 남고, 나중에 다시 붙을 수 있습니다.

### 세션 / 윈도우 / 페인

```mermaid
graph TD
    session[Session: work] --> win1[Window 0: editor]
    session --> win2[Window 1: server logs]
    session --> win3[Window 2: db shell]
    win2 --> pane1[Pane: app.log]
    win2 --> pane2[Pane: nginx.log]
```

- **Session**: tmux 서버에서 관리되는 최상위 단위. 분리(detach)하고 다시 붙을(attach) 수 있음.
- **Window**: 세션 안의 "탭". 0부터 번호가 매겨짐.
- **Pane**: 윈도우 안의 분할 영역.

### 최소한 외울 키

기본 prefix는 <kbd>Ctrl</kbd>+<kbd>b</kbd>입니다. (많은 사람이 <kbd>Ctrl</kbd>+<kbd>a</kbd>로 바꿉니다.)

| 작업 | 키 |
|------|----|
| 새 세션 시작 | `tmux new -s work` |
| 세션에서 분리 | prefix + `d` |
| 세션 목록 | `tmux ls` |
| 세션에 다시 붙기 | `tmux attach -t work` |
| 새 윈도우 | prefix + `c` |
| 윈도우 이동 | prefix + `n` / `p` / 숫자 |
| 좌우 분할 | prefix + `%` |
| 상하 분할 | prefix + `"` |
| 페인 이동 | prefix + 방향키 |
| 페인 닫기 | `exit` 또는 prefix + `x` |

!!! example "실무 사례 — 장애 대응 중 연결이 끊겼을 때"
    프로덕션 파드에 `kubectl exec`로 들어가 디버깅 중 네트워크가 끊기면, 백그라운드 프로세스가 중단될 수 있습니다. 먼저 `tmux`로 세션을 시작하고 그 안에서 작업하면, 연결이 끊겨도 세션은 살아있어 `tmux attach`로 복귀할 수 있습니다. 로컬에서도 마찬가지로, 장시간 실행되는 테스트·빌드는 tmux 안에서 돌리는 것이 안전합니다.

## 자주 하는 실수

!!! warning "실수 1 — `rm -rf` 를 루트에 가깝게 쓰기"
    `rm -rf $DIR/*` 에서 `$DIR`가 비어 있으면 `rm -rf /*`가 됩니다. 스크립트 상단에 `set -euo pipefail` 을 넣고, 변수 사용 전 `[[ -n "$DIR" ]]` 로 검증하세요.

!!! warning "실수 2 — 파이프 끝의 에러를 놓치기"
    bash의 기본 동작은 파이프라인 마지막 명령의 종료 코드만 봅니다. `set -o pipefail` 로 **중간 명령 실패도 포착**하도록 바꾸세요.

!!! warning "실수 3 — 변수 인용 부호 빠뜨리기"
    ```bash
    file="my file.txt"
    rm $file   # 'my' 와 'file.txt' 두 파일을 지우려 시도 — 재앙
    rm "$file" # 정답
    ```

!!! warning "실수 4 — macOS와 Linux의 유틸 차이를 모른 채 스크립트 공유"
    macOS `sed`는 BSD, Linux는 GNU입니다. `sed -i`의 동작이 달라(`-i ''` 필요) 스크립트가 팀 CI에서 깨집니다. GNU 버전을 `brew install coreutils gnu-sed`로 설치해 이름을 맞추거나, 스크립트에서 `if [[ "$(uname)" == "Darwin" ]]` 분기를 두세요.

## 체크리스트

- [ ] `grep`, `find`, `awk`, `sed`, `xargs`를 **매뉴얼 페이지 없이** 간단한 파이프라인에 결합할 수 있다.
- [ ] `curl | jq` 로 REST API 응답의 특정 필드를 추출할 수 있다.
- [ ] `~/.ssh/config`를 사용해 `ssh <short-alias>` 로 점프 호스트 경유 접속을 설정했다.
- [ ] <kbd>Ctrl</kbd>+<kbd>R</kbd>로 히스토리 검색을 쓰고 있다.
- [ ] 장시간 작업은 `tmux` 세션에서 돌린다.
- [ ] 스크립트 상단에 `set -euo pipefail` 을 기본으로 넣는다.
- [ ] SSH 키는 ed25519이며 passphrase가 설정되어 있다.
- [ ] 프로세스 치환 `<(...)` 으로 두 명령의 출력을 `diff` 해본 적이 있다.

## 더 읽을거리

- `man bash` / `man zsh` — 특히 `EXPANSION` 섹션
- *The Linux Command Line* — William Shotts (PDF 무료 공개)
- *ShellCheck* — `shellcheck script.sh` 로 셸 스크립트 정적 분석 (CI에 포함 권장)
- [explainshell.com](https://explainshell.com/) — 복잡한 명령어를 부위별로 해설

---

**Next:** [에디터와 IDE →](editor.md)
