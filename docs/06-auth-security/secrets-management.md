---
title: 시크릿 관리
description: 환경 변수의 한계, 시크릿 매니저, 실수로 커밋한 시크릿의 처리 절차
---

# 시크릿 관리

시크릿은 DB 비밀번호, API 키, 서명 키, 서비스 간 토큰, TLS 개인 키 등 **유출 시 즉시 위험**으로 이어지는 값입니다. "어떻게 저장할지"보다 **"어디에 남지 않게 할지"** 가 더 중요합니다.

## 왜 이게 중요한가

- 신입이 일으키는 대표적인 중대 사고: **API 키·DB 비밀번호를 Git에 커밋**
- GitHub 공개 저장소에 올라간 AWS 키는 **수 분 내 자동 봇이 탐지**해 코인 채굴에 악용됩니다
- 로그·에러 메시지·CI 출력에 시크릿이 찍히면 **모든 접근자에게 유출**
- 로테이션하지 않은 시크릿은 **계정의 수명 = 시크릿의 수명**

## 시크릿이 절대 남지 말아야 할 곳

!!! danger "시크릿이 있으면 안 되는 곳"
    - 소스 코드, 주석, 테스트 픽스처
    - Git 히스토리 (한 번이라도 커밋됐으면 **이미 유출로 간주**)
    - 로그, 스택 트레이스, 에러 메시지
    - CI/CD 빌드 로그, 아티팩트
    - 스크린샷, 공유 문서, 슬랙/이메일
    - 컨테이너 이미지 레이어
    - PR 설명·커밋 메시지·이슈 코멘트
    - Dockerfile의 `ARG`/`ENV` (이미지에 박힘)

## 환경 변수의 한계

"시크릿은 환경 변수로" 는 최소한의 기본선이지 완전한 해답이 아닙니다.

| 경로 | 위험 |
|------|------|
| **프로세스 리스트** | `ps auxe` 로 다른 사용자가 환경 변수 관찰 가능 (같은 호스트에서) |
| **코어 덤프** | 크래시 시 메모리 덤프에 환경 변수 포함 |
| **자식 프로세스** | fork 된 프로세스에 자동 전파 |
| **로그 실수** | `json.dumps(os.environ)` 같은 디버그 코드 |
| **컨테이너 런타임 API** | Docker inspect 등으로 추출 가능 |
| **`.env` 파일 커밋** | 가장 흔한 사고 경로 |

대안은 **시크릿 매니저**에서 **런타임에 주입**하는 것입니다.

## 시크릿 매니저 패턴

| 유형 | 예 | 특징 |
|------|----|------|
| 클라우드 제공 | AWS Secrets Manager, AWS SSM Parameter Store, GCP Secret Manager, Azure Key Vault | IAM 통합, 감사 로그 자동 |
| 자체 호스팅 | HashiCorp Vault | 멀티 클라우드, 동적 시크릿, 리스(lease) 기반 |
| 쿠버네티스 | Sealed Secrets, External Secrets Operator | Git에 암호화된 형태로 저장 |

### 주입 방식

1. **SDK 직접 호출**: 앱 시작 시 매니저 API 호출 → 메모리에 로드
2. **사이드카**: 별도 컨테이너가 시크릿을 파일/환경 변수로 주입 (Vault Agent)
3. **init container**: 시작 전에 가져와 공유 볼륨에 저장
4. **CSI 드라이버**: 파일로 마운트 (Kubernetes)

```mermaid
flowchart LR
    SM[Secrets Manager] -- 1. API 호출 --> I[Init/Sidecar]
    I -- 2. 파일/env --> App[Application]
    App -- 3. 사용 --> DB[(Database)]
    SM -.-> Audit[Audit Log]
```

!!! tip "처음 도입할 때의 최소 조합"
    - **로컬 개발**: `.env.local` (gitignored) + `.env.example` (placeholder로 커밋)
    - **CI**: CI 플랫폼의 암호화된 환경 변수 (GitHub Actions Secrets, GitLab CI Variables)
    - **스테이징/프로덕션**: 클라우드 시크릿 매니저 + IAM 역할 기반 접근

## 코드에서 시크릿 쓰는 원칙

### 1. 구성 검증을 시작 단계에서

앱이 필요한 시크릿을 모두 가졌는지 **부팅 즉시** 검증하고, 없으면 **크래시**합니다. "나중에 빈 문자열이 인증에 쓰여서" 같은 실패보다 낫습니다.

