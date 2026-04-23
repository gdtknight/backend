---
title: IaC와 환경 관리
description: 인프라를 코드로 관리하는 이유, Terraform·Pulumi·CDK 비교, 레이어링과 드리프트 감지
---

# IaC와 환경 관리

IaC(Infrastructure as Code)는 "클라우드 콘솔에서 버튼을 눌러 리소스를 만드는 일"을 **버전 관리되는 코드로 대체** 하는 접근입니다. 인프라가 코드가 되면 리뷰 가능해지고, 재현 가능해지며, 장애 시 복구 시간이 반나절에서 30분으로 줄어듭니다. 이 페이지는 백엔드 엔지니어가 인프라 변경 PR을 리뷰하거나 직접 올릴 때 알아야 할 원리를 정리합니다.

## 왜 IaC인가

### 세 가지 핵심 이유

1. **재현성(reproducibility)**: 같은 코드에서 dev/staging/prod를 같은 방식으로 만들 수 있습니다. "이 리소스는 누가 언제 어떻게 만들었지?" 의 답이 Git 히스토리에 있습니다.
2. **리뷰 가능성(review)**: 인프라 변경이 PR로 들어옵니다. 보안 엔지니어가 IAM 정책을, 시니어가 네트워크 설계를, 팀원 누구나 오타를 검토할 수 있습니다.
3. **재해 복구(DR)**: 리전이 통째로 날아가도, IaC 코드가 있으면 새 리전에 다시 `apply` 해서 복구할 수 있습니다. ClickOps(콘솔 클릭)로 만든 인프라는 복구가 사실상 불가능합니다.

### ClickOps 의 숨은 비용

"콘솔에서 빠르게 한 번만" 의 유혹은 매번 찾아옵니다. 그리고 매번 비용을 만듭니다.

- **변경 이력 불투명**: CloudTrail·Audit Log를 뒤져도 "왜" 바꿨는지는 남지 않음.
- **환경 간 drift**: dev는 2vCPU, staging은 4vCPU, prod는 8vCPU 인데 이유를 아무도 모름.
- **복구 불가**: 퇴사자의 기억 속에만 설정이 남아 있음.

!!! danger "프로덕션 콘솔 쓰기 권한은 평상시 제거하라"
    엔지니어에게 프로덕션 쓰기 권한이 상시 열려 있으면 "급할 때 잠깐" 이라는 ClickOps가 무조건 발생합니다. 평상시에는 **read-only** 로 두고, 쓰기 권한은 **시간 제한 + 승인** (PAM, IAM session policy, break-glass 계정)으로만 허용하세요.

## Terraform · Pulumi · CDK 비교

IaC 도구는 크게 두 계열로 나뉩니다.

- **선언형(declarative)**: 목표 상태를 기술. Terraform, CloudFormation.
- **프로그래밍 언어형(general-purpose language)**: 일반 언어로 리소스를 프로그래밍. Pulumi, AWS CDK, CDKTF.

| 특성 | Terraform | Pulumi | AWS CDK |
|------|-----------|--------|---------|
| 언어 | HCL (DSL) | TS/Py/Go/.NET/Java | TS/Py/Java/.NET/Go |
| 대상 | 모든 주요 클라우드 + SaaS | 모든 주요 클라우드 + SaaS | AWS 중심 (일부 타 플랫폼) |
| 상태 관리 | 원격 백엔드(S3 등) | Pulumi Cloud 또는 self-host | CloudFormation 내장 |
| 학습 곡선 | DSL 익혀야 하나 단순 | 익숙한 언어이나 추상화 폭넓음 | CloudFormation 이해 선행 |
| 테스트 | terratest, 외부 도구 | 언어 네이티브 테스트 | 언어 네이티브 테스트, assertion 라이브러리 |
| 생태계 | 가장 큼 (프로바이더 수천 개) | 빠르게 성장 | AWS 한정이지만 풍부 |
| 멀티 클라우드 | 최적 | 최적 | 사실상 AWS |

### 어떤 걸 골라야 하나

- **다중 클라우드 또는 SaaS 리소스(예: Datadog, GitHub, Cloudflare)까지 관리** → Terraform 또는 Pulumi.
- **AWS 단독이고 팀이 TS/Python에 강함** → CDK 고려할 가치가 있음.
- **신규 팀, 커뮤니티 레퍼런스 풍부** → Terraform이 가장 안전한 기본값.

!!! tip "도구 선택은 '우리 팀' 기준으로"
    "어떤 게 제일 좋냐"는 질문에는 정답이 없습니다. **우리 팀이 이미 쓰는 언어, 기존 코드베이스와의 일관성, 팀 인원의 숙련도**가 기술적 우월함보다 중요합니다. 도구가 바뀌면 모든 팀원이 다시 학습해야 합니다.

