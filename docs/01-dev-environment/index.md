---
title: 개발 환경과 도구
description: 첫 주 환경 세팅이 향후 3개월 생산성을 좌우하는 이유와, 신입이 반드시 갖춰야 할 도구 지도
---

# 1. 개발 환경과 도구

입사 첫 주에 세팅한 환경은 이후 **최소 3개월, 길게는 1년 이상** 여러분의 손끝 속도를 결정합니다. 에디터 단축키 하나를 외우는 데 드는 30초가 하루 100번 반복되면 연간 수십 시간이 되고, 셸에서 `Ctrl+R` 하나를 못 쓰면 시니어가 같은 작업을 2분 만에 끝낼 때 여러분은 15분을 씁니다.

## 왜 첫 주 환경 세팅이 3개월 생산성을 좌우하는가

신입 시기에 가장 흔한 실수는 **"일단 돌아가니까 나중에 바꾸자"** 입니다. 그러나 개발 환경은 "나중"이 오지 않습니다. 이유는 세 가지입니다.

1. **근육 기억은 하루 단위로 굳는다.** 잘못된 단축키·잘못된 워크플로는 3일이면 습관이 되고, 2주가 지나면 교정 비용이 학습 비용보다 커집니다.
2. **환경 격차는 코드 리뷰에서 드러난다.** 셸에서 `grep -r`을 5초 안에 치는 사람과, GUI 검색창만 쓰는 사람의 디버깅 속도는 10배 차이가 납니다. 시니어는 이 차이를 "감각"으로 잡아냅니다.
3. **환경은 팀과 공유되는 자산이다.** 잘 정리된 `dotfiles`, alias, 셸 설정은 여러분이 퇴사한 뒤에도 팀에 남습니다. 반대로 손에 익지 않은 환경은 온콜 새벽 2시에 여러분을 배신합니다.

!!! abstract "이 챕터의 목표"
    - 셸·에디터·패키지 매니저라는 **3대 도구**를 원리 수준에서 이해한다.
    - 명령어 20개, 단축키 10개를 "찾아보지 않고" 쓸 수 있다.
    - dotfiles를 GitHub에 올려 **어떤 머신에서도 30분 내 복구**할 수 있는 수준으로 만든다.

## 챕터 맵

<div class="grid cards" markdown>

-   :material-console: **셸과 터미널**

    ---

    bash/zsh의 차이, 반드시 익힐 20개 명령어, 파이프라인과 프로세스 치환, SSH·tmux 기본기.

    [:octicons-arrow-right-24: 시작하기](shell-terminal.md)

-   :material-file-code: **에디터와 IDE**

    ---

    VS Code / JetBrains / Neovim 비교, LSP의 원리, 첫 달에 익힐 기능 10개, 단축키 학습 전략.

    [:octicons-arrow-right-24: 시작하기](editor.md)

-   :material-package-variant: **패키지·버전 매니저**

    ---

    언어별 매니저 비교, lock 파일을 커밋해야 하는 이유, asdf/mise 버전 관리, 의존성 추가 전 체크리스트.

    [:octicons-arrow-right-24: 시작하기](package-manager.md)

-   :material-cog: **dotfiles와 생산성**

    ---

    dotfiles 저장 전략, 실용 alias 20개, starship/oh-my-zsh, 시니어의 환경을 벤치마킹하는 법.

    [:octicons-arrow-right-24: 시작하기](dotfiles.md)

</div>

## 이 챕터를 읽기 전에 점검할 것

- [ ] 회사 지급 노트북의 디스크 암호화가 켜져 있는가 (FileVault / BitLocker)
- [ ] SSH 키(ed25519)를 생성하고 GitHub/GitLab에 등록했는가
- [ ] 회사 VPN·프록시 설정을 셸 환경변수(`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY`)로 관리하고 있는가
- [ ] 지급 계정에 **개인 SSH 키가 섞여 있지 않은가** (업무용/개인용 분리)
- [ ] 타이핑 속도가 분당 200타 이상인가 (한영 혼용 기준). 미만이면 먼저 타자 연습을 권장합니다.

!!! warning "자주 하는 실수 — 회사 계정 = 개인 계정"
    업무용 노트북에 개인 GitHub 계정으로 커밋을 남기면, 퇴사 시 이직 회사의 커밋 그래프에 **이전 회사 내부 정보가 남을 수 있습니다**. `~/.gitconfig`의 `user.email`은 **디렉토리별로 분리**하세요. (`[includeIf "gitdir:~/work/"]` 사용)

## 이 챕터를 마친 뒤 기대되는 상태

| 항목 | Before | After |
|------|--------|-------|
| 파일 검색 | GUI 검색창에서 2-3분 | `rg <keyword>` 로 3초 |
| 디렉토리 이동 | `cd ../../../` | `z <project-name>` 한 번 |
| 패키지 설치 | README를 뒤져 `pip install` | 프로젝트 루트에서 `make setup` |
| 새 머신 세팅 | 반나절 | dotfiles 복원 30분 |
| 에디터 내비게이션 | 마우스로 파일 탐색기 클릭 | `Cmd+P` / `Cmd+Shift+O` |

## 더 읽을거리

- *The Missing Semester of Your CS Education* — MIT (무료, 강의 노트 + 비디오)
- *The Linux Command Line* — William Shotts (PDF 무료 공개)
- *Pro Git* — Scott Chacon (다음 챕터의 사전 자료)

---

**Next:** [셸과 터미널 →](shell-terminal.md)
