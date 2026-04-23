---
title: 에디터와 IDE
description: VS Code / JetBrains / Neovim 비교, LSP의 원리, 첫 달에 반드시 익힐 기능 10개와 단축키 학습 전략
---

# 에디터와 IDE

에디터는 **하루에 가장 오래 쓰는 단일 도구**입니다. 하루 8시간, 주 40시간, 연 2000시간. 여기서 5%의 속도 차이는 연간 100시간의 차이로 누적됩니다. 이 페이지는 어떤 에디터를 고를지보다 **어떤 에디터든 시니어 수준으로 쓰는 법**을 다룹니다.

## 왜 이게 중요한가

- **에디터는 사고 속도를 제약한다.** "go-to-definition"을 모르면 파일 탐색기를 뒤지며 호출 관계를 머리로 재구성하게 되고, 읽기 속도 자체가 떨어집니다.
- **에디터 선택보다 숙련도가 중요하다.** VS Code를 3년 쓴 숙련자 > JetBrains를 3개월 쓴 초보. 단, **하나를 오래 쓰는** 것이 전제입니다.
- **팀의 공통 언어가 된다.** 페어 프로그래밍, 라이브 코딩 면접, 화면 공유 디버깅 — 에디터 조작이 어설프면 집중이 흩어집니다.

## VS Code / JetBrains / Neovim 비교

| 항목 | VS Code | JetBrains (IntelliJ / PyCharm / GoLand 등) | Neovim |
|------|---------|--------------------------------------------|--------|
| 무료 여부 | 무료 | 상용 (일부 Community 무료) | 완전 오픈소스 |
| 기본 무게 | 가벼움 (수백 MB) | 무거움 (수 GB 인덱싱) | 매우 가벼움 |
| 기본 통합 | LSP·Git·터미널 내장 | DB·HTTP·프로파일러·리팩터링 최강 | 최소 — 플러그인으로 구성 |
| 리팩터링 깊이 | 중간 (LSP 의존) | **매우 깊음** (언어별 정적 분석) | 중간 (LSP 의존) |
| 단축키 일관성 | 쉬움 | 언어별로 미묘하게 다름 | 완전한 자유 = 완전한 책임 |
| 학습곡선 | 낮음 (~1주) | 중간 (~1개월) | 높음 (~3개월) |
| 원격/컨테이너 개발 | Dev Containers·Remote-SSH 1급 | Remote Development (베타~안정) | 네이티브 (SSH로 그냥 실행) |
| 리소스 소비 | 낮음 | 높음 (RAM 4GB+ 드물지 않음) | 매우 낮음 |
| 추천 대상 | 다언어 백엔드·풀스택·신입 | Java/Kotlin/Python 전문, 레거시 많은 팀 | 터미널·서버 작업이 많은 사람 |

!!! tip "신입에게는 VS Code를 먼저 권합니다"
    이유: (1) 커뮤니티가 가장 크고 문서가 많음, (2) LSP·디버거·Git 기본 제공, (3) 원격 개발(Dev Containers, Remote-SSH)이 가장 매끄러움. JetBrains는 **특정 언어에 집중된 팀**에 합류했을 때 그 팀이 쓰는 것을 따라가는 것이 좋습니다.

!!! warning "Neovim은 "힙해 보여서" 시작하지 마세요"
    Neovim이 빠른 건 **이미 vi 키를 몸에 새긴 사람에게만** 사실입니다. 입사 첫 달에 Neovim을 세팅하면 3주간 생산성이 반토막 납니다. 먼저 VS Code에 Vim 키바인딩 확장을 깔고 `hjkl`, `dd`, `yy`, `/`, `ci(` 같은 30개 동작을 손에 익힌 뒤, 여유가 생겼을 때 옮기는 순서를 권장합니다.

## LSP — 왜 중요한가

LSP(Language Server Protocol)는 **"에디터와 언어 분석기 사이의 표준 프로토콜"**입니다. Microsoft가 VS Code를 위해 만들었고, 지금은 거의 모든 모던 에디터의 기반입니다.