## 원격 상태와 락

IaC 도구는 "지금 클라우드에 무엇이 있는지" 를 **상태 파일(state)** 에 저장합니다. 이 파일은 민감하고 치명적입니다.

### 절대 하지 말 것

- 상태 파일을 **Git에 커밋** 하지 말 것. 상태에는 **시크릿 값이 평문**으로 남습니다.
- 상태 파일을 로컬 디스크에만 두지 말 것. 머신 날아가면 복구 불가.
- 두 사람이 동시에 `apply` 하지 말 것. 락 없이 동시 실행하면 상태 파일이 깨집니다.

### 권장 구성 (Terraform 기준)

```hcl
terraform {
  backend "s3" {
    bucket         = "company-tf-state"
    key            = "prod/app/terraform.tfstate"
    region         = "ap-northeast-2"
    dynamodb_table = "tf-state-lock"
    encrypt        = true
  }
}
```

- **S3**: 상태 저장 (버저닝 + KMS 암호화 필수)
- **DynamoDB**: 분산 락
- **IAM**: 상태 파일 읽기/쓰기 권한은 CI 역할과 SRE에게만

!!! danger "상태 파일에는 시크릿이 남는다"
    `random_password`, `aws_secretsmanager_secret_version` 등이 만드는 값은 **상태 파일에 평문으로** 저장됩니다. 누구에게 상태 파일 읽기 권한이 있는지는 "누구에게 프로덕션 시크릿 읽기 권한이 있는지" 와 같습니다. 최소 권한 + KMS 암호화 + 접근 로깅을 반드시 적용하세요.

## 로컬 apply 금지 — CI가 apply의 유일한 경로

### 원칙

- 로컬에서 `terraform plan` 은 허용(읽기 전용, 상태 조회).
- **`terraform apply` 는 오직 CI** 에서 실행.
- CI는 **최소 권한** IAM 역할(OIDC)로 붙고, 환경별(dev/staging/prod)로 역할이 분리됨.

### 표준 워크플로우

```mermaid
sequenceDiagram
    participant Dev as 개발자
    participant CI as CI
    participant State as 상태 스토어
    participant Cloud as 클라우드

    Dev->>CI: PR 열기 (인프라 변경)
    CI->>State: terraform plan
    State-->>CI: 변경 계획
    CI-->>Dev: plan 결과를 PR 코멘트로
    Note over Dev: 리뷰 + 승인
    Dev->>CI: main 머지
    CI->>State: terraform apply
    State->>Cloud: 실제 반영
    Cloud-->>State: 상태 업데이트
    CI-->>Dev: 배포 완료 알림
```

- **plan 결과를 PR 코멘트로** 자동 포스팅하면 리뷰 품질이 크게 오릅니다. `terraform-docs`, `tflint`, `tfsec`/`checkov` 같은 정적 분석도 같이 붙이세요.
- `apply` 로그·종료 코드를 Slack 등에 알림.

!!! example "실무 사례 — 로컬 apply 한 번의 대가"
    한 엔지니어가 "plan만 돌려 보려고" 자기 머신에서 `terraform apply` 를 실수로 쳐서 프로덕션 VPC의 라우트 테이블이 수정되었습니다. 그런데 그 변경은 본인 브랜치에만 있었고 Git에 올라가지 않은 실험 코드였습니다. **상태 파일과 실제 리소스만 바뀌었고, 코드는 그 반영을 몰랐습니다.** 이후 다른 PR의 `apply` 가 "예기치 않은 drift" 라고 출력하며 되돌리려 했고, 5분 장애로 이어졌습니다. CI가 유일한 apply 경로였다면 일어나지 않았을 일입니다.

## 레이어링 — 블라스트 반경으로 분리

모든 인프라를 하나의 상태 파일에 넣으면 작은 변경 하나의 `plan` 에 수백 개 리소스가 떠서 리뷰가 불가능해지고, 한 번의 실수 반경이 전체가 됩니다. **변경 주기와 블라스트 반경**으로 레이어를 나눕니다.

```mermaid
graph TB
    L1[Layer 1: Foundation<br/>VPC, DNS, IAM 기반, KMS]
    L2[Layer 2: Data<br/>RDS, S3, ElastiCache, MSK]
    L3[Layer 3: Compute<br/>EKS, ALB, ASG, ECS]
    L4[Layer 4: Application<br/>Helm 릴리스, K8s 리소스]
    L1 --> L2
    L2 --> L3
    L3 --> L4
```

