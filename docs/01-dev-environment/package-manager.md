---
title: 패키지·버전 매니저
description: 언어별 패키지 매니저 비교, lock 파일의 역할, 버전 매니저(asdf/mise), 의존성 추가 전 체크리스트
---

# 패키지·버전 매니저

패키지 매니저는 **의존성과 계약을 맺는 도구**입니다. 신입이 실수로 `^` 범위 업데이트를 눌렀다가 프로덕션을 깨는 일, lock 파일을 커밋하지 않아 동료 CI가 빨갛게 되는 일은 매주 어딘가에서 일어납니다. 이 페이지는 "의존성을 안전하게 다루는 법"을 정리합니다.

## 왜 이게 중요한가

- **재현 가능성이 없으면 디버깅은 미신이 된다.** "내 머신에선 되는데" 문제의 절반은 버전 불일치입니다.
- **의존성은 부채다.** 쉽게 추가되지만 제거하기는 어렵고, 보안 취약점을 타고 조용히 들어옵니다.
- **버전 관리는 팀의 계약이다.** "프로젝트 루트에서 `asdf install` 한 줄로 환경이 맞춰진다"는 합의가 없으면, 신입 온보딩에 이틀이 걸립니다.

## 언어별 패키지 매니저 맵

| 언어 | 메인 매니저 | 현대적 대체 | 비고 |
|------|-------------|-------------|------|
| JavaScript / TypeScript | `npm` (기본) | `pnpm` (권장), `yarn`, `bun` | `pnpm`은 디스크·네트워크 절약 |
| Python | `pip` + `venv` | `uv` (매우 빠름), `poetry`, `pdm` | `uv`는 2024년 이후 사실상 표준으로 이동 중 |
| Go | `go mod` (기본) | 대안 없음 | 언어가 모듈 시스템을 표준으로 가짐 |
| Rust | `cargo` (기본) | 대안 없음 | cargo가 빌드·테스트·lint까지 통합 |
| Java / Kotlin | `Maven`, `Gradle` | 대체 없음 (그 안에서 선택) | Gradle이 빌드 속도, Maven이 선언적 단순함 |
| Ruby | `bundler` + `gem` | — | |
| PHP | `composer` | — | |
| .NET | `dotnet` CLI + NuGet | — | |
| Elixir | `mix` + Hex | — | |

!!! tip "같은 언어라도 "프로젝트가 정한 것"을 따르세요"
    pnpm을 개인적으로 좋아해도, 프로젝트가 npm을 쓰면 npm을 씁니다. 매니저가 섞이면 lock 파일이 두 개가 되고, CI가 어느 쪽을 쓸지 혼란스러워집니다. 팀 합의 없이 매니저를 바꾸지 마세요.

### 언어별 설치 명령 비교 (개발 의존성 추가)

=== "npm/pnpm"
    ```bash
    # 런타임 의존성
    pnpm add express

    # 개발 의존성 (빌드·테스트 전용)
    pnpm add -D vitest

    # 특정 버전 고정
    pnpm add express@4.19.2
    ```

=== "Python (uv)"
    ```bash
    uv add fastapi
    uv add --dev pytest
    uv add "sqlalchemy>=2.0,<3"
    ```

=== "Go"
    ```bash
    go get github.com/go-chi/chi/v5
    go mod tidy  # 안 쓰는 의존성 정리
    ```

=== "Rust"
    ```bash
    cargo add tokio --features full
    cargo add --dev mockall
    ```

## Lock 파일 — 무엇이고 왜 커밋해야 하는가

`package.json` 같은 매니페스트는 **의존성의 범위**를 선언합니다: `"express": "^4.19.0"` 은 "4.x의 최신"을 뜻합니다. 반면 **lock 파일**은 **해상된 구체 버전**과 **전이 의존성 트리**를 고정합니다: `express@4.19.2` 뿐만 아니라 그 아래 `accepts@1.3.8`, `qs@6.11.0` 까지 전부.

```mermaid
graph TD
    pkg[package.json<br/>express: ^4.19.0] -->|해상| resolve{해상 과정}
    resolve -->|lock 없으면| random[매번 다른 패치/마이너 버전]
    resolve -->|lock 있으면| fixed[express@4.19.2<br/>+ 전이 의존성 트리 고정]
```

### 왜 커밋해야 하는가

