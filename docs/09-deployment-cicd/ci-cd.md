---
title: CI/CD 파이프라인
description: PR 체크 15분, build-once-promote, 품질 게이트 — 현대적 파이프라인의 표준 설계
---

# CI/CD 파이프라인

CI(Continuous Integration)는 "변경을 작게, 자주 합치자", CD(Continuous Delivery/Deployment)는 "합친 것을 언제든지, 자동으로 배포 가능한 상태로 유지하자"는 원칙입니다. 이 두 원칙을 시스템으로 구현한 것이 CI/CD 파이프라인입니다. 파이프라인의 품질이 곧 팀의 배포 주기를 결정합니다.

## 왜 이게 중요한가

- **통합 지연의 비용은 기하급수적**입니다. 1일간 미통합된 브랜치는 5분이면 합치지만, 1개월간 미통합된 브랜치는 며칠이 걸립니다.
- **파이프라인은 팀의 표준**입니다. 어떤 테스트가 게이트에 있는지, 어떤 스캐너가 붙어 있는지가 "우리 팀이 무엇을 중요하게 여기는가"를 드러냅니다.
- **자동화된 품질 게이트가 곧 생산성**입니다. 시니어가 PR마다 "테스트 돌려봤어요?", "린트 돌려봤어요?"를 묻지 않아도 되는 순간부터 리뷰는 설계 토론에 집중됩니다.

## Build once, promote — 재빌드 금지 원칙

같은 코드 변경이 dev, staging, prod에서 **각자 따로 빌드**되면, 세 환경이 정말 같은 이진(binary)을 쓰는지 보장할 수 없습니다. 베이스 이미지가 중간에 업데이트되거나, 의존성 레지스트리가 일시 장애를 겪거나, 빌드 시각의 시스템 환경변수가 달라지면 그 순간 **환경 간 재현성**은 깨집니다.

!!! danger "재빌드는 사실상 다른 이미지다"
    같은 git SHA를 두 번 빌드했다고 해서 같은 이미지라는 보장은 없습니다. 빌드 시각의 `apt-get update` 결과, 캐시 상태, 베이스 이미지 디지스트가 달라질 수 있습니다. **한 번 빌드해서, 같은 아티팩트를 환경 간에 승격(promote)** 시키세요.

### 올바른 흐름

```mermaid
graph LR
    PR[PR 병합] --> B[빌드 1회]
    B --> Artifact[이미지: git-abc1234]
    Artifact --> DEV[dev 배포]
    DEV --> |테스트 통과| STG[staging 배포]
    STG --> |검증 통과| PROD[prod 배포]
```

각 환경은 **같은 digest의 이미지**를 참조합니다. 환경 간 차이는 이미지가 아니라 **설정(ConfigMap, Secret, 환경변수)** 으로만 달라집니다.

## 표준 파이프라인 단계

대부분의 백엔드 서비스는 아래 단계를 어떤 형태로든 포함합니다.

```mermaid
graph LR
    L[Lint] --> B[Build]
    B --> UT[Unit Test]
    UT --> IT[Integration Test]
    IT --> SEC[Security Scan]
    SEC --> PKG[Package]
    PKG --> DEV[Deploy dev]
    DEV --> E2E[E2E Test]
    E2E --> STG[Deploy staging]
    STG --> APPROVE[Manual approval]
    APPROVE --> PROD[Deploy prod]
```

### 각 단계의 역할

| 단계 | 목적 | 도구 예시 | 실패 시 |
|------|------|-----------|---------|
| Lint | 포맷·스타일·잠재 버그 정적 검출 | ruff, eslint, golangci-lint, shellcheck | 즉시 차단 |
| Build | 컴파일·트랜스파일 | go build, tsc, javac | 즉시 차단 |
| Unit Test | 함수/모듈 단위 동작 검증 | 언어별 테스트 프레임워크 | 즉시 차단 |
| Integration Test | DB·외부 시스템 포함 검증 | testcontainers, docker-compose | 즉시 차단 |
| Security Scan | 의존성·이미지 취약점 | Trivy, Snyk, gitleaks | HIGH/CRITICAL 차단 |
| Package | 이미지 빌드·서명·레지스트리 push | docker buildx, cosign | 즉시 차단 |
| Deploy dev | 개발 환경 배포 | argocd, helm, kubectl | 알림만 |
| E2E Test | 실제 요청 흐름 검증 | Playwright, k6, pytest | 배포 차단 |
| Deploy staging | 스테이징 환경 배포 | argocd, helm | 알림 |
| Manual approval | 프로덕션 승인 | GitHub Environment, Change ticket | — |
| Deploy prod | 프로덕션 배포 | argocd, helm | 자동 롤백 |

