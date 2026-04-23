---
title: 컨테이너 기본
description: 이미지와 컨테이너의 차이, 레이어와 유니온 파일시스템, 프로덕션에서 안전한 Dockerfile 작성법
---

# 컨테이너 기본

컨테이너는 "가벼운 VM"이 아닙니다. 컨테이너는 **리눅스 커널의 namespace와 cgroup을 활용한 프로세스 격리 기술**이며, 이미지는 그 프로세스가 시작될 때 보는 파일시스템의 스냅샷입니다. 이 차이를 이해하지 못하면, 프로덕션에서 "왜 이미지 크기가 2GB인가", "왜 컨테이너에 SSH가 필요 없는가", "왜 컨테이너 안에서 `ps`가 자기 프로세스밖에 못 보는가" 같은 질문에 답할 수 없습니다.

## 왜 이게 중요한가

- **재현성**: "내 머신에서는 되는데" 를 없애는 가장 효과적인 도구입니다.
- **보안 표면**: 이미지에 굽는 모든 파일·바이너리는 잠재적 공격 표면입니다. 적게 담을수록 안전합니다.
- **배포 속도**: 이미지 크기는 곧 풀(pull) 시간이고, 풀 시간은 곧 배포/스케일 아웃 시간입니다.
- **비용**: 크기가 10배 큰 이미지는 레지스트리 저장 비용·네트워크 비용도 10배입니다.

## 이미지 vs 컨테이너

- **이미지(image)** 는 "설계도"에 해당하는 **불변(immutable) 파일시스템 번들** + 메타데이터(엔트리포인트, 환경변수, 사용자, 노출 포트)입니다.
- **컨테이너(container)** 는 그 이미지에서 **실제로 동작 중인 프로세스 + 쓰기 가능한 상위 레이어** 입니다.

하나의 이미지에서 수백 개의 컨테이너를 만들 수 있고, 컨테이너가 죽어도 이미지는 남습니다.

### 레이어와 유니온 파일시스템

Dockerfile의 각 명령어(`RUN`, `COPY`, `ADD`)는 **읽기 전용 레이어** 하나를 만듭니다. 런타임에 생기는 변경은 최상단의 **쓰기 가능한 레이어** 에 기록됩니다.

```mermaid
graph TB
    subgraph Container["컨테이너 (실행 중)"]
        rw[RW Layer: 런타임 변경사항]
    end
    subgraph Image["이미지 (읽기 전용)"]
        L4[Layer 4: COPY app/ /app]
        L3[Layer 3: RUN pip install -r requirements.txt]
        L2[Layer 2: COPY requirements.txt .]
        L1[Layer 1: 베이스 이미지 python:3.12-slim]
    end
    rw --> L4
    L4 --> L3
    L3 --> L2
    L2 --> L1
```

핵심 의미 세 가지입니다.

1. **앞쪽 레이어를 바꾸면 뒤쪽 레이어도 무효화** 됩니다. 자주 변경되는 것(소스 코드)을 **Dockerfile 뒤쪽**에 두어야 캐시가 효율적입니다.
2. 여러 이미지가 **같은 베이스 레이어를 공유** 합니다. `python:3.12-slim`을 쓰는 10개 서비스가 있어도 레이어는 한 번만 디스크에 존재합니다.
3. **`RUN rm -rf /tmp/...` 는 레이어를 줄이지 않습니다.** 이전 레이어에 이미 쓰인 파일은 삭제 레이어가 위에 덮일 뿐, 이미지 크기는 그대로입니다. 정말 줄이려면 같은 `RUN` 명령 안에서 설치와 삭제를 함께 해야 합니다.

!!! warning "실수 — 소스 코드와 의존성을 한 번에 COPY"
    ```dockerfile
    COPY . /app
    RUN pip install -r /app/requirements.txt
    ```
    이렇게 쓰면 소스 코드 한 줄만 바꿔도 `pip install` 레이어가 재실행됩니다. 아래처럼 **의존성 먼저, 소스는 나중** 순서로 분리하세요.
    ```dockerfile
    COPY requirements.txt .
    RUN pip install -r requirements.txt
    COPY . /app
    ```

## Dockerfile 베스트 프랙티스

### 1. 멀티 스테이지 빌드

빌드 도구(컴파일러, 패키지 매니저)는 **빌드 시점에만** 필요합니다. 런타임 이미지에 남기면 크기도 커지고 공격 표면도 늘어납니다.