- **재현 가능한 빌드**: 6개월 전 커밋을 체크아웃해 빌드해도 같은 바이트를 얻습니다.
- **보안**: 의존성 변경이 커밋에 남아 코드 리뷰 대상이 됩니다. 알려진 취약점이 있는 하위 의존성이 **조용히** 들어오는 일을 막습니다.
- **CI와 로컬의 일치**: 동료와 CI가 같은 의존성 그래프를 보게 됩니다.

### 애플리케이션 vs 라이브러리

- **애플리케이션 (서비스·API 서버)**: lock 파일을 **반드시 커밋**. `npm ci`, `pnpm install --frozen-lockfile`, `pip install -r requirements.txt --no-deps` 처럼 **락 모드**로 설치.
- **라이브러리 (다른 프로젝트가 import하는 패키지)**: lock 파일을 **커밋하지 않음**. 라이브러리 사용자가 각자의 버전 범위로 해상하게 두어야 합니다.

!!! danger "lock 파일을 수동으로 편집하지 마세요"
    `package-lock.json` 에서 버전 하나를 손으로 고쳐 충돌을 해소하려는 유혹이 듭니다. 하지만 lock 파일은 **매니저가 계산한 의존성 그래프의 해**이며, 일부만 수정하면 트리가 깨집니다. 충돌 시엔 lock 파일을 지우고 `npm install` / `pnpm install` 로 재생성하세요.

### 락 모드 설치 명령

| 매니저 | 락 모드 명령 | 일반 설치와의 차이 |
|--------|--------------|-------------------|
| npm | `npm ci` | lock 파일과 매니페스트가 다르면 **실패**. `node_modules` 삭제 후 설치. |
| pnpm | `pnpm install --frozen-lockfile` | lock 파일 수정을 금지하고 락 그대로 설치. |
| yarn | `yarn install --immutable` (v2+) | 위와 동일. |
| poetry | `poetry install --no-update` | 락 파일 갱신 없이 설치. |
| uv | `uv sync --locked` | 락 파일 정합성 검증. |

!!! example "실무 사례 — CI는 반드시 락 모드"
    CI에서 `npm install` 을 쓰면, 의존성의 패치 버전이 몰래 올라간 채 빌드가 통과할 수 있습니다. 운이 나쁘면 그 커밋이 배포되고, 다음 재현 빌드에서 문제가 터집니다. CI는 **언제나 `npm ci` / `--frozen-lockfile`** 로 돌리세요.

## 버전 매니저 — 여러 프로젝트를 한 머신에서

실제 업무에서는 프로젝트 A는 Node 18, 프로젝트 B는 Node 20, 학습용 C는 Python 3.12 를 동시에 다루게 됩니다. 시스템 Node/Python을 `apt` / `brew` 로 깔면 금방 한계에 부딪힙니다. **버전 매니저**가 필요합니다.

### 도구 비교

| 도구 | 지원 언어 | 특이점 |
|------|-----------|--------|
| **asdf** | 다언어 (플러그인 기반) | 가장 널리 쓰임. `.tool-versions` 파일 표준. |
| **mise** | 다언어 | asdf 호환, Rust로 작성돼 빠름. 환경변수도 관리. |
| nvm | Node 전용 | 초창기 사실상 표준. 느림. |
| pyenv | Python 전용 | Python만이면 무난. |
| rbenv | Ruby 전용 | — |
| volta | Node 전용 | 빠르지만 단일 언어 |

!!! tip "다언어 환경이라면 asdf 또는 mise"
    신입이 "Python 버전 충돌"을 해결하려고 `brew install python@3.10` 을 반복하다 시스템이 꼬이는 사례가 흔합니다. 애초에 **시스템 패키지 매니저로 언어 런타임을 깔지 마세요**. `asdf` 또는 `mise` 로 통일하면, 프로젝트 루트의 `.tool-versions` 하나로 버전이 자동 전환됩니다.

### `.tool-versions` 예시

```text
# 프로젝트 루트의 .tool-versions
nodejs 20.11.1
python 3.12.2
golang 1.22.1
terraform 1.7.4
```

- 이 파일을 **Git에 커밋**합니다.
- 새 팀원은 `asdf install` 한 줄로 전부 설치.
- `cd` 로 디렉토리에 진입하면 셸이 자동으로 해당 버전을 활성화.

### 왜 시스템 전역 설치는 위험한가