```pseudo
config = load_config()
assert config.DB_PASSWORD, "DB_PASSWORD is required"
assert config.JWT_SECRET and len(config.JWT_SECRET) >= 32
```

### 2. 로깅·에러에서 제외

- 로깅 라이브러리에 **민감 필드 마스킹** 필터 설정 (`password`, `token`, `secret`, `key`, `authorization` 등 키 이름 기반)
- 예외 메시지에 시크릿을 포함하지 않기 (`Invalid key: abc...xyz` → `Invalid key`)
- 스택 트레이스를 사용자에게 **노출하지 않는다** (프로덕션)

### 3. 메모리 관리 (고신뢰 환경)

- 언어가 지원한다면 `SecureString` / `byte[]` + zero-out
- Java: `char[]` (문자열은 String pool에 남음)
- Python/JS 등 일반 서비스에서는 이것까지 과하게 신경 쓸 필요는 없음. 더 큰 위험을 먼저 해결

### 4. 최소 권한

- 각 시크릿은 **최소한의 리소스에만** 접근 가능해야 함
- DB 사용자: 앱마다 다른 사용자, 필요한 스키마·테이블·액션만
- API 키: 읽기/쓰기 분리, 리소스 범위 제한

## Pre-commit 보호

커밋 전에 시크릿 패턴을 잡아주는 도구를 **로컬·CI 둘 다**에 둡니다.

