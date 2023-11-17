# GIT 규칙

# Git Branch 전략

## Git Flow 전략

- main: 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- [보류] hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

main → develop → front(back) → feat-b/deploy

- main → jenkins(hook 적용) (배포 브랜치)
- develop
    - feat-FE/login
    - feat-BE/logout

## Branch 규칙

- feat-파트/기능
- **ex) feat-FE/login**

## PR 규칙

- [FEATURE] : 새로운 기능 추가
- [BUG] : 버그 수정
- [FIX] : 코드 로직 수정
- [DOCS] : 문서 수정
- [STYLE] : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- [DESIGN] : CSS 수정
- [REFACTOR] : 코드 리펙토링
- [TEST] : 테스트 코드, 리펙토링 테스트 코드 추가
- [CHORE] : 빌드 업무 수정, 패키지 매니저 수정
- [DEPLOY] : 배포 업무

# Commit

<aside>
📌 commit 은 최대한 촘촘히 & 가능한 많이 하기

</aside>

### 작성 규칙

```
타입 제목

본문
```

- 타입과 제목은 필수.
- 본문은 선택. 영어 또는 한글로 작성
- 아래 이모지 중 하나를 선택하여 타입에 작성
- MR 규칙과 동일하되 깃모지 쓰기
- 나중에 notion에 쓸 깃모지 정리하기
    
    [[Gitmoji의 이모지설명](https://www.notion.so/cd4ba702a2bb4dab8c3d4076a6854739?pvs=21)](https://www.notion.so/cd4ba702a2bb4dab8c3d4076a6854739?pvs=21)