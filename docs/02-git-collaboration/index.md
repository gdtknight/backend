---
title: Git과 협업 워크플로우
description: Git 내부 모델, 브랜치 전략, 커밋 컨벤션, PR 작성, 코드 리뷰 — 팀 사고 속도를 결정하는 5가지 주제
---

# 2. Git과 협업 워크플로우

Git은 단순한 "파일 버전 관리 도구"가 아닙니다. Git은 **팀이 변경을 설명·합의·보관하는 의사소통 프로토콜**입니다. 신입이 Git에서 더듬거리면 팀 전체가 더듬거립니다. 반대로 Git을 원리 수준에서 이해하면, 코드 리뷰·리팩터링·장애 대응이 전부 빨라집니다.

## Git 숙련도가 팀 사고 속도를 결정한다

같은 시간에 같은 기능을 만들어도, 브랜치 전략이 엉성한 팀은 **머지 지옥**에 갇히고, 커밋이 지저분한 팀은 **장애 원인을 추적**하지 못하며, 리뷰 문화가 없는 팀은 **조용한 기술 부채**가 쌓입니다. 이 챕터는 "Git 명령어 암기"가 아니라 **팀이 빠르게 사고하기 위한 Git 사용법**을 다룹니다.

!!! abstract "이 챕터의 목표"
    - Git의 **내부 모델**(blob/tree/commit/refs)을 그림으로 설명할 수 있다.
    - `rebase`와 `merge`의 차이를 언제 쓸지 결정 기준과 함께 말할 수 있다.
    - 커밋 메시지·PR 설명이 **6개월 뒤의 나에게도** 유용하도록 쓸 수 있다.
    - 리뷰어로 `[blocker] / [suggestion] / [nit] / [question]` 태그를 구분해 쓴다.

## 왜 "나중에 배우면" 안 되는가

- **잃어버린 커밋의 90%는 Git이 보관하고 있다.** 그러나 `git reflog` 를 모르면 복구할 수 없습니다.
- **브랜치 전략은 조직 구조의 반영입니다.** 모놀리식 팀이 trunk-based를 쓰면 갈등이 생기고, 소규모 팀이 Git Flow를 쓰면 과도한 오버헤드가 됩니다.
- **코드 리뷰는 가장 많은 학습이 일어나는 자리입니다.** 리뷰를 제대로 받지 못하면 1년이 지나도 같은 실수를 반복합니다.

## 챕터 맵

<div class="grid cards" markdown>

-   :material-graph: **Git 내부와 기본기**

    ---

    blob/tree/commit/refs의 실제 구조, 필수 명령어 20개, `reflog` 복구, rebase vs merge 결정 기준.

    [:octicons-arrow-right-24: 시작하기](git-basics.md)

-   :material-source-branch: **브랜치 전략**

    ---

    Git Flow / GitHub Flow / Trunk-based의 비교, 언제 무엇을 선택하는가, hotfix 싱크 절차.

    [:octicons-arrow-right-24: 시작하기](branching-strategy.md)

-   :material-format-list-checks: **커밋 컨벤션**

    ---

    Conventional Commits, gitmoji × commitlint 충돌, 50/72 규칙, breaking change 표기.

    [:octicons-arrow-right-24: 시작하기](commit-convention.md)

-   :material-source-pull: **PR 작성법**

    ---

    400줄 룰, 1 PR = 1 논리적 변경, 셀프 리뷰 체크리스트, Draft PR과 스택 PR.

    [:octicons-arrow-right-24: 시작하기](pull-request.md)

-   :material-eye-check: **코드 리뷰**

    ---

    리뷰어·리뷰이 에티켓, 태그별 의미, 우선순위, 2-approval 규칙, 24시간 SLA.

    [:octicons-arrow-right-24: 시작하기](code-review.md)

</div>

## 이 챕터를 읽기 전에 점검할 것

- [ ] 개인 GitHub/GitLab 계정에 SSH 키(ed25519)와 GPG/SSH 서명 키가 등록되어 있다.
- [ ] `git config --global user.name`, `user.email`이 **회사 이메일**로 설정되어 있다. (개인 repo는 별도 분리)
- [ ] `git config --global init.defaultBranch main` 이 설정돼 있다.
- [ ] `git config --global pull.rebase true` 를 썼을 때의 의미를 안다 (몰라도 이 챕터에서 설명합니다).
- [ ] 최근 1주일 내 `git reflog` 를 한 번이라도 본 적이 있다.

## 이 챕터를 마친 뒤 기대되는 상태

| 항목 | Before | After |
|------|--------|-------|
| 충돌 해결 | GUI에 의존, 무서워서 force push | `rebase -i` 로 정리, `--force-with-lease`로 안전하게 |
| 커밋 메시지 | "fix", "update", "wip" | `fix(auth): prevent null pointer in token refresh` |
| PR 크기 | 2000줄 대형 PR | 400줄 이내로 쪼갠 스택 PR |
| 리뷰 태그 | "이거 좀 이상한데요" | `[blocker] SQL 인젝션 가능` / `[nit] 변수명` |
| 복구 능력 | "reset --hard 했는데 어떡하죠" | `reflog` 로 10초 복구 |

## 실무에서 반복되는 질문

!!! question "rebase는 위험하다고 들었는데 정말인가요?"
    공유 브랜치에서는 위험합니다. 내 기능 브랜치(아직 누구도 체크아웃하지 않은)에서는 **권장**됩니다. 기준은 **"다른 사람이 이 브랜치를 fetch했을 가능성"** 입니다.

!!! question "커밋 메시지를 영어로 써야 하나요?"
    팀의 공식 언어를 따르되, **오픈소스 의존성이 될 가능성**이 있으면 영어로. 회사 내부 전용 프로젝트라면 한글도 괜찮습니다. 단, 섞어 쓰지 말고 **하나로 통일**하세요.

!!! question "리뷰가 안 달려요. 어떻게 해야 하나요?"
    PR을 작게 쪼개세요. 400줄 PR보다 100줄 4개가 훨씬 빨리 리뷰됩니다. 그리고 PR 설명에 "How to test"를 **리뷰어 관점**으로 쓰세요.

## 더 읽을거리

- *Pro Git* — Scott Chacon (전권 무료 공개, 특히 10장 "Git Internals")
- *Think Like (a) Git* — [think-like-a-git.net](https://think-like-a-git.net/)
- Atlassian Git Tutorials (branching workflow 비교)
- GitHub Flow 원문 — [githubflow.github.io](https://githubflow.github.io/)

---

**Next:** [Git 내부와 기본기 →](git-basics.md)