- [gitleaks](https://github.com/gitleaks/gitleaks)
- [git-secrets](https://github.com/awslabs/git-secrets)
- GitHub Advanced Security — Secret scanning (공개 저장소는 무료)

```yaml
# 예시 — pre-commit 설정
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.x.x
    hooks:
      - id: gitleaks
```

### CI 레벨 검증

- 모든 PR에서 gitleaks 실행 → 탐지 시 **실패**
- 메인 브랜치 push 후 **retroactive scan** 스케줄

## 실수로 커밋한 시크릿 — 처리 절차

!!! danger "한 번이라도 커밋됐으면 이미 유출로 간주"
    Git은 분산형 VCS입니다. 누군가 이미 **클론했을 수 있고**, CI 로그·백업에도 남아 있습니다. "바로 삭제하면 안전"이 아닙니다.

### 즉시 대응 순서

1. **로테이션 먼저** (5분 이내)
   - 해당 시크릿을 **즉시 무효화**하고 새로 발급
   - DB 비밀번호 변경, API 키 revoke, JWT 서명 키 교체
   - 모든 클라이언트의 새 시크릿으로 업데이트

2. **로그 확인**
   - 유출된 시기 이후 해당 시크릿이 어디서 사용됐는지 감사 로그 조회
   - 비정상적인 접근 탐지

3. **Git 히스토리 제거** (선택)
   - 이미 유출됐으므로 주된 조치가 아니지만, 추가 확산을 막기 위해 실행
   - `git filter-repo` (권장) 또는 BFG Repo-Cleaner
   - 강제 푸시 → 팀 전체에 히스토리 재동기화 알림
   ```bash
   git filter-repo --path <file> --invert-paths
   # 또는 특정 텍스트 치환
   git filter-repo --replace-text replacements.txt
   ```

4. **팀·보안 담당에게 공유**
   - 쉬쉬하지 말 것. 같은 실수가 팀에서 반복되지 않도록 원인·재발 방지 공유

5. **재발 방지**
   - pre-commit hook이 없었다면 설치
   - 해당 시크릿이 어떻게 코드에 들어갔는지 근본 원인 제거 (예: 로컬 스크립트의 하드코딩)

!!! warning "Git 히스토리 제거만으로 안전하지 않다"
    - 이미 클론한 복제본에는 여전히 남아 있음
    - GitHub/GitLab은 일정 기간 reflog에 보관
    - **로테이션이 최우선**, 히스토리 제거는 부차적

## 키 로테이션

시크릿은 **살아 있는 것**입니다. 정기적으로 갱신해야 합니다.

| 시크릿 유형 | 권장 로테이션 주기 |
|-------------|---------------------|
| DB 사용자 비밀번호 | **90일** |
| API 키 | **180일** (또는 연 1회) |
| JWT 서명 키 | 연 1회 + 즉시 로테이션 옵션 |
| 서비스 간 mTLS 인증서 | 만료 1주 전 자동 갱신 |
| 사용자 비밀번호 | **유출 확증 시에만** (NIST 800-63B) |
| 개발자 개인 토큰 (PAT) | 90일 |

### Zero-downtime 로테이션 — 두 키 운영

서비스 중단 없이 키를 바꾸려면 **두 키를 동시 수용**하는 구간이 필요합니다.

```mermaid
sequenceDiagram
    participant Old as 구 키
    participant New as 신 키
    participant App
    participant Client

    Note over App: Phase 1 - 신 키 추가
    App->>App: 검증: Old OR New 모두 수용
    App->>App: 발급: Old

    Note over App: Phase 2 - 발급 전환
    App->>App: 검증: Old OR New
    App->>App: 발급: New

    Note over App: Phase 3 - 구 키 제거
    App->>App: 검증: New만
    App->>App: 발급: New
```

JWT 서명 키, 웹훅 서명 키 모두 같은 패턴으로 로테이션합니다.

## 로컬 개발과 시크릿

### `.env` 파일 규칙

- `.env.local` — 개발자 개인 값, **gitignore 필수**
- `.env.example` — 키 이름만, 값은 placeholder (`DB_PASSWORD=changeme`)
- `.env.{environment}` — 환경별 **비밀이 아닌** 구성값만 (호스트명, 포트 등)

```
# .gitignore
.env
.env.local
.env.*.local
```

### 12-Factor App 원칙

- 구성은 환경에서, 코드에서 분리
- 환경별 디플로이에 동일 이미지 사용
- 시크릿과 비밀 아닌 구성값을 분리

## 자주 하는 실수

!!! warning "실수 1 — 스테이징과 프로덕션이 같은 시크릿"
    스테이징 계정이 뚫리면 프로덕션도 뚫림. **환경마다 고유한 시크릿**.

!!! warning "실수 2 — 팀 공유 비밀번호"
    "배포용 SSH 키를 팀 공유 vault에 둠". 개별 계정·개별 키 + 배포는 IAM/OIDC로.

!!! warning "실수 3 — Dockerfile에 ARG로 시크릿"
    ```dockerfile
    # Bad - 이미지 레이어에 박힘
    ARG DB_PASSWORD
    ENV DB_PASSWORD=$DB_PASSWORD
    ```
    빌드 시점이 아니라 **런타임 주입**으로. 빌드에 필요하면 BuildKit `--mount=type=secret` 사용.

!!! warning "실수 4 — 리포 전체 검색 안 함"
    새 pre-commit hook을 설치할 때 **과거 커밋까지** 스캔하지 않으면 이미 누적된 유출을 놓침.
    ```bash
    gitleaks detect --source . --log-opts="--all"
    ```

!!! warning "실수 5 — IAM 키를 로컬에 영구 저장"
    장수명 access key 대신 **SSO/OIDC 기반 단기 credentials** (AWS: `aws sso login`, GCP: `gcloud auth`). 노트북 분실 시 피해 축소.

## 체크리스트

- [ ] 프로젝트에 `.env.local`, `.env` 등이 `.gitignore` 되어 있다
- [ ] pre-commit에 gitleaks (또는 동등 도구)가 설치돼 있다
- [ ] CI에서 secret scan이 PR마다 실행된다
- [ ] 프로덕션 시크릿은 시크릿 매니저에서 런타임에 주입된다
- [ ] 로그 필터가 `password`, `token`, `key`, `authorization` 필드를 마스킹한다
- [ ] 환경마다 **고유한** 시크릿을 쓴다
- [ ] 주요 시크릿의 로테이션 주기가 문서화돼 있다
- [ ] 실수로 커밋된 시크릿의 **대응 절차**(로테이션 우선, 히스토리 제거, 공유)를 알고 있다
- [ ] IAM 접근은 장수명 키가 아닌 단기 credentials를 쓴다

## 더 읽을거리

- OWASP Secrets Management Cheat Sheet
- 12-Factor App — Configuration ([12factor.net/config](https://12factor.net/config))
- GitHub Docs — "Removing sensitive data from a repository"
- AWS / GCP / Azure 각 시크릿 매니저 공식 문서
- git-filter-repo 공식 문서 — Git 히스토리 rewrite의 현대적 표준

---

**Next:** [7장 — 테스트와 품질 →](../07-testing/index.md)
