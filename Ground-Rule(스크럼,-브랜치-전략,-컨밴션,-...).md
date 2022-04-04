# 스크럼

- 10:00 ~ 10:30 - 아침 스크럼 (금일 컨디션, 팀 별 할 일 공유)
- 17:30 ~ 18:00 - 저녁 스크럼 (오늘 한 일 공유)
- +a) 그 외 긴급 회의 소집 또는 자율적인 야근(?)

# 브랜치 전략

- `team-01` : 운영 서버 배포 브랜치
- `develop` : 안드로이드 & 백엔드 공통 작업 브랜치 (공동 문서, 임시)
- `develop-Android` : 안드로이드 개발 브랜치
- `develop-BE` : BE 개발 브랜치
- `feature/{소속}`
    - `feature/{소속}/{내용}`
    - `예) feature/Android/board_view`
    - 예) `feature/BE/hello_api`
- 작업 순서 예
    - develop-BE 브랜치에서 기능을 구현하고자 한다.
    - feature/BE/hello_api 브랜치를 생성하고 코드 작업이 끝났다.
    - develop-BE에 PR 보낸다.
    - PR 리뷰 후 merge 한다.
    - 이때 merge는 `—no—ff` [옵션](https://stackoverflow.com/questions/9069061/what-effect-does-the-no-ff-flag-have-for-git-merge/21717431#21717431)으로 하여 develop 브랜치에 feature 단위 머지 커밋을 남긴다
        - feature/BE/hello_api 브랜치 삭제
        - 연관된 issuse, github Project가 있다면 closed, Done으로 변경한다.

**참고 : [A successful git branching model](http://dogfeet.github.io/articles/2011/a-successful-git-branching-model.html)**

---

# 커밋 컨밴션

```text
<type>(<scope>): <subject>
<BLANK LINE>
<body>
<BLANK LINE>
<footer>

e.g.
feat: 00 기능 구현

- 00 클래스 구조 설계
- 00 메서드 기능 구현

Closes #5
```

- feat : 새로운 기능 추가
- fix : 버그 수정
- docs : 문서 관련
- style : 스타일 변경 (포매팅 수정, 들여쓰기 추가, …)
- refactor : 코드 리팩토링
- test : 테스트 관련 코드
- build : 빌드 관련 파일 수정
- perf : 성능 개선
- chore : 그 외 자잘한 수정

**참고 : [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit)**

# Github 세팅

## Projects

- 소속 별 하나씩 Project 생성 및 관리

## Issues

- Issues Templates 생성 (.github 폴더)
- 각 Issues에 소속 라벨과 내용 라벨 추가하여 사용 (e.g. BE팀의 Bug Issues라면 `BE` , `Bug` 라벨 추가)
- Issues 생성 시 Projects와 연결

## PR

- PR Templates 생성 (.gihub 폴더)
- PR 생성 시 Issues와 연결
