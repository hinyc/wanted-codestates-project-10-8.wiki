# 커밋 메시지
1. 제목과 본문을 빈 행으로 구분.
2. 제목은 영문 기준 50자 본문은 72자로 제한 (한글가능).
3. 제목 첫글자를 대문자로 작성.
4. 제목 끝에 . 는 금지.
5. 제목은 명령어로 작성.
6. 본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지 에 맞추어 작성.
---
# commit rule
- Feat : 새로운 기능 추가
- Fix : 버그 수정, 기능 수정
- Refactor : 코드 리팩토링 (변수명 수정 등)
- Design : CSS 등 사용자 UI 디자인 변경
- Style : 코드 스타일 변경, 코드 자체 변경이 없는 경우 (코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
- Remove : 파일 또는 코드, 리소스 제거
- Resource : 이미지 리소스, prefab 등의 코드와 상관없는 리소스 추가
- Chore: 빌드 업무 수정, 패키지 매니저 수정, 그 외 자잘한 것 수정 (예: package.json, gitignore 수정) 

* 언어: 한글
[Action] #[이슈번호] [task title] + [optional message]

`[Feat] #5321 로그인 기능구현`
---

# Git 규칙

- 새로운 기능은 새로운 feature 브랜치(branch)에서 작업
- dev에서 브랜치 생성
- main에 직접 푸시 X / 풀 리퀘스트 O
- 병합 후, 로컬과 원격에 있는 feature 브랜치 삭제
- feature 브랜치의 빌드 검사 / 코드 스타일 체크 등 모든 테스트 통과 검증 후 Pull Request 
- // 모두다시 Pull 받아서 버전 통일 
- .gitignore 사용
- dev과 main 브랜치 보호
- 전체 파일을 add 하지 않는다. ex) git add . -> X

---
# PR 규칙
- 새로운 모듈 설치시 PR message에 반드시 기재
- PR 올리기전에 branch 반드시 확인
- PR 올릴 경우 팀원들에게 공유
- PR 올릴 때 issue 카드 링크해서 작성
- 팀원에게 코드 리뷰 받은 뒤 본인이 merge

* 언어: 한글
[Action] #[이슈번호] [task title] + [optional message]
`[Feat] #5321 로그인 기능구현`

---
# 이름 규칙
- 변수 이름 : Camel-case

**줄임말사용하지 않고 구체적인 이름사용하기** 
> `clientLogin`


- 파일 & 생성자 이름 : Pascal-case
> `ClientSide`
---
# Stack Version
```
[Common]
- node 
  v16.13.0
- npm 
  v8.1.0
```