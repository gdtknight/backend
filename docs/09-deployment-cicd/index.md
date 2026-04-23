---
title: 배포와 CI/CD
description: 하루 10번 배포하고도 잠을 잘 잘 수 있는 파이프라인을 만드는 원리
---

# 9. 배포와 CI/CD

배포는 "금요일 오후에 하지 않는 행사"가 아니라, **하루 10번도 가능해야 하는 일상 작업**입니다. 이 차이를 만드는 것은 의지나 용기가 아니라 파이프라인·배포 전략·자동화의 조합입니다. 이 챕터는 코드가 개발자의 머신을 떠나 프로덕션에서 사용자 요청을 받기까지의 여정을 다룹니다.

## 왜 이게 중요한가

수동 배포는 "사고 대기 행렬"입니다. 릴리스 주기가 길어질수록 한 번에 나가는 변경량이 늘고, 변경량이 늘면 장애 원인 특정이 어려워지며, 원인 특정이 어려워지면 롤백이 늦어집니다. 반대로 **작게 자주 배포**하면 각 변경의 영향 반경이 작고, 롤백도 1분 안에 끝납니다.

이 원리를 정량화한 것이 Google DORA 팀의 **4 Key Metrics** 입니다.

| 지표 | 엘리트 팀 | 저성과 팀 | 의미 |
|------|-----------|-----------|------|
| Deployment Frequency | 하루 여러 번 | 월 1회 미만 | 릴리스 주기 |
| Lead Time for Changes | 1시간 미만 | 6개월 이상 | 커밋 → 프로덕션까지 |
| Change Failure Rate | 0–15% | 46–60% | 배포가 장애를 일으키는 비율 |
| Mean Time to Restore | 1시간 미만 | 1개월 이상 | 장애 복구 시간 |

이 네 지표는 상호 강화됩니다. 자주 배포할수록 각 배포의 실패 확률은 낮아지고, 장애가 나도 빠르게 복구됩니다. **느리게, 크게, 드물게** 가 아니라 **빠르게, 작게, 자주** 가 안전한 운영입니다.

!!! abstract "이 챕터의 목표"
    - 컨테이너 이미지가 무엇이며 왜 "빌드 한 번, 여러 환경" 원칙이 지켜져야 하는지 설명할 수 있다.
    - 표준 CI/CD 파이프라인 단계(lint → build → test → scan → deploy)를 설계할 수 있다.
    - 롤링·블루그린·카나리아의 트레이드오프를 상황별로 선택할 수 있다.
    - IaC로 관리되지 않는 리소스는 "존재하지 않는 것으로 간주" 한다는 원칙을 체득한다.

## 챕터 맵

<div class="grid cards" markdown>

-   :material-cube-outline: **컨테이너 기본**

    ---

    이미지·레이어의 내부 구조, 멀티 스테이지 빌드, non-root 실행, 취약점 스캔.

    [:octicons-arrow-right-24: 시작하기](containers.md)

-   :material-pipe: **CI/CD 파이프라인**

    ---

    표준 파이프라인 단계, PR 체크 15분 룰, build-once-promote 원칙, 품질 게이트.

    [:octicons-arrow-right-24: 시작하기](ci-cd.md)

-   :material-rocket-launch-outline: **배포 전략**

    ---

    롤링·블루그린·카나리아·쉐도우 비교, DB 마이그레이션 순서, 자동 롤백 기준.

    [:octicons-arrow-right-24: 시작하기](deployment-strategies.md)

-   :material-file-code-outline: **IaC와 환경 관리**

    ---

    Terraform/Pulumi/CDK 비교, 레이어링, 원격 상태와 락, 드리프트 감지.

    [:octicons-arrow-right-24: 시작하기](infrastructure-as-code.md)

</div>

## 이 챕터를 읽기 전에 점검할 것

- [ ] 내가 만든 애플리케이션을 로컬에서 Docker 이미지로 빌드할 수 있다.
- [ ] 우리 조직의 CI 시스템(GitHub Actions / GitLab CI / Jenkins 등)에서 내 PR이 어떤 단계를 통과하는지 안다.
- [ ] "스테이징과 프로덕션이 같은 이미지를 쓴다"는 말의 의미를 이해한다.
- [ ] `kubectl` 로 파드 로그를 보고 들어갈 수 있다. (8장 관찰성 선수 지식)

!!! warning "이 챕터의 전제 — 컨테이너·K8s 중심"
    이 문서는 컨테이너 기반 배포(Docker/OCI + Kubernetes 또는 유사 오케스트레이터)를 전제로 합니다. VM 기반·서버리스 환경이라면 원리는 동일하지만 구체 도구는 팀 위키를 함께 참고하세요.

## 이 챕터를 마친 뒤 기대되는 상태

| 항목 | Before | After |
|------|--------|-------|
| 배포 | "배포일"이라는 이벤트 | 하루 수 회의 일상 작업 |
| 롤백 | 이전 브랜치를 찾아 재빌드 (30분+) | 이전 이미지 태그로 전환 (1분) |
| 인프라 변경 | 콘솔 클릭 후 "누가 언제 바꿨지?" | PR → `plan` 리뷰 → `apply` |
| 신규 환경 생성 | 수동으로 반나절 | IaC로 30분 |
| 장애 시 배포 중단 | 슬랙 공지로만 | 헬스체크 실패 시 자동 롤백 |

## 더 읽을거리

- *Accelerate* — Nicole Forsgren, Jez Humble, Gene Kim (DORA 지표의 근거)
- *Continuous Delivery* — Jez Humble, David Farley (이 분야의 원전)
- *The DevOps Handbook* — Gene Kim 외
- Google SRE Book — 특히 "Release Engineering" 챕터 (무료 공개)

---

**Next:** [컨테이너 기본 →](containers.md)