| 레이어 | 변경 주기 | 영향 범위 | 변경 난이도 |
|--------|-----------|-----------|-------------|
| Foundation | 분기 1회 | 전사 | 매우 높음 |
| Data | 월 수회 | 제품군 | 높음 |
| Compute | 주 수회 | 서비스 그룹 | 중간 |
| Application | 일 수회 | 단일 서비스 | 낮음 |

각 레이어는 별도 상태 파일·별도 IAM 역할·별도 승인 절차를 가집니다. 상위 레이어에서 하위가 출력(예: VPC ID, subnet IDs)을 참조하는 방식입니다.

## 환경 분리 전략 — workspace vs 디렉토리

### Workspace (같은 코드, 상태만 분리)

Terraform workspace를 써서 `dev`, `staging`, `prod` 를 같은 코드에서 변수만 바꿔 배포.

- 장점: 코드 중복 없음.
- 단점: 환경별 차이가 커지면 `count = var.env == "prod" ? 3 : 1` 같은 조건 분기가 폭발. 프로덕션만 변경할 때 staging까지 실수로 `apply` 할 위험.

### 디렉토리 분리 (환경별 루트 모듈)

```
infra/
  modules/            # 재사용 모듈
  envs/
    dev/              # 상태 파일 A
      main.tf
    staging/          # 상태 파일 B
      main.tf
    prod/             # 상태 파일 C
      main.tf
```

- 장점: 환경별로 `plan` 격리, 프로덕션 변경이 명시적, 환경 간 다른 값이 코드에 명확히 보임.
- 단점: 일부 중복, 모듈 버전 승격을 관리해야 함.

대부분의 실무 팀은 **디렉토리 분리 + 재사용 모듈** 패턴을 권장합니다.

## 리소스 태깅

모든 리소스에 최소 네 개 태그가 필수입니다.

| 태그 | 예시 | 용도 |
|------|------|------|
| `project` | `billing`, `search` | 제품·도메인 식별 |
| `env` | `dev`, `staging`, `prod` | 환경 구분 |
| `owner` | `team-payments` | 온콜·문의처 |
| `managed-by` | `terraform` | IaC 여부 표기 |

추가로 `cost-center`, `data-classification`, `slo-tier` 같은 태그를 비용·보안·안정성 관점에서 둡니다. 태깅이 일관되면 비용 분석, 보안 이벤트 대응, 태그 기반 IAM 정책이 모두 가능해집니다.

!!! tip "태깅은 정책(policy)으로 강제하라"
    "필수 태그" 를 문서에만 쓰면 지켜지지 않습니다. AWS `aws_organizations_policy`, Azure Policy, GCP Organization Policy 같은 **정책 엔진** 으로 미태깅 리소스 생성을 **거부** 하도록 설정하세요. Sentinel, OPA(Conftest), Checkov 같은 도구는 plan 단계에서 미리 막아 줍니다.

## 드리프트 감지

**드리프트(drift)** 는 "코드가 기술한 상태"와 "실제 클라우드 상태"가 어긋난 것입니다. 콘솔에서 누군가 급히 바꿨거나, 다른 팀의 Terraform이 같은 리소스를 건드렸을 때 발생합니다.

### 감지 주기

- **일 1회**: nightly `terraform plan -detailed-exitcode` 로 변경 여부 감지. 0이면 일치, 2이면 drift.
- **드리프트 발견 시 알림**: 팀 채널에 리소스·변경 요약 포스팅.
- **주 1회 점검 회의**에서 drift를 처리 방침과 함께 정리: (a) 코드에 반영하고 PR, (b) 되돌리기, (c) 리소스를 IaC 관리 밖으로 명시적으로 이동(`terraform state rm`).

### 드리프트 대처 순서

```mermaid
graph LR
    Detect[드리프트 감지] --> Classify{분류}
    Classify -->|정당한 변경| Adopt[코드에 반영하는 PR]
    Classify -->|실수·오용| Revert[apply 로 되돌림]
    Classify -->|Terraform 관리 X| Remove[state rm + 문서화]
```

## 시크릿은 상태 파일에 남는다는 경각심

IaC 도구가 만드는 시크릿(DB 비밀번호, API 키)은 **상태 파일에 평문으로 저장**됩니다. 대응 방법:

- **동적으로 조회**: AWS Secrets Manager / HashiCorp Vault에 먼저 저장해 두고 `data` 소스로 읽기(상태에 값 대신 ARN만 남음).
- **Sentinel/OPA 정책**으로 평문 시크릿 변수 사용을 차단.
- **상태 파일 접근은 최소 권한 + KMS 암호화 + audit log**. 누가 언제 읽었는지 추적 가능해야 함.
- 시크릿이 상태에 남았다면 **해당 시크릿은 즉시 로테이트**.