```mermaid
graph LR
    editor[에디터<br/>VS Code / Neovim / ...] <-->|JSON-RPC| ls
    ls[Language Server<br/>gopls / pyright / rust-analyzer / ...] --> parser[파서·타입 체커]
    parser --> index[프로젝트 인덱스]
```

### LSP가 제공하는 것

- **Go to Definition / Type Definition**: 심볼 정의 위치로 점프
- **Find References**: 심볼이 쓰이는 모든 곳을 나열
- **Rename Symbol**: 정의·참조를 원자적으로 함께 변경
- **Hover**: 타입·도큐멘트 인라인 표시
- **Diagnostics**: 저장·입력 중 실시간 에러
- **Code Actions**: import 추가, 변수 추출, 함수 시그니처 변경 등 퀵픽스
- **Formatting / Organize Imports**: 포맷터와 연동

### 왜 이게 혁명인가

LSP 이전에는 각 에디터가 **언어마다 자체 지원**을 구현해야 했습니다. VS Code가 Go를 지원하려면 Go용 플러그인을, Neovim도 따로, Emacs도 따로. LSP 이후엔 **Go 팀이 `gopls` 하나만 만들면** 모든 LSP 클라이언트에서 동일한 Go 지원이 됩니다.

!!! example "실무 사례 — LSP 로그로 문제 진단"
    "VS Code에서 Python 자동완성이 안 된다"는 신고의 70%는 LSP 레벨의 문제입니다. (가상환경 인터프리터 미지정, `pyright` 크래시, `settings.json`의 `python.analysis.typeCheckingMode` 설정 등.) 출력 패널 → "Language Server" 로그를 **먼저** 보는 습관이 시간을 아낍니다.

## 첫 달에 반드시 익힐 기능 10개

아래 10개는 에디터를 바꿔도 이름과 단축키만 달라질 뿐 **어디에나 있습니다**. 하나라도 놓치면 매일 20분씩 손해입니다.

| # | 기능 | 왜 중요한가 | VS Code 기본 | JetBrains 기본 |
|---|------|-------------|--------------|---------------|
| 1 | Symbol Search (파일 내) | 함수·클래스 빠른 점프 | `Cmd+Shift+O` | `Cmd+F12` |
| 2 | Global Symbol Search | 프로젝트 전체 심볼 | `Cmd+T` | `Cmd+O` |
| 3 | Go to Definition | 정의 위치로 | `F12` / `Cmd+Click` | `Cmd+Click` |
| 4 | Find References | 호출자 목록 | `Shift+F12` | `Cmd+Option+F7` |
| 5 | Rename Symbol | 안전한 이름 변경 | `F2` | `Shift+F6` |
| 6 | Multi-cursor | 동시 편집 | `Cmd+D` (다음 매치) | `Option+J` (다음 매치) |
| 7 | Debugger Breakpoint | `print` 없이 디버깅 | `F9` / 게이지 클릭 | `Cmd+F8` |
| 8 | Git Blame (라인별) | "누가·왜" 추적 | GitLens 확장 | 기본 내장 `Annotate` |
| 9 | Quick Fix / Code Action | import·extract·rename | `Cmd+.` | `Option+Enter` |
| 10 | TODO / FIXME Navigation | 미완 작업 추적 | Todo Tree 확장 | `View > Tool Windows > TODO` |

### 각 기능이 해결하는 문제

1. **Symbol Search (파일 내)**: 한 파일 안의 `validateUser` 함수로 점프. 스크롤하지 마세요.
2. **Global Symbol Search**: 프로젝트 전체에서 `User` 타입 정의로 점프. 파일명을 몰라도 됩니다.
3. **Go to Definition**: 호출하는 함수의 구현체로 즉시 이동. 이게 안 되면 코드 읽는 속도가 절반입니다.
4. **Find References**: 이 함수를 바꾸면 어디에 영향이 가는가? 리팩터링의 시작점.
5. **Rename Symbol**: 문자열 치환(`sed -i 's/foo/bar/'`)이 아니라 **심볼 수준 변경**. 주석·문자열은 건드리지 않고 참조만 바꿉니다.
6. **Multi-cursor**: 반복 편집을 한 번에. 정규식으로 바꿀 일이면 Find/Replace가 낫고, 시각적으로 바꿀 일이면 멀티커서가 낫습니다.
7. **Debugger Breakpoint**: `print` 디버깅은 신입의 표식입니다. 조건부 브레이크포인트(`i > 100`)와 로그 포인트도 익히세요.
8. **Git Blame**: "이 이상한 코드는 왜 있지?"의 답은 대부분 커밋 메시지에 있습니다.
9. **Quick Fix**: 빨간 줄에 커서를 두고 한 키. import 추가, 타입 주석 삽입, 변수 추출 — 에디터가 제안해 줍니다.
10. **TODO Navigation**: `TODO`, `FIXME`, `HACK` 주석을 프로젝트 전체에서 한 번에 훑어봅니다. 스프린트 회고 때 유용합니다.

