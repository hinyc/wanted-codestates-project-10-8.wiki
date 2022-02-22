# commit rule

- Feat : 새로운 기능 추가
- Fix : 버그 수정, 기능 수정
- Refactor : 코드 리팩토링 (변수명 수정 등)
- Style : 코드 스타일 변경, 코드 자체 변경이 없는 경우 (코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
- Remove : 파일 또는 코드, 리소스 제거
- Resource : 이미지 리소스, prefab 등의 코드와 상관없는 리소스 추가
- Chore: 빌드 업무 수정, 패키지 매니저 수정, 그 외 자잘한 것 수정 (예: package.json, gitignore 수정) 

* 언어: 한글
[Action] #[이슈번호] [task title] + [optional message]
`[Feat] #5321 로그인 기능구현`
---
# Git 규칙
feature 브랜치(branch)에서 작업
develop에서 브랜치 생성
develop과 master에 직접 푸시 X / 풀 리퀘스트 O
Pull Request 생성 전 리베이스하는 동안 잠재적인 충돌 제거
병합 후, 로컬과 원격에 있는 feature 브랜치 삭제
feature 브랜치의 빌드 검사 / 코드 스타일 체크 등 모든 테스트 통과 검증 후 Pull Request
.gitignore 사용
develop과 master 브랜치 보호
전체 파일을 add 하지 않는다. ex) git add . -> X

---
# PR 규칙

새로운 모듈 설치시 PR message에 반드시 기재
PR 올리기전에 branch 반드시 확인
PR 올릴 경우 팀원들에게 공유
PR 올릴 때 issue 카드 링크해서 작성
팀원에게 코드 리뷰 받은 뒤 본인이 merge