=== "Go"
    ```dockerfile
    FROM golang:1.22@sha256:<digest> AS builder
    WORKDIR /src
    COPY go.mod go.sum ./
    RUN go mod download
    COPY . .
    RUN CGO_ENABLED=0 go build -o /out/app ./cmd/server

    FROM gcr.io/distroless/static-debian12@sha256:<digest>
    COPY --from=builder /out/app /app
    USER 65532:65532
    ENTRYPOINT ["/app"]
    ```

=== "Node.js"
    ```dockerfile
    FROM node:20-bookworm-slim@sha256:<digest> AS builder
    WORKDIR /src
    COPY package.json package-lock.json ./
    RUN npm ci --omit=dev
    COPY . .
    RUN npm run build

    FROM gcr.io/distroless/nodejs20-debian12@sha256:<digest>
    WORKDIR /app
    COPY --from=builder /src/node_modules ./node_modules
    COPY --from=builder /src/dist ./dist
    USER nonroot
    CMD ["dist/server.js"]
    ```

=== "Python"
    ```dockerfile
    FROM python:3.12-slim@sha256:<digest> AS builder
    WORKDIR /app
    RUN pip install --no-cache-dir pip-tools
    COPY requirements.txt .
    RUN pip wheel --no-cache-dir --wheel-dir=/wheels -r requirements.txt

    FROM python:3.12-slim@sha256:<digest>
    WORKDIR /app
    COPY --from=builder /wheels /wheels
    RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
    COPY . .
    RUN useradd -u 10001 -m app && chown -R app /app
    USER app
    CMD ["python", "-m", "server"]
    ```

### 2. non-root 유저로 실행

기본 이미지의 기본 유저는 보통 `root`입니다. 컨테이너 탈출 취약점이 발견되면 **root 컨테이너는 호스트 root에 가까운 권한**을 얻을 수 있습니다.

```dockerfile
RUN useradd -u 10001 -m app
USER app
```

K8s 측면에서도 `securityContext.runAsNonRoot: true`, `readOnlyRootFilesystem: true` 를 기본 정책으로 강제해야 합니다.

!!! danger "root 컨테이너 = 프로덕션 차단 사유"
    제대로 된 PodSecurityPolicy/Pod Security Admission 이 설정된 클러스터라면 root 컨테이너는 **아예 배포가 거부** 됩니다. 개발 단계부터 non-root를 기본으로 잡으세요. 80·443 같은 privileged 포트가 필요하면 K8s Service로 매핑하거나 `setcap`을 쓰세요.

### 3. 베이스 이미지는 digest로 고정

`python:3.12-slim` 태그는 **같은 이름으로 다른 내용을 가리킬 수 있습니다**. 재현성과 공급망 공격 방어를 위해 digest로 고정합니다.

```dockerfile
FROM python:3.12-slim@sha256:aa1b2c3d4e5f...
```

digest는 Renovate/Dependabot 같은 봇이 자동으로 업데이트 PR을 올려 주도록 설정하세요.

### 4. `.dockerignore` 를 반드시

`COPY . .` 는 현재 디렉토리 전체를 이미지에 넣습니다. `.git`, `node_modules`, `.env`, 빌드 산출물이 그대로 이미지에 들어가면 **시크릿 유출·이미지 비대화**가 동시에 일어납니다.

```gitignore
# .dockerignore
.git
.github
node_modules
**/*.log
.env*
dist
coverage
Dockerfile
.dockerignore
```

### 5. 한 컨테이너, 한 프로세스

"편의를 위해" nginx + app + cron을 한 컨테이너에 넣고 싶어지는 순간이 있습니다. 하지 마세요. 프로세스 수명이 엉키면 로그·헬스체크·종료 시그널 전파가 모두 망가집니다. 사이드카는 **K8s Pod 레벨의 여러 컨테이너** 로 해결합니다.

### 6. 시크릿을 이미지에 굽지 말 것

```dockerfile
# BAD
ENV DATABASE_URL="postgres://user:pass@host/db"
COPY .env /app/.env
```

이미지는 **레지스트리에 저장되고 여러 사람이 풀합니다.** 이미지에 들어간 시크릿은 공개된 것과 같습니다. 시크릿은 런타임에 환경변수·K8s Secret·Vault로 주입하세요. 자세한 내용은 [시크릿 관리](../06-auth-security/secrets-management.md) 참고.