!!! abstract "요약 — 10개 기능의 본질"
    이 10개는 결국 **"코드를 텍스트가 아니라 심볼 그래프로 다루는 능력"**입니다. 문자열 검색(`Cmd+F`)에 의존하는 동안은 코드 베이스가 커질수록 손이 느려집니다. 반면 심볼 기반 검색은 코드 규모가 10배가 돼도 같은 속도로 탐색할 수 있습니다.

## 단축키 학습 전략

### 3-7-20 규칙

- **첫 3일**: "현재 에디터의 치트시트" PDF를 출력해 옆에 두기. 의도적으로 마우스를 **안 씁니다**.
- **첫 1주**: 위 10개 기능의 단축키만 고정 연습.
- **첫 3주**: 새로 쓰는 기능은 **반드시 단축키로**. Command Palette(`Cmd+Shift+P`)로 기능 이름을 검색하면 단축키가 옆에 표시됩니다. 그걸 외우세요.

### Command Palette를 우선 써라

모든 주요 에디터는 **명령 팔레트**를 가지고 있습니다(VS Code `Cmd+Shift+P`, JetBrains `Cmd+Shift+A`). 단축키를 외우기 전, 기능 이름을 검색해 실행하는 습관부터 들이세요. 그러면 "이런 기능도 있었네" 식의 발견이 매일 일어납니다.

### 키맵 동기화

- VS Code: `Settings Sync` 내장 — GitHub 계정으로 설정·확장 동기화
- JetBrains: `Settings Repository` (Git 저장소)
- Neovim: dotfiles 저장소

!!! tip "내 단축키를 노트에 적는 순간 학습이 정체된다"
    외운 단축키는 **근육 기억**이 돼야 합니다. 노트에 "아 맞다 Go to Definition은 F12였지" 하고 확인하는 단계가 오래 가면, 손이 먼저 움직이지 않습니다. **7일 동안 노트 없이 사용 → 막히면 Command Palette로 검색 → 한 번 보고 다시 외움** 의 사이클로 굳히세요.

## 에디터 세팅의 최소 스펙

어떤 에디터든 아래는 **첫 주에** 세팅해야 합니다.

- **LSP 언어 서버 설치**: 프로젝트 주 언어에 맞게.
- **포맷터 on save**: `format_on_save = true`. 포맷은 리뷰 토론 대상이 아닙니다.
- **린터 on save**: ESLint, ruff, golangci-lint 등. CI와 동일한 규칙으로.
- **EditorConfig 존중**: `.editorconfig` 파일이 있다면 플러그인을 설치해 자동 반영.
- **Trim trailing whitespace / ensure final newline**: Git diff 노이즈를 줄입니다.
- **탭 vs 스페이스**: 프로젝트 규칙을 따르세요. 개인 취향이 개입될 여지 없음.
- **글꼴**: 등폭 + 리가처(Fira Code, JetBrains Mono 등) 권장. 한글 포함 시 `Noto Sans Mono CJK KR`.

### `.editorconfig` 예시

```ini
# .editorconfig
root = true

[*]
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
charset = utf-8
indent_style = space
indent_size = 2

[*.{go,py}]
indent_size = 4

[Makefile]
indent_style = tab
```

## 원격·컨테이너 개발

### Dev Containers

회사 프로젝트 대부분은 **특정 OS·특정 DB 버전**에 의존합니다. "내 맥북에선 되는데" 문제를 없애는 표준은 **Dev Container**입니다.