시크릿 관리 전반은 [시크릿 관리](../06-auth-security/secrets-management.md) 페이지와 함께 읽으세요.

## IaC 변경 PR 리뷰 시 체크리스트

시니어 엔지니어가 IaC PR을 볼 때 실제로 묻는 질문들입니다.

- [ ] `plan` 결과에 **의도한 리소스만** 변경되는가? (예상치 못한 replace/destroy가 있는가?)
- [ ] 보안 그룹·IAM 정책의 **새 allow 규칙**에 출처와 범위가 명확한가?
- [ ] 퍼블릭 노출(Public IP, `0.0.0.0/0` 등)이 생겼는가?
- [ ] **destroy/replace** 가 되는 리소스가 있는가? (데이터 유실 위험)
- [ ] 이름 변경·move block 사용 시 state 조작이 올바른가?
- [ ] 태그가 필수 4종 이상 붙어 있는가?
- [ ] 모듈 버전이 고정되었는가? (`version = "~> 1.4"` 정도)
- [ ] 시크릿·민감값이 하드코딩되지 않았는가?
- [ ] `count/for_each` 가 의도치 않게 기존 리소스를 재구성하지 않는가?

## 자주 하는 실수

!!! warning "실수 1 — `terraform destroy` 를 로컬에서"
    리소스를 지우고 싶을 때 `terraform destroy` 는 **모든 것을 지웁니다.** 특정 리소스만 지우려면 `terraform plan -destroy -target=...` 로 영향 범위를 먼저 확인하세요. 프로덕션에서는 destroy 금지 정책(`lifecycle { prevent_destroy = true }`)을 DB·상태 저장소에 걸어 두세요.

!!! warning "실수 2 — 같은 리소스를 두 곳에서 관리"
    팀 A의 Terraform과 팀 B의 CloudFormation이 같은 보안 그룹을 건드리면, 양쪽의 상태가 모두 "내 것이 맞다" 고 주장하며 서로의 변경을 덮어씁니다. 리소스 소유권은 **정확히 한 곳** 에서 가져야 합니다.

!!! warning "실수 3 — 상태 파일 수동 편집"
    `terraform.tfstate` 를 텍스트 에디터로 여는 순간 멈추세요. 상태 조작이 필요한 경우는 `terraform state mv`, `terraform state rm`, `terraform import`, `moved` 블록 중 하나로 합니다. 수동 편집은 **상태 파일을 손상시키는 가장 빠른 길** 입니다.

!!! warning "실수 4 — 모듈 버전 미고정"
    `source = "git::...//modules/vpc"` 처럼 브랜치 참조만 써두면, 다른 PR의 모듈 변경이 내 `apply` 에 예기치 않게 섞여 들어옵니다. 항상 태그·commit SHA로 버전을 고정하세요.

## 체크리스트

- [ ] 인프라 변경을 코드 리뷰·PR 프로세스로 수행한다. 콘솔에서 직접 만들지 않는다.
- [ ] 상태 파일이 **원격 + 암호화 + 락** 설정된 백엔드에 있다.
- [ ] `terraform apply` 는 CI에서만 실행된다.
- [ ] PR에 `plan` 결과가 자동 포스팅되고, 정적 분석(`tflint`, `checkov`/`tfsec`) 이 통과해야 머지 가능하다.
- [ ] 인프라가 블라스트 반경에 따라 레이어링되어 있다 (Foundation/Data/Compute/Application).
- [ ] 모든 리소스에 `project`, `env`, `owner`, `managed-by` 태그가 붙어 있다.
- [ ] 최소 일 1회 자동 드리프트 감지가 돌고, 결과가 팀 채널에 알림된다.
- [ ] 프로덕션 DB·상태 저장소에 `prevent_destroy` 가 걸려 있다.
- [ ] 재사용 모듈이 **태그/SHA로 버전 고정** 되어 참조된다.
- [ ] 시크릿 값이 상태 파일에 평문으로 남지 않도록 관리된다.

## 더 읽을거리

- *Terraform: Up & Running* — Yevgeniy Brikman
- *The Terraform Book* — James Turnbull
- HashiCorp 공식 "Recommended Practices"
- *Infrastructure as Code* — Kief Morris (O'Reilly)
- [Checkov](https://www.checkov.io/), [tfsec](https://aquasecurity.github.io/tfsec/), [Open Policy Agent](https://www.openpolicyagent.org/) 문서

---

**이로써 9장 완료.** 다음 챕터는 배포까지 나간 뒤, 피할 수 없이 찾아오는 장애와 그 학습입니다.

**Next:** [10장 — 장애 대응과 성장 →](../10-incident-career/index.md)