### Pre-merge vs Post-merge

PR 체크와 메인 브랜치 병합 후 검증은 **역할이 다릅니다.**

- **Pre-merge (PR에서 실행)**: 빠르게 실패해야 함. 15분 이내 완료. lint, unit, 가벼운 integration, security quick scan.
- **Post-merge (메인 브랜치에서 실행)**: 더 무거운 검증 허용. 전체 integration, E2E, 이미지 빌드, staging 배포.

!!! tip "PR 체크 15분 원칙"
    PR 체크가 15분을 넘으면 개발자는 **체크가 돌아가는 동안 다른 일을 시작** 합니다. 컨텍스트 스위칭 비용이 쌓이면 팀 전체의 리뷰 주기가 느려집니다. 15분을 넘을 것 같으면 병렬화·캐싱·테스트 분할을 먼저 고민하세요.

## 파이프라인 가속: 병렬화와 캐싱

### 병렬화

동일 환경에서 독립적인 작업은 반드시 병렬로 돌립니다. 대표적인 예:

- **lint · unit test · image build** — 서로 의존하지 않음.
- 테스트 스위트를 **shard 단위로 분할** 하여 여러 러너에서 동시에 실행.
- 다중 아키텍처 빌드(`amd64`, `arm64`)는 buildx의 다중 플랫폼 병렬 빌드.

병렬화는 공짜가 아닙니다. 러너 비용·레이트 리밋·artifacts 전송을 감안해야 합니다.

### 캐싱

무엇을 캐시할지가 파이프라인 속도의 거의 전부입니다.

| 캐시 대상 | 키 | 효과 |
|-----------|-----|------|
| 패키지 매니저 (npm, pip, go mod) | lock 파일 해시 | 30–80% 빌드 시간 절감 |
| Docker 레이어 | Dockerfile + 컨텍스트 해시 | 의존성 레이어 재사용 |
| 테스트 결과 (affected 감지) | 소스 변경 범위 | 전체 회귀 테스트 회피 (Nx, Turborepo, Bazel) |
| 빌드 산출물 | git SHA | 병렬 스테이지 간 재사용 |

!!! warning "캐시 키 설계 실수"
    `restore-keys: [deps-]` 처럼 너무 넓은 fallback 키는 오래된 캐시를 계속 끌어 쓰게 만듭니다. "캐시가 있는데도 왜 install이 돌아가지?" 의 원인입니다. **정확한 매치만 사용**하고, lock 파일 해시 변경 시 새 키로 저장되도록 하세요.

## 품질 게이트

"통과해야 머지될 수 있는 조건"이 품질 게이트입니다. 게이트가 너무 엄격하면 개발이 막히고, 느슨하면 프로덕션이 깨집니다. 아래는 일반적인 기준선입니다.

| 게이트 | 기준선 | 비고 |
|--------|--------|------|
| 테스트 커버리지 | 변경된 파일 기준 80%+ | 전역 기준은 레거시 코드 때문에 왜곡됨 |
| 정적 분석 | 신규 경고 0 | 기존 코드는 별도 backlog로 관리 |
| 보안 스캔 | HIGH/CRITICAL 0 (이미지 + 의존성) | unfixed는 제외 가능 |
| 시크릿 스캔 | commit에 매치되는 시크릿 없음 | gitleaks, trufflehog |
| 이미지 크기 | 전 빌드 대비 +10% 초과 시 경고 | 200MB 상한 등 절대 기준도 고려 |
| 빌드 재현성 | 같은 커밋 재빌드 시 digest 동일 | SOURCE_DATE_EPOCH 고정 |