!!! warning "빌드 인자(`ARG`)도 안전하지 않다"
    `docker build --build-arg DB_PASS=...` 는 이미지 **히스토리에 남습니다.** `docker history` 로 누구나 볼 수 있습니다. 빌드 시점에만 필요한 시크릿은 BuildKit의 `--mount=type=secret` 을 쓰세요.

## 이미지 크기 최적화

### 베이스 이미지 선택

| 베이스 | 크기 | 특징 | 트레이드오프 |
|--------|------|------|--------------|
| `ubuntu`, `debian` | 70–120MB | 표준 glibc, apt 사용 가능 | 크기 크고 패키지 많음 |
| `*-slim` | 25–80MB | debian/ubuntu 축소판 | apt는 쓸 수 있음, 대부분의 경우 최선 |
| `alpine` | 5–10MB | musl libc 기반 | glibc 호환성 이슈(특히 Python 휠) 주의 |
| `distroless` | 2–20MB | 셸·패키지 매니저 없음 | 디버깅 어려움, 보안·크기 우수 |
| `scratch` | 0MB | 아무것도 없음 | 정적 바이너리(Go/Rust)에만 적합 |

실무 기본값은 **Go/Rust → distroless 또는 scratch**, **Python/Node.js → `*-slim` 또는 distroless**, **JVM → Eclipse Temurin의 `*-jre-alpine`/`*-jre-jammy`** 입니다.

!!! tip "distroless를 쓰면 셸에 못 들어가는데요?"
    그게 목적입니다. 프로덕션 이미지에 셸이 필요하다는 건 설계가 이상하다는 신호입니다. 디버깅은 `kubectl debug` 로 **임시 사이드카** 를 붙여서 하세요. (K8s 1.25+)

### 멀티 아키텍처

ARM 기반 클라우드 인스턴스(AWS Graviton 등)가 늘면서 `linux/amd64` + `linux/arm64` 둘 다 빌드하는 게 일반적입니다. `docker buildx` 로 `--platform linux/amd64,linux/arm64` 지정.

## 취약점 스캔

이미지 빌드는 수많은 오픈소스 패키지를 이미지에 담습니다. 그 중 상당수에 이미 공개된 CVE가 존재합니다. **CI에 스캐너를 꽂아 HIGH/CRITICAL은 빌드 실패** 시키는 것이 기본입니다.

### 대표 스캐너

| 도구 | 특징 |
|------|------|
| Trivy | OSS, 빠름, CI 통합 간단, 이미지·IaC·SBOM까지 |
| Grype | OSS, Syft와 조합해 SBOM 생성 + 스캔 |
| Clair | OSS, 레지스트리 통합형 |

```yaml
# GitHub Actions 예시
- name: Scan image
  run: |
    trivy image --exit-code 1 --severity HIGH,CRITICAL \
      --ignore-unfixed \
      ${IMAGE}:${SHA}
```

- `--ignore-unfixed` 는 "수정판이 없는 취약점"을 무시합니다. 아직 패치가 없는 것으로 빌드를 막을 수는 없기 때문입니다.
- 오탐·수용 가능한 CVE는 `.trivyignore` 로 문서화하되, **만료일을 같이 적고 주기적으로 재평가** 하세요.

## 이미지 태그 전략

`latest` 는 금지 태그입니다. 지금 `latest` 가 가리키는 내용이 1초 뒤에 바뀌어도 아무도 모릅니다. 배포 가능한 태그는 **불변(immutable)** 이어야 합니다.

권장 조합:

- **빌드 식별자**: `git-<sha7>` (예: `git-a1b2c3d`) — 모든 커밋에 1대1 대응
- **릴리스 버전**: `v1.4.2` — semver, 태그 붙인 릴리스
- **환경 포인터**: `staging`, `prod` — 위 둘 중 하나를 가리키는 **이동하는 태그** (배포 완료 후 갱신)

```mermaid
graph LR
    commit[commit abc1234] --> build[이미지 빌드]
    build --> tag1[git-abc1234]
    build --> tag2[v1.4.2]
    deploy_staging[staging 배포] -.-> tag1
    deploy_prod[prod 배포] -.-> tag1
    tag3[staging 별칭] --> tag1
    tag4[prod 별칭] --> tag1
```

**같은 커밋 = 같은 이미지 = 같은 digest.** 환경별로 다시 빌드하지 않습니다. 이 원칙은 다음 페이지의 "Build once, promote"와 연결됩니다.

## OCI 표준과 레지스트리

