---
title: dotfiles와 생산성
description: dotfiles 저장 전략, 실용 alias 20개, starship/oh-my-zsh, 시니어의 환경을 벤치마킹하는 법
---

# dotfiles와 생산성

dotfiles는 여러분의 **머릿속 작업 방식을 외부화한 저장소**입니다. 새 노트북을 받거나, 임시로 쓰는 서버에 붙거나, 팀원에게 환경 일부를 공유할 때 — dotfiles가 잘 관리되어 있으면 30분이면 끝나고, 아니면 반나절이 증발합니다.

## 왜 이게 중요한가

- **재현성**: "내 환경은 이런 모습"을 Git 한 줄로 재현.
- **자기 문서화**: `.zshrc`, `.gitconfig`, `.vimrc`는 내가 개발자로서 축적한 팁의 캐시입니다.
- **팀 표준의 개인화**: 팀 표준은 팀 repo에, 개인 취향은 개인 dotfiles에. 분리가 깔끔해야 합니다.
- **온콜 생존율**: 새벽 2시에 임시 jumpbox에서 작업할 때, `curl .../install.sh | bash` 한 줄로 손에 익은 alias가 따라옵니다.

## dotfiles 저장 전략

### 패턴 1: **GitHub public repo + 심볼릭 링크 스크립트** (가장 단순)

개인 GitHub 에 `dotfiles` 라는 public repo를 만들고, 홈 디렉토리의 설정 파일을 심볼릭 링크로 연결합니다.

```bash
~/dotfiles/
├── .zshrc
├── .bashrc
├── .gitconfig
├── .vimrc
├── .tmux.conf
└── install.sh      # 심볼릭 링크 생성 스크립트
```

`install.sh` 예:

```bash
#!/usr/bin/env bash
set -euo pipefail

DOTFILES="$HOME/dotfiles"
for f in .zshrc .bashrc .gitconfig .vimrc .tmux.conf; do
    [[ -e "$HOME/$f" && ! -L "$HOME/$f" ]] && mv "$HOME/$f" "$HOME/$f.backup"
    ln -sf "$DOTFILES/$f" "$HOME/$f"
done
```

### 패턴 2: **chezmoi / stow / yadm** (템플릿·시크릿 분리)

수동 심볼릭 링크의 한계는 **"머신마다 다른 설정"**입니다. 회사 맥북과 개인 데스크톱이 다른 이메일을 써야 할 때, 템플릿 엔진이 있는 도구가 유용합니다.

| 도구 | 접근 방식 | 장점 | 추천 대상 |
|------|-----------|------|-----------|
| **chezmoi** | Go CLI, Jinja/Go 템플릿 | 머신별 분기·시크릿 암호화 내장 | 여러 머신 동기화·비밀 관리가 필요한 사람 |
| **stow** | GNU Stow, 단순 심볼릭 링크 | 배우기 10분 | 파일 수가 적고 템플릿 불필요 |
| **yadm** | Git 래퍼 | 홈 디렉토리 자체를 Git repo처럼 | Git에 익숙하고 심볼릭 링크 싫은 사람 |

!!! tip "복잡한 도구부터 시작하지 마세요"
    신입 시기엔 **패턴 1 (symlink 스크립트)** 로 충분합니다. 6개월 쓰다가 "머신별 분기"나 "시크릿 관리"가 실제로 필요해질 때 chezmoi로 옮기세요. 먼저 도구를 배우고 나중에 컨텐츠를 채우는 순서는 대부분 실패합니다.

### 저장소 공개 여부

- **Public**: 다른 사람에게 참고가 됨. 시니어들이 서로 훔쳐보는 재료.
- **Private**: 회사 관련 정보(사내 호스트명, 사내 URL, 내부 인증서)가 들어가면 반드시 private.

!!! danger "시크릿을 dotfiles에 커밋하지 마세요"
    `~/.aws/credentials`, `~/.ssh/id_*`, `.env` 파일은 **절대** dotfiles repo에 넣지 않습니다. 토큰이 공개된 순간이 사고의 시작입니다. 시크릿은 1Password, macOS Keychain, `age`/`sops` 같은 암호화 도구로 별도 관리하세요. pre-commit에 `gitleaks` 를 설치해 실수를 차단합니다.

## 실용 alias 20개

쓰면 손이 기억하고, 안 쓰면 잊힙니다. 아래는 **여러 시니어의 dotfiles에서 반복적으로 등장하는** alias의 예입니다. 이름은 팀 공유 환경을 쓸 경우 다른 사람과 겹치지 않게 조정하세요.