### 필수 vs 선택 게이트

- **필수(blocking)**: lint, build, unit test, security scan, 이미지 빌드.
- **선택(non-blocking, 리포트만)**: 성능 벤치마크, 이미지 크기 경고, 커버리지 저하 경고.

초기에는 선택 게이트로 **수집**만 하고, 데이터가 쌓이면 임계값을 정해 필수로 승격시키는 방식을 권장합니다.

## Trunk-based 개발과의 궁합

CI/CD는 **Trunk-based 개발**(짧은 수명의 브랜치를 하루 안에 main으로 병합)과 가장 잘 맞습니다.

- 긴 수명의 feature 브랜치는 통합 지연을 만들고, 통합 지연은 병합 충돌·회귀를 만듭니다.
- 아직 완성되지 않은 기능은 **기능 플래그**(다음 페이지 참고)로 프로덕션에서 꺼둔 채 머지합니다.

Git Flow 스타일의 장수 브랜치가 필요한 경우도 있지만(릴리스 주기가 느린 제품, 장기 릴리스 버전 지원), **SaaS 백엔드 대부분은 trunk-based + 기능 플래그** 조합이 기본값입니다.

## 환경별 프로모션 흐름

```mermaid
sequenceDiagram
    participant Dev as 개발자
    participant CI as CI
    participant Reg as 레지스트리
    participant DevEnv as dev
    participant Stg as staging
    participant Prod as prod

    Dev->>CI: PR 열기
    CI->>CI: lint, test, scan
    CI-->>Dev: 녹색 체크
    Dev->>CI: main 머지
    CI->>CI: 이미지 빌드 git-abc1234
    CI->>Reg: push
    CI->>DevEnv: 자동 배포
    CI->>CI: E2E
    CI->>Stg: 자동 배포
    Note over Stg: 수동 검증 + 승인
    Dev->>CI: prod 승인
    CI->>Prod: 배포 (같은 이미지)
```

핵심 원칙:

- **같은 이미지 digest** 가 세 환경을 통과합니다.
- **dev/staging 자동 배포**, **prod 수동 승인** 이 일반적입니다. 성숙한 팀은 prod도 자동화하되 **자동 롤백 + 카나리아** 로 안전망을 둡니다.
- 환경 간 **설정 차이**는 Git으로 관리되는 **환경별 매니페스트**(helm values, kustomize overlay)로 분리합니다.

## DB 마이그레이션과 파이프라인

마이그레이션과 앱 배포 순서는 장애의 단골 원인입니다.

- **원칙 1**: 마이그레이션은 **앱 배포 전** 에 실행합니다.
- **원칙 2**: 마이그레이션은 **이전 앱 버전과도 호환** 되어야 합니다 (롤링 배포 중 두 버전이 공존).
- **원칙 3**: 칼럼 삭제/이름 변경 같은 파괴적 변경은 **두 번의 배포**로 분리합니다 (expand → migrate data → contract).

자세한 내용은 [마이그레이션](../05-database-sql/migrations.md) 참고. 파이프라인 관점에서는 **마이그레이션 전용 잡**을 배포 잡 앞 단계에 두면 됩니다.

```yaml
# 의사 코드
jobs:
  migrate:
    script: ./bin/migrate --up
  deploy:
    needs: [migrate]
    script: ./bin/deploy
```

## 실패 알림과 "실패를 방치하지 않는 문화"

파이프라인 실패가 며칠째 빨간 불인 채 방치되는 팀은 **실패를 더 이상 신호로 취급하지 않는** 팀입니다. 이 순간부터 CI는 품질 도구가 아니라 의례가 됩니다.

### 알림 설계

- **main 브랜치 실패**: 즉시 팀 채널에 알림. 최초 실패 이후 **30분 내 복구 또는 revert**.
- **PR 실패**: 작성자에게만 알림(노이즈 감소).
- **nightly/scheduled 잡 실패**: 당번 엔지니어에게 티켓 생성.