```json
// .devcontainer/devcontainer.json
{
  "name": "backend-dev",
  "image": "mcr.microsoft.com/devcontainers/go:1.22",
  "features": {
    "ghcr.io/devcontainers/features/docker-in-docker:2": {},
    "ghcr.io/devcontainers/features/postgresql:1": {}
  },
  "forwardPorts": [8080, 5432],
  "postCreateCommand": "make setup"
}
```

신입 머신에서도 `Reopen in Container` 한 번이면 팀 표준 환경이 재현됩니다.

### Remote-SSH / JetBrains Gateway

- **VS Code Remote-SSH**: `~/.ssh/config`의 호스트를 그대로 선택해 원격 머신에서 에디터가 실행됨.
- **JetBrains Gateway**: 원격에서 IDE 백엔드를 실행하고 로컬에 얇은 UI만. 메모리 큰 작업 유용.

!!! danger "원격 개발에서 로컬 시크릿 유출 주의"
    `settings.json`이나 워크스페이스 파일에 API 키를 넣고 Remote-SSH로 열면, 그 파일이 원격 서버의 디스크에 저장됩니다. 원격 머신을 다른 사람과 공유한다면 심각한 보안 사고입니다. **시크릿은 항상 환경 변수나 시크릿 매니저에**.

## 디버거를 print보다 먼저

"print 디버깅으로 충분하다" 는 신입의 가장 흔한 변명입니다. 간단한 버그엔 확실히 빠릅니다. 그러나 실전 백엔드 버그의 대부분은 다음 중 하나입니다.

- **여러 값의 상호작용**으로 발생. 한 변수만 찍어봐선 안 보임.
- **조건부 재현**. 1000번 중 1번만 발생. print를 매번 찍으면 로그가 쓸려나감.
- **타이밍 관련**. 비동기·스레드 경합. print 자체가 타이밍을 바꿔 재현 불가로 만듦.

디버거가 해결하는 것:

- **조건부 브레이크포인트**: `i > 100 && user.role == "admin"` 일 때만 멈춤.
- **로그 포인트**: 코드 수정 없이 브레이크포인트 위치에 로그 출력.
- **watch expression**: 특정 변수·표현식을 매 스텝마다 관찰.
- **call stack 탐색**: 현재 프레임의 호출자를 거슬러 올라가며 로컬 변수 확인.
- **원격 디버깅**: 원격 서버·컨테이너의 프로세스에 디버거 붙이기 (Python `debugpy`, Node `--inspect-brk`, Go `dlv`, Java JDWP 등).

!!! tip "프로덕션 디버깅의 윤리"
    프로덕션 프로세스에 직접 디버거를 붙이는 건 **성능 영향과 스레드 블록**을 수반합니다. 가능한 **복제 환경(staging, 로컬 재현)** 에서 디버깅하고, 불가피하게 프로덕션에 붙일 때는 팀에 사전 고지하고 롤백·회복 계획을 준비하세요.

## IDE 설정의 팀 공유

### 커밋해야 하는 것

- `.editorconfig` — 모든 에디터가 읽는 기본 포맷 규칙.
- `.vscode/extensions.json` — 이 프로젝트에 권장되는 확장 목록. 신규 팀원이 자동으로 제안받음.
- `.vscode/launch.json` — 디버거 설정. "F5 하나로 서버 + 디버거" 가 되면 온보딩이 빨라짐.
- `.vscode/tasks.json` — 빌드·테스트 태스크.
- JetBrains의 `.idea/runConfigurations/`, `.idea/codeStyles/` — 실행 구성과 코드 스타일.

### 커밋하지 말 것

- 개인 단축키 매핑(`keybindings.json`), 테마, UI 상태.
- 로컬 머신 경로가 박힌 설정.
- `.idea/workspace.xml` 같은 사용자별 상태 파일.

!!! warning "`.idea` 전체를 `.gitignore` 에 넣지 마세요"
    JetBrains 프로젝트에서 `.idea` 디렉토리를 통째로 무시하는 관행이 있지만, 이는 **팀 공유 설정까지 함께 버리는** 실수입니다. JetBrains 공식 가이드는 `.idea/` 안에서 **공유 대상**과 **개인 대상**을 세분화해 `.gitignore` 하는 것을 권합니다 (`workspace.xml`, `tasks.xml`, `shelf/` 등만 무시).