```mermaid
graph TD
    sys[시스템 Python 3.11<br/>brew/apt 관리] --> sysdeps[시스템 도구들이 의존<br/>ansible, aws-cli 등]
    sys --> userpip[pip install -g ...]
    userpip --> conflict[프로젝트별 라이브러리가<br/>시스템 의존성과 충돌]
    conflict --> broken[시스템 도구까지 망가짐]
```

시스템 Python을 건드리면 OS가 딸려 있는 도구들이 망가집니다. macOS·Linux 모두 **"사용자 Python은 버전 매니저로, 시스템 Python은 건드리지 않는다"** 가 황금 법칙입니다.

## 글로벌 설치 vs 프로젝트 로컬

### 원칙: **프로젝트 로컬이 기본**

| 분류 | 예시 | 저장 위치 |
|------|------|-----------|
| 프로젝트 의존성 | 웹 프레임워크, ORM, 테스트 러너 | `node_modules/`, `.venv/`, `vendor/` |
| CLI 도구 (프로젝트 버전에 묶임) | `eslint`, `prettier`, `mypy` | 프로젝트 로컬 (`npx`, `uv run`) |
| 시스템 도구 (개인 생산성) | `ripgrep`, `fzf`, `jq`, `httpie` | 글로벌 (brew/apt) |

!!! warning "린터·포맷터를 글로벌로 설치하지 마세요"
    `npm install -g eslint` 를 쓰면 여러분 머신에 `eslint@9` 가 있고, 프로젝트는 `eslint@8` 을 쓰는 상황이 생깁니다. 에디터가 글로벌을 쓰면 CI와 결과가 달라지고, "내 로컬에선 린트 통과"가 생깁니다. **에디터가 프로젝트 로컬 바이너리를 쓰도록 설정**하세요.

### 실행 방법

=== "npm"
    ```bash
    # 로컬 설치된 CLI를 실행
    pnpm exec eslint .
    # 또는 package.json scripts 필드
    pnpm run lint
    ```

=== "Python"
    ```bash
    uv run pytest
    # 또는 venv 활성화 후
    source .venv/bin/activate && pytest
    ```

=== "Go"
    ```bash
    # 보통 프로젝트 tools.go 패턴 사용
    go run github.com/golangci/golangci-lint/cmd/golangci-lint@v1.56.2 run
    ```

## 의존성 추가 전 체크리스트

새 패키지를 추가하기 전, **다음 6개 질문**에 답하세요. 시니어가 PR 리뷰에서 반드시 묻습니다.

- [ ] **50줄 이하로 직접 구현 가능한가?** (e.g., "UUID 생성"을 위해 `uuid` 라이브러리는 필요하지만, "문자열 앞뒤 공백 제거"를 위해 `left-pad` 수준의 패키지를 넣지 마세요.)
- [ ] **최근 6개월 안에 커밋이 있는가?** 유지되지 않는 라이브러리는 미래의 취약점입니다.
- [ ] **라이선스가 호환되는가?** 승인: MIT, BSD, Apache-2.0, ISC. 검토 필요: MPL-2.0, LGPL, GPL. 회사 정책을 반드시 확인.
- [ ] **전이 의존성 수와 번들 크기 영향?** `bundlephobia.com`, `pnpm why <pkg>`, `npm ls --depth=2` 로 확인.
- [ ] **타입 정의가 있는가?** TS 프로젝트라면 `@types/*` 또는 내장 타입 필수.
- [ ] **대안 라이브러리와 비교해봤는가?** 가장 유명한 것보다 **팀이 이미 쓰는 것**이 우선.

!!! example "실무 사례 — `left-pad` 사건"
    2016년 NPM에서 한 저자가 11줄짜리 `left-pad` 패키지를 unpublish하자, 이 패키지에 전이적으로 의존하던 React, Babel을 포함한 수많은 프로젝트의 빌드가 전 세계적으로 깨졌습니다. 교훈: **11줄 때문에 의존성을 추가하지 마세요.** 유명한 프로젝트의 의존성 목록을 가끔 훑어보면, 직접 구현해도 될 것이 얼마나 많은지 놀라게 됩니다.

!!! danger "타이포스쿼팅(typosquatting) 공격"
    `requests` 대신 `reqeusts`, `lodash` 대신 `lodahs`를 올려 악성 코드를 심는 공격이 매달 발생합니다. 패키지 이름을 **Ctrl+C / Ctrl+V 로 공식 페이지에서 복사**하세요. 직접 타이핑하지 않습니다.

