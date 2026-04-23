---
title: 장애 대응과 성장
description: 장애를 학습 자산으로 바꾸는 blameless 문화와, 신입에서 시니어로 가는 3년 로드맵
---

# 10. 장애 대응과 성장

장애는 "피해야 할 실패"가 아니라 **"시스템이 우리에게 가르치는 언어"** 입니다. 어떤 시스템도 복잡도가 일정 수준을 넘으면 예측 못한 방식으로 깨지고, 성숙한 팀은 그 깨짐에서 가장 많이 배웁니다. 이 챕터는 장애 대응 프로토콜, 온콜, 포스트모템을 다루고 마지막으로 신입이 시니어로 가는 길을 정리합니다.

## 왜 이게 중요한가

많은 신입이 첫 SEV1 장애에서 당황합니다. 평소에 쓰는 슬랙·지라·코드 리뷰 감각은 장애 현장에서 무력합니다. 장애는 **시간 제약·불완전한 정보·여러 사람의 병렬 작업·사용자 영향**이라는 네 가지 압력이 동시에 누르는 상황이고, 여기에는 별도의 프로토콜과 근육이 필요합니다.

한편 장애 후의 학습이 훨씬 중요합니다. **blameless postmortem** 은 "누가 실수했나" 가 아니라 **"어떤 시스템이 그 실수를 가능하게 했나"** 를 묻는 도구입니다. 사람은 완벽해질 수 없지만 시스템은 점진적으로 개선될 수 있습니다.

!!! abstract "이 챕터의 목표"
    - SEV 등급을 구분하고, Incident Commander 중심의 역할 분담을 설명할 수 있다.
    - "먼저 완화, 나중에 원인" 원칙을 체화한다.
    - 건강한 온콜이 무엇인지 숫자로 말할 수 있다.
    - 신입에서 3년 내 반드시 쌓아야 할 경험 다섯 가지를 안다.

## 챕터 맵

<div class="grid cards" markdown>

-   :material-fire-alert: **장애 대응 프로토콜**

    ---

    SEV 등급, Incident Commander, Detect → Triage → Mitigate → Resolve → Review, 커뮤니케이션 템플릿.

    [:octicons-arrow-right-24: 시작하기](incident-response.md)

-   :material-phone-ring: **온콜과 포스트모템**

    ---

    로테이션 설계, 알람 튜닝, 건강한 온콜 지표, blameless postmortem 템플릿과 5 Whys.

    [:octicons-arrow-right-24: 시작하기](on-call.md)

-   :material-account-group: **소프트 스킬**

    ---

    질문 잘하기, 에스컬레이션 타이밍, 1on1 활용, 문서화 습관, "바쁨"이 아니라 "결과"로 말하기.

    [:octicons-arrow-right-24: 시작하기](soft-skills.md)

-   :material-stairs-up: **시니어로 가는 로드맵**

    ---

    연차별 기대치, IC vs Management 트랙, 3년 내 반드시 할 일, 학습 루틴.

    [:octicons-arrow-right-24: 시작하기](senior-roadmap.md)

</div>

## 이 챕터를 읽기 전에 점검할 것

- [ ] 관찰성 챕터(8장)를 한 번 훑어 보았다. 로그·메트릭·트레이스를 구분해 말할 수 있다.
- [ ] 우리 팀의 온콜 스케줄과 알람 채널을 알고 있다.
- [ ] 장애 발생 시 누구에게 에스컬레이션하는지(팀 리드? SRE?) 알고 있다.
- [ ] 포스트모템이 남아 있는 공유 공간(Wiki/Notion/Confluence)을 알고 있다.

!!! note "아직 온콜 당번이 아니더라도"
    신입 기간 동안은 **shadow 온콜**(선배 옆에서 관찰만)을 경험해 두는 것이 좋습니다. 실제 장애의 호흡, 대화법, 결정 속도를 체감할 수 있는 가장 빠른 길입니다.

## 이 챕터를 마친 뒤 기대되는 상태

| 항목 | Before | After |
|------|--------|-------|
| 장애 감지 | "이상하네?" 라며 혼자 디버깅 | SEV 등급으로 분류 후 IC 소환 |
| 대응 순서 | 원인 파악 먼저 → 대응 | 완화 먼저 → 원인은 그 뒤 |
| 커뮤니케이션 | 불규칙한 슬랙 업데이트 | 15분 주기 구조화 업데이트 |
| 포스트모템 | "누가 잘못했나" | "어떤 시스템이 허용했나" |
| 온콜 피로 | "또 새벽 3시 알람..." | 알람 튜닝 PR로 근본 해결 |
| 성장 목표 | 모호한 "열심히 하겠다" | 3년 체크리스트로 구체화 |

## 더 읽을거리

- Google SRE Book — Part III "Practices" 전체, 특히 "Managing Incidents" 장
- *The Field Guide to Understanding Human Error* — Sidney Dekker
- *Learning from Incidents in Software* — Nora Jones 외
- *The Staff Engineer's Path* — Tanya Reilly (다음 단계를 준비할 때)
- *An Elegant Puzzle* — Will Larson (엔지니어링 조직의 운영)

---

**Next:** [장애 대응 프로토콜 →](incident-response.md)