## 에디터 성능 문제 진단

"에디터가 느려요" 문제는 대부분 **무거운 확장**이나 **인덱싱 중 대형 파일** 때문입니다.

### 체크 순서

1. **프로세스 CPU·메모리 확인**: `htop`, `top`, Activity Monitor. 에디터 자체보다 **Language Server 프로세스**가 주범인 경우가 많음.
2. **확장 비활성화로 이분 탐색**: VS Code는 `--disable-extensions` 로 임시 비활성화. 한 번에 반씩 꺼보며 범인 찾기.
3. **로그 파일 열람**: VS Code `Developer: Show Logs`, JetBrains `Help > Show Log in Finder`.
4. **인덱스 제외 경로 설정**: `files.watcherExclude`, `search.exclude` 에 `node_modules`, `dist`, `.venv`, `target` 등 무거운 디렉토리 추가.
5. **대용량 파일 열람 금지**: 100MB 넘는 로그는 `less` 로 보세요. 에디터는 곧 멈춥니다.

### 권장 제외 패턴 (VS Code)

```json
{
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/.venv/**": true,
    "**/dist/**": true,
    "**/target/**": true,
    "**/.git/objects/**": true
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/*.lock": true,
    "**/pnpm-lock.yaml": true
  }
}
```

## 자주 하는 실수

!!! warning "실수 1 — "파일 탐색기에서 클릭"만 쓴다"
    파일명을 알고 있다면 `Cmd+P` 로 즉시 열세요. 심볼로 찾는다면 `Cmd+T`. 탐색기 트리를 매번 여는 건 하루 20분을 버리는 습관입니다.

!!! warning "실수 2 — 포맷팅을 수동으로 한다"
    "저장 전에 포맷 키 누르기"가 습관이면 잊는 순간이 반드시 옵니다. `formatOnSave`를 켜고, 프로젝트 포맷터(Prettier/Black/gofmt)를 CI와 일치시키세요.

!!! warning "실수 3 — 확장을 30개 이상 깐다"
    확장은 가능한 한 적게. 매 확장이 부팅 시간과 CPU를 씁니다. "설치는 했지만 한 달에 한 번도 안 쓰는" 확장은 삭제가 원칙. 프로필 기능(VS Code Profiles)으로 언어별 분리도 유용.

!!! warning "실수 4 — 작업 공간마다 `user` 레벨 설정을 바꾼다"
    프로젝트별 규칙은 `.vscode/settings.json` 같은 **워크스페이스 설정**에 넣고 커밋하세요. 사용자 전역 설정을 고치면 다른 프로젝트가 망가집니다.

## 체크리스트

- [ ] 10개 필수 기능의 단축키를 노트 없이 사용할 수 있다.
- [ ] 저장 시 자동 포맷팅·린팅이 켜져 있고 CI 규칙과 일치한다.
- [ ] `Cmd+P` / `Cmd+T` / `Cmd+Shift+P`(또는 JetBrains `Cmd+Shift+A`)가 손에 붙었다.
- [ ] 프로젝트 루트에 `.editorconfig` 또는 동등한 포맷 규칙이 존재한다.
- [ ] 디버거에서 브레이크포인트·조건부 브레이크·로그 포인트를 써 본 적이 있다.
- [ ] Rename Symbol로 리팩터링을 해봤고, 왜 문자열 치환보다 안전한지 설명할 수 있다.
- [ ] 에디터 설정을 Git 또는 Settings Sync로 백업하고 있다.

## 더 읽을거리

- VS Code 공식 문서: `Tips and Tricks` 섹션
- JetBrains: 각 제품별 *Productivity Guide* (메뉴 `Help > Productivity Guide`)
- *Practical Vim* — Drew Neil (Vim/Neovim 지망자)
- [Language Server Protocol 공식 스펙](https://microsoft.github.io/language-server-protocol/) — LSP 동작 원리를 깊게 알고 싶다면

---

**Next:** [패키지·버전 매니저 →](package-manager.md)