## 버전 범위 문법 — `^`, `~`, 정확 버전

대부분의 매니저가 SemVer(`MAJOR.MINOR.PATCH`)를 따르고 유사한 범위 문법을 씁니다.

| 표기 | 의미 | 허용 범위 예 (`1.2.3` 기준) |
|------|------|---------------------------|
| `1.2.3` | 정확히 그 버전 | `1.2.3` 만 |
| `~1.2.3` | 같은 마이너의 패치 | `>=1.2.3 <1.3.0` |
| `^1.2.3` | 같은 메이저의 마이너·패치 | `>=1.2.3 <2.0.0` |
| `*` / `latest` | 아무거나 | 재앙 |
| `>=1.2.3 <2` | 범위 직접 지정 | — |

!!! warning "`*` / `latest` / `--force` / `--legacy-peer-deps` 금지"
    이 네 가지는 **의존성 그래프의 진실을 흐립니다**. `--force`로 해결한 문제는 런타임까지 미뤄질 뿐입니다. 원인(peer dependency 충돌 등)을 진단하고 해결하세요.

## 보안·유지보수

- **의존성 업데이트 자동화**: Dependabot 또는 Renovate. 매주 PR 검토.
- **Patch**는 CI 통과 후 즉시 머지. **Minor**는 changelog 읽고 2주 내. **Major**는 별도 태스크로.
- **한 번에 하나씩**: 여러 의존성을 한 PR로 업데이트하면 회귀 추적이 어렵습니다.
- **CI에 보안 감사**: `npm audit --audit-level=high`, `pip-audit`, `govulncheck`. **high/critical에서 실패**.
- **분기별 사용처 점검**: `depcheck`, `knip` 같은 도구로 안 쓰는 의존성을 주기적으로 제거.

## 자주 하는 실수

!!! warning "실수 1 — lock 파일을 `.gitignore`에 추가"
    누군가 "lock 파일이 너무 커서" ignore 하자고 제안할 수 있습니다. 거절하세요. 재현 가능한 빌드는 엔지니어링의 기본입니다.

!!! warning "실수 2 — `pnpm install` 대신 `pnpm add`를 CI에서 실행"
    CI는 **설치만** 해야 합니다. `add`는 매니페스트와 lock을 수정합니다. 락 모드로 바꾸세요.

!!! warning "실수 3 — `python -m pip install` 을 시스템 Python에 실행"
    시스템 Python에는 절대 `pip install`하지 마세요. `asdf`·`uv`·`venv` 중 하나를 써서 격리합니다. Debian/Ubuntu는 `PEP 668` 이후 이를 기본으로 막습니다.

!!! warning "실수 4 — "빠른 hotfix" 로 의존성을 latest로 올리기"
    장애 중 의존성을 최신으로 올리지 마세요. 장애 원인과 무관한 변경이 섞이고, 롤백이 어려워집니다. 핫픽스는 **최소 변경** 원칙.

## 체크리스트

- [ ] 프로젝트 루트에 `.tool-versions` (asdf/mise) 또는 동등한 버전 선언이 있고 커밋되어 있다.
- [ ] lock 파일이 커밋되어 있고, CI는 락 모드(`npm ci` / `--frozen-lockfile`)로 설치한다.
- [ ] 린터·포맷터는 **프로젝트 로컬** 의존성이며, 에디터도 그것을 쓰도록 설정했다.
- [ ] Dependabot/Renovate가 활성화되어 있고, 주간 PR 리뷰 루틴이 있다.
- [ ] 의존성 추가 전 6개 질문 체크리스트를 스스로 묻는다.
- [ ] 전이 의존성을 확인하는 명령(`npm ls`, `pnpm why`, `pipdeptree`, `go mod graph`)을 안다.
- [ ] SemVer의 `^`, `~`, 정확 버전 차이를 설명할 수 있다.

## 더 읽을거리

- [Semantic Versioning 2.0.0](https://semver.org/)
- [PEP 668 — Marking Python base environments as "externally managed"](https://peps.python.org/pep-0668/)
- *npm docs — About semantic versioning* / pnpm docs
- *Reproducible Builds* 프로젝트 — [reproducible-builds.org](https://reproducible-builds.org/)

---

**Next:** [dotfiles와 생산성 →](dotfiles.md)