```bash
# Git — 가장 자주 쓰는 서브 명령을 줄입니다
alias gs='git status -sb'
alias gd='git diff'
alias gdc='git diff --cached'
alias ga='git add'
alias gap='git add -p'
alias gc='git commit'
alias gcm='git commit -m'
alias gp='git push'
alias gl='git log --oneline --graph --decorate -n 20'
alias gco='git checkout'
alias gsw='git switch'
alias gsl='git stash list'

# ls/디렉토리
alias ll='ls -alh'
alias la='ls -A'
alias ..='cd ..'
alias ...='cd ../..'

# 안전장치 (덮어쓰기·삭제 확인)
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

# 도구 축약
alias k='kubectl'
alias tf='terraform'
alias d='docker'
alias dc='docker compose'

# JSON·HTTP
alias jqc='jq -C'   # 색깔 유지

# 네트워크
alias myip='curl -s https://ifconfig.me'
alias ports='lsof -i -P -n | grep LISTEN'
```

!!! warning "`rm -i` 는 시니어에겐 거슬립니다"
    팀 서버·컨테이너에서 공용 환경에 `alias rm='rm -i'` 를 강제하면 자동화 스크립트가 막힙니다. alias는 **개인 dotfiles 한정**으로 유지하고, 스크립트에선 `command rm` 또는 `\rm` 으로 원본을 쓰세요.

### Git alias는 `.gitconfig`에도 둘 수 있습니다

```ini
# ~/.gitconfig
[alias]
    st = status -sb
    lg = log --oneline --graph --decorate -n 20
    undo = reset --soft HEAD^
    amend = commit --amend --no-edit
    pushf = push --force-with-lease
```

`git lg` 로 호출합니다. `push --force` 대신 `--force-with-lease`를 쓰는 이유는 [커밋 컨벤션·PR 페이지](../02-git-collaboration/commit-convention.md)에서 다룹니다.

## 프롬프트 — starship vs oh-my-zsh vs 순정

### starship

- **크로스 셸**: bash/zsh/fish 모두 동일 프롬프트.
- **빠름**: Rust로 작성, 지연이 거의 없음.
- **선언적 설정**: `~/.config/starship.toml` 하나.

```toml
# ~/.config/starship.toml
add_newline = true
[git_branch]
symbol = " "
[kubernetes]
disabled = false
format = 'on [$symbol$context( \($namespace\))]($style) '
```

### oh-my-zsh / prezto

- zsh 전용 프레임워크. 플러그인·테마가 풍부.
- **단점**: 기본 로드 플러그인이 많아 **쉘 시작이 느려집니다** (500ms 이상도 흔함). 꼭 필요한 것만 활성화.

### 순정 `PS1`

- 셸 시작 속도 최우선이라면 직접 작성.
- 단점: git 상태, K8s 컨텍스트 표시를 직접 구현해야 함.

!!! tip "프롬프트에 반드시 있어야 할 정보"
    - **현재 디렉토리** (짧게 요약, 긴 경로는 끝 2단계만)
    - **Git 브랜치와 dirty 상태**
    - **현재 쿠버네티스 컨텍스트/네임스페이스** — 실수 방지용으로 매우 중요
    - **AWS/GCP 프로파일** (해당되는 경우)
    - **종료 코드 표시** — 직전 명령이 실패했을 때 색깔로 표시
    - **현재 셸의 virtualenv / nvm 버전** — 버전 매니저와 연동

!!! danger "프롬프트에 시크릿을 넣지 마세요"
    환경변수의 토큰·비번을 프롬프트에 표시하는 실수는 **화면 공유 시 바로 유출**됩니다. 특히 `$DATABASE_URL`, `$AWS_SECRET_ACCESS_KEY` 류.

## 셸 시작 속도 측정

`.zshrc`/`.bashrc`가 100줄을 넘으면 한 번쯤 측정해 보세요.

```bash
# zsh
time zsh -i -c exit

# bash
time bash -i -c exit
```

- **건강한 수준**: 200ms 이하.
- **느림**: 500ms+. 플러그인·완성 스크립트가 의심.
- `zsh -xv` 로 어디서 시간이 드는지 추적.

!!! example "실무 사례 — 400개의 파일이 500ms를 만든다"
    `nvm.sh`는 로드만 400ms가 걸립니다. `asdf` 도 플러그인이 많으면 느려집니다. 대안으로 `fnm`(Rust 제작), `mise` 같은 빠른 구현으로 옮기거나, **lazy-load** 패턴으로 필요할 때만 로드하도록 바꿉니다.

## 환경변수 관리

