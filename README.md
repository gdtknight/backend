# 백엔드 신입 온보딩 매뉴얼

10년차 백엔드 시니어가 정리한, **신입 백엔드 엔지니어가 가장 먼저 알아야 할 것들**을 10개 챕터로 구성한 온보딩 매뉴얼입니다. [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) 기반 정적 사이트이며 GitHub Pages로 배포됩니다.

## 챕터 구성

1. 개발 환경과 도구
2. Git과 협업 워크플로우
3. 언어와 런타임 기초
4. 네트워크와 API 설계
5. 데이터베이스와 SQL
6. 인증·인가와 보안
7. 테스트와 품질
8. 관찰성 (로깅·메트릭·트레이싱)
9. 배포와 CI/CD
10. 장애 대응과 성장 로드맵

## 로컬에서 실행

```bash
# Python 3.10+ 권장
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 핫 리로드 개발 서버
mkdocs serve

# 정적 사이트 빌드 (./site 에 생성)
mkdocs build --strict
```

브라우저에서 `http://127.0.0.1:8000` 으로 접속하면 실시간 반영됩니다.

## GitHub Pages 배포

`main` 브랜치에 push 하면 `.github/workflows/deploy.yml` 이 자동으로 빌드 후 Pages 로 배포합니다. 최초 1회는 GitHub 저장소의 **Settings → Pages → Build and deployment → Source** 를 **GitHub Actions** 로 설정해야 합니다.

## 디렉토리 구조

```
.
├── mkdocs.yml                  # 사이트 설정 / 내비게이션
├── requirements.txt            # MkDocs + 확장
├── .github/workflows/deploy.yml
└── docs/
    ├── index.md                # 홈
    ├── 01-dev-environment/
    ├── 02-git-collaboration/
    ├── 03-language-runtime/
    ├── 04-network-http-api/
    ├── 05-database-sql/
    ├── 06-auth-security/
    ├── 07-testing/
    ├── 08-observability/
    ├── 09-deployment-cicd/
    └── 10-incident-career/
```

## 기여

- 오탈자·추가 설명: 부담 없이 PR 주세요.
- 각 챕터는 **언어·프레임워크 불문**의 범용 원칙을 다룹니다. 특정 스택 예시는 별도 부록 문서로 분리해주세요.

## 라이선스

내부 교육 자료. 외부 배포 시 별도 협의 필요.