!!! example "실무 사례 — '빨간 불 무시' 의 비용"
    한 팀이 flaky 테스트를 "가끔 실패하면 재시도" 로 처리하는 문화를 6개월간 유지했습니다. 어느 날 **진짜 버그로 인한 실패**가 나왔지만 아무도 의심하지 않고 "또 flaky 겠지" 라고 재시도만 했고, 그대로 프로덕션에 나가 12시간 장애가 났습니다. **flaky 테스트는 버그입니다.** 격리(quarantine)하거나 삭제하되 방치하지 마세요.

### 실패 분류의 언어

- **결정론적 실패(deterministic)**: 코드 문제. 수정 후 재실행.
- **환경 실패(infrastructure)**: 러너·네트워크·외부 서비스 문제. 재시도 정책으로 방어.
- **Flaky**: 같은 코드가 확률적으로 실패. **즉시 격리 또는 삭제**.

flaky 테스트가 전체의 5%를 넘기기 시작하면 파이프라인의 신뢰가 무너진 신호입니다.

## 자주 하는 실수

!!! warning "실수 1 — PR 체크에 E2E 를 넣어 30분 파이프라인 만들기"
    E2E는 비싸고 느립니다. PR 체크에는 unit + 얇은 integration만 넣고, E2E는 main 병합 후나 staging 배포 후에 돌리세요. 여러분의 동료가 매번 30분을 기다리지 않도록.

!!! warning "실수 2 — 시크릿을 CI 변수에 평문으로"
    CI 시스템의 "Environment variable" 을 평문으로 설정해 두면, 실수로 프린트하거나 `env | grep` 한 줄에 로그에 노출됩니다. CI의 **masked secret** 기능을 쓰고, 가능하면 OIDC로 **단기 자격 증명**을 주입받으세요 (AWS `configure-aws-credentials` + OIDC).

!!! warning "실수 3 — 환경마다 다른 이미지 태그 빌드"
    `docker build -t myapp:staging` 과 `docker build -t myapp:prod` 를 따로 돌리지 마세요. 앞서 설명한 Build once, promote 원칙 위반입니다.

!!! warning "실수 4 — 커밋 메시지에만 의존한 자동화"
    `[skip ci]` 로 실제 버그 수정 커밋을 스킵하거나, `[release]` 라는 매직 토큰으로 프로덕션에 배포하면 **커밋 메시지 하나에 프로덕션 권한**이 걸리게 됩니다. 권한이 필요한 동작은 명시적 트리거(PR 라벨, manual workflow dispatch)를 쓰세요.

## 체크리스트

- [ ] PR 체크가 15분 안에 끝난다. (못 끝내면 병렬화/캐싱 고민을 했다)
- [ ] 같은 이미지 digest가 dev → staging → prod를 통과한다. 환경별 재빌드가 없다.
- [ ] lint, unit test, security scan이 **필수 게이트**로 걸려 있다.
- [ ] 보안 스캐너가 HIGH/CRITICAL 취약점에서 빌드를 실패시킨다.
- [ ] 시크릿은 마스킹되어 있고 평문 환경변수로 노출되지 않는다.
- [ ] 마이그레이션이 앱 배포보다 **먼저** 실행되도록 구성되어 있다.
- [ ] main 브랜치 실패가 즉시 팀 채널로 알림된다.
- [ ] flaky 테스트를 격리/제거하는 절차가 팀에 있다.
- [ ] OIDC 등을 통해 CI에 **단기 자격 증명**이 주입된다. 장기 AWS 키를 저장하고 있지 않다.

## 더 읽을거리

- *Continuous Delivery* — Jez Humble, David Farley
- [The Twelve-Factor App](https://12factor.net/) — 특히 "Build, release, run" 섹션
- *Accelerate* — Nicole Forsgren 외 (DORA 지표 원전)
- GitHub Actions/GitLab CI 공식 문서의 **cache**, **matrix**, **reusable workflow** 섹션

---

**Next:** [배포 전략 →](deployment-strategies.md)