- **민감한 값**은 절대 평문으로 `.zshrc`에 넣지 말 것. `keychain`, `1Password CLI`, `sops` 사용.
- **프로젝트별 변수**는 `.envrc` + [direnv](https://direnv.net/) 조합이 깔끔합니다.

```bash
# 프로젝트 루트의 .envrc
export DATABASE_URL="postgres://localhost:5432/dev"
export LOG_LEVEL="debug"
use asdf  # .tool-versions 자동 적용
```

첫 사용 시 `direnv allow` 로 해당 디렉토리를 허용합니다. `cd` 만으로 변수가 자동 로드·언로드됩니다.

## 시니어의 환경을 "훔쳐보는" 법

신입이 가장 빠르게 성장하는 방법은 **잘하는 사람의 작업 화면을 반복해서 보는 것**입니다.

### 1. GitHub에서 `dotfiles` 라는 repo 이름으로 검색

- 저장소 수만 단위. 같은 스택을 쓰는 시니어의 `.zshrc`, `.gitconfig`를 수십 개 훑어볼 수 있습니다.
- 팀 내 시니어에게 "dotfiles를 공개하시나요?" 물어보는 것도 예의 바른 접근. 대부분 좋아합니다.

### 2. 페어 프로그래밍·라이브 코딩 때 관찰

- 단축키·명령어를 메모하세요. 집에 돌아가 흉내 내 봅니다.
- "왜 이 명령어를 선택하셨어요?" 가 좋은 질문. 시니어의 머릿속 모델이 드러납니다.

### 3. [Awesome Dotfiles](https://github.com/webpro/awesome-dotfiles) 등 큐레이션 목록

- 유명 엔지니어의 dotfiles가 한 자리에 모여 있음.
- 그대로 복사하지 말고 **한 덩어리씩 이해하며 가져옵니다**. 출처를 이해하지 못한 설정은 나중에 문제가 됩니다.

### 4. 사내 문서·온보딩 채널의 "추천 설정"

- 팀마다 권장 `.gitconfig`, CI 공유 `.editorconfig` 등이 있습니다. 먼저 팀 표준을 파악하고 개인 취향은 그 위에 얹으세요.

!!! abstract "3개월 루틴"
    1. **1개월차**: 팀 표준 설정을 그대로 복사해서 씀.
    2. **2개월차**: 개인 dotfiles repo를 만들고, 팀 표준 위에 alias 10개·함수 3개를 얹음.
    3. **3개월차**: 새 머신에서 `curl .../install.sh | bash` 한 줄로 복원되는지 검증.

## 자주 하는 실수

!!! warning "실수 1 — 한 번에 모든 것을 세팅하려 함"
    처음부터 chezmoi + starship + fzf + zoxide + oh-my-zsh + tmux-plugins를 한꺼번에 깔면, 무엇이 어디서 꼬이는지 모릅니다. **한 주에 하나씩** 도구를 추가하고, 각 도구가 왜 필요한지 설명할 수 있을 때까지 깊이 씁니다.

!!! warning "실수 2 — 남의 dotfiles를 통째로 복사"
    "유명한 A씨 dotfiles"를 전체 복사하면, **내가 쓰지 않는 alias**가 tab 완성에 나와 혼란을 줍니다. 복사는 단편으로. 그리고 반드시 주석으로 출처를 남기세요.

!!! warning "실수 3 — dotfiles를 한 번 만들고 방치"
    배운 것은 dotfiles로 커밋하세요. 매주 `gs`, `gdc` 로 `dotfiles` repo에 커밋이 남는 것이 건강한 신호입니다.

!!! warning "실수 4 — 팀 표준을 개인 dotfiles로 덮어쓰기"
    팀이 `EditorConfig`로 indent를 탭으로 정했는데 개인 `.vimrc`에서 `expandtab` 을 켜면 매번 커밋 diff가 지저분해집니다. **프로젝트 설정이 개인 취향보다 우선**합니다.

## 체크리스트

- [ ] 개인 `dotfiles` 저장소가 Git에 있고, `install.sh` 로 30분 내 복원 가능하다.
- [ ] `.zshrc` / `.bashrc` 에 시크릿·토큰이 **없다**.
- [ ] `.gitconfig` 의 `user.email` 이 회사/개인을 분리한다 (`includeIf` 사용).
- [ ] 프로젝트별 환경변수를 `direnv` 또는 동등한 방법으로 관리한다.
- [ ] 쉘 시작 시간을 측정해 본 적이 있다 (`time zsh -i -c exit`).
- [ ] 프롬프트에 git 브랜치·K8s 컨텍스트·종료 코드가 표시된다.
- [ ] pre-commit 훅에 `gitleaks` 같은 시크릿 스캐너를 걸어 두었다.
- [ ] 최근 한 달 내 dotfiles repo에 커밋이 하나 이상 있다.

## 더 읽을거리

- [GitHub Does Dotfiles](https://dotfiles.github.io/) — 관리 방식 개요
- [chezmoi 공식 문서](https://www.chezmoi.io/)
- [direnv 공식 문서](https://direnv.net/)
- [Starship Prompt 공식](https://starship.rs/)
- *Mastering Vim Quickly* — Jovica Ilic (vim 설정 최소화 전략)

---

**이 챕터를 마치며.** 첫 주에 잡은 환경은 3개월 생산성의 바닥을 올립니다. 다음은 팀 협업의 공용 언어인 Git입니다.

**Next:** [2장 — Git과 협업 →](../02-git-collaboration/index.md)