- **OCI(Open Container Initiative)** 는 이미지 포맷과 런타임 표준을 정의합니다. Docker는 OCI의 여러 구현 중 하나이며, `containerd`, `podman`, `cri-o` 등도 같은 포맷을 다룹니다.
- **레지스트리**는 이미지 저장소입니다. Docker Hub(공개), ECR/GCR/ACR(클라우드별), Harbor(온프레미스) 등.
- 프로덕션 이미지는 반드시 **사설(private) 레지스트리** 에 저장하고, pull에 **인증**을 요구하도록 설정합니다.
- **이미지 서명(Cosign/Notary)** 으로 공급망 공격을 방어합니다. 배포 시 서명 검증을 강제하세요.

!!! example "실무 사례 — 태그 오염으로 인한 롤백 실패"
    한 팀이 급한 수정을 `git-abc1234` 이미지에 덮어쓰기로 push 했습니다. 이후 원래 `git-abc1234` 가 떠 있던 프로덕션이 재시작되자 **수정본이 자동으로 프로덕션에 반영** 되었고, 원본으로의 롤백도 불가능해졌습니다. 레지스트리에서 **태그 immutability** 옵션을 켜고, 조직 차원에서 "같은 태그 덮어쓰기 금지"를 강제하세요.

## 자주 하는 실수

!!! warning "실수 1 — 로컬 머신의 `docker build` 결과를 그대로 프로덕션에"
    로컬 머신과 CI는 베이스 이미지 캐시·아키텍처(ARM vs x86)·빌드 인자가 다를 수 있습니다. **프로덕션 이미지는 오직 CI에서만 빌드** 하세요. 로컬 빌드는 개발용입니다.

!!! warning "실수 2 — `CMD` 와 `ENTRYPOINT` 혼동"
    `ENTRYPOINT` 는 "실행할 바이너리", `CMD` 는 "기본 인자"입니다. `ENTRYPOINT ["app"]`, `CMD ["--config=/etc/app.yaml"]` 이 권장 조합입니다. `docker run myimage --debug` 처럼 인자만 오버라이드할 수 있습니다.

!!! warning "실수 3 — PID 1 과 시그널 처리"
    컨테이너의 엔트리포인트는 PID 1로 뜹니다. 많은 언어 런타임은 PID 1일 때 SIGTERM을 제대로 처리하지 못해 `kubectl delete pod` 시 30초(graceful period)를 꽉 채우고 SIGKILL로 강제 종료됩니다. `tini` 같은 init을 쓰거나, 애플리케이션에서 명시적으로 SIGTERM 핸들러를 등록하세요.

!!! warning "실수 4 — 이미지에 로그 파일 쓰기"
    컨테이너는 stdout/stderr로 로깅합니다. 파일로 로깅하면 컨테이너 수명과 로그 수명이 엉키고, 디스크가 가득 차는 순간 컨테이너가 죽습니다. 파일 기반 로깅 라이브러리를 쓰더라도 **반드시 stdout으로 출력**하도록 설정하세요.

## 체크리스트

- [ ] 이미지와 컨테이너의 차이, 레이어의 동작 원리를 설명할 수 있다.
- [ ] Dockerfile에서 의존성 설치와 소스 복사를 **분리**하여 캐시 효율을 높였다.
- [ ] 멀티 스테이지 빌드로 런타임 이미지에 빌드 도구가 남지 않는다.
- [ ] 컨테이너가 **non-root 사용자**로 실행된다.
- [ ] 베이스 이미지를 태그가 아닌 **digest**로 고정했다.
- [ ] `.dockerignore` 로 `.git`, `node_modules`, `.env` 를 제외했다.
- [ ] 이미지에 시크릿(하드코딩 환경변수, `.env` 파일)이 없다.
- [ ] CI에 Trivy/Grype이 붙어 있고 HIGH/CRITICAL은 빌드를 실패시킨다.
- [ ] `latest` 태그를 프로덕션 배포에 쓰지 않는다.
- [ ] 이미지 크기가 목표치(Go 30MB, JVM 200MB, Python 150MB) 이하다.

## 더 읽을거리

- *Docker Deep Dive* — Nigel Poulton
- *Container Security* — Liz Rice (O'Reilly)
- [Docker 공식 Dockerfile 베스트 프랙티스](https://docs.docker.com/build/building/best-practices/)
- [Google distroless 이미지 GitHub](https://github.com/GoogleContainerTools/distroless)
- [OCI Image Spec](https://github.com/opencontainers/image-spec)

---

**Next:** [CI/CD 파이프라인 →](ci-cd.md)
