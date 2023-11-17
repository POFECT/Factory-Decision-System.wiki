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

```markdown
## PR Description :page_facing_up:

### 목적

- 무슨 이유로 코드를 변경했는지
  
### 주요 변경사항
  
- [x] 변경사항(1)
- [x] 변경사항(2)
- [x] 변경사항(3)
  
### 리뷰 요청 (없으면 삭제)

- 어떤 부분에 리뷰어가 집중하면 좋을지
  
### 이슈 (없으면 삭제)
  
- 어떤 위험이나 장애가 발견됐는지
```

# Commit

<aside>
📌 commit 은 최대한 촘촘히 & 가능한 많이 하기

</aside>

### 작성 규칙

```
[타입] 내용
ex) [feat] 로그인 기능

feat 새로운 기능 추가 구현
chore 개발환경
style UI/UX 개발
fix 에러 수정
refactor 코드 리팩토링
docs 문서작성 ex 리드미
update  이름 수정 또는 파일 삭제 등 전체에 적용되는 간단한 변경사항갱신 #125

```

- 타입과 제목은 필수.
- 본문은 선택. 영어 또는 한글로 작성