## Commit 컨벤션
- 커밋 단위는 UI 구현 시 컴포넌트 단위, 기능 구현시 구현 하나로 한다.
- 커밋 메시지는 `#이슈번호 - 키워드: 상세설명`으로 한다.  
ex) `#7 - Feat: 로그인 기능 구현`
- 키워드의 종류는 다음과 같다.
  - Chore: 빌드 테스트 업데이트, 라이브러리 추가 등 패키지 매니저 설정
  - Feature: 새로운 기능을 추가
  - Design: HTML, CSS 등 UI 디자인 변경
  - Perf => 성능 개선
  - Refactor => 프로덕션 코드 리팩토링
  - Fix => 버그(코드 오류 수정)
  - Docs => 문서 작성 및 수정
  - Remove => 파일만 삭제
  - Rename => 파일 및 폴더명 수정
  - Dir => 파일 및 폴더 구조 변경 시(추가, 삭제)
  - Style => 코드 포맷 변경, 코드 수정이 없는 경우

## Branch 컨벤션
- Git Flow에서 `main`, `develop`, `feature` 브랜치만 활용한다.
- feature 브랜치명은 `feature-이슈번호`로 지정한다.
- 각 브랜치의 역할은 다음과 같다.
  - main: 현재 서비스가 배포된 상태의 코드가 담긴 브랜치
  - develop: 다음에 배포할 버전의 서비스를 위한 코드가 담긴 브랜치
  - feature: 개별적으로 UI 및 기능 구현할 때 생성하는 브랜치

## GitHub 컨벤션
- 모든 개발을 시작할 때에는 Issues를 발행하여 팀원들과 공유한다.
- Pull Request 모든 팀원의 comment를 받고 merge한다.
- 본인의 Pull Request는 본인이 merge한다. 