## Commit 컨벤션
- 커밋 단위는 UI 구현 시 컴포넌트 단위, 기능 구현시 구현 하나로 한다.
- 커밋 메시지는 `키워드: 상세설명 (#이슈번호)` 로 한다.  
ex) `Feat: 로그인 기능 구현 (#7)`
- 키워드의 종류는 다음과 같다.
  - Chore: 빌드 테스트 업데이트, 라이브러리 추가 등 패키지 매니저 설정
  - Feat: 새로운 기능을 추가
  - Design: HTML, CSS 등 UI 디자인 변경
  - Perf: 성능 개선
  - Refactor: 프로덕션 코드 리팩토링
  - Fix: 버그(코드 오류 수정)
  - Docs: 문서 작성 및 수정
  - Remove: 파일만 삭제
  - Rename: 파일 및 폴더명 수정
  - Dir: 파일 및 폴더 구조 변경 시(추가, 삭제)
  - Style: 코드 포맷 변경, 코드 수정이 없는 경우
  - Wip: 완료되지 않은 중간에 커밋이 필요한 경우

## Branch 컨벤션
- Git Flow에서 `main`, `develop`, `feature` 브랜치만 활용한다.
- feature 브랜치명은 `feature/이슈번호`로 지정한다.  
ex) `feature/122`
- 각 브랜치의 역할은 다음과 같다.
  - main: 현재 서비스가 배포된 상태의 코드가 담긴 브랜치
  - develop: 다음에 배포할 버전의 서비스를 위한 코드가 담긴 브랜치
  - feature: 개별적으로 UI 및 기능 구현할 때 생성하는 브랜치

## GitHub 컨벤션
- 모든 개발을 시작할 때에는 Issues를 발행하여 팀원들과 공유한다.
- Pull Request 모든 팀원의 comment를 받고 merge한다.
- 본인의 Pull Request는 본인이 merge한다. 

<br>

## ESLint
### ESLint 적용한 이유
- 협업을 할 때 저마다의 코딩 스타일이 있어 여러 사람이 함께 코딩을 하면 차이가 발생하는데, ESLint는 문법 에러가 있으면 표시하여 점검해주고 하나의 코딩 스타일을 적용하여 설정하면 서로 다른 코딩 스타일을 통일 시킬 수 있다.
- 다양한 플러그인을 사용할 수 있어 새로운 규칙을 추가할 수 있고, 다른 회사나 사용자의 설정을 도입할 수 있다.
### Airbnb 스타일 가이드를 적용한 이유
- 매주 290만회 이상 다운로드 <a href='https://www.npmjs.com/package/eslint-config-airbnb'>(참고)</a>
- Airbnb 팀은 공백 사용, 명명 규칙, 적절한 캐싱 등에 대한 규칙을 규정하는 사내 코드 스타일 가이드를 개발하여 세세한 규칙을 통해 가독성과 관리 용이성을 우선하여 높은 수준의 코드를 작성할 수 있다.
  - <a href='https://airbnb.io/javascript/'>JavaScript Style Guide</a>
  - <a href='https://airbnb.io/javascript/react/'>React/JSX Style Guide</a>
  - <a href='https://airbnb.io/javascript/css-in-javascript/'>CSS-in-JavaScript Style Guide</a>

```
rules: {
    'react/destructuring-assignment': [0, 'always'],
    'react/prop-types': 'off',
    'react/jsx-no-useless-fragment': [2, { allowExpressions: true }],
    'import/no-cycle': 'off',
    'no-console': 'off',
    'no-unused-vars': 'off',
    'no-useless-concat': 'off',
    'react/no-unknown-property': 'off',
    'react/jsx-props-no-spreading': 'off',
  }
```

## Prettier
```
{
  "arrowParens": "always",
  "bracketSameLine": false,
  "bracketSpacing": true,
  "embeddedLanguageFormatting": "auto",
  "htmlWhitespaceSensitivity": "css",
  "insertPragma": false,
  "jsxSingleQuote": false,
  "printWidth": 80,
  "proseWrap": "preserve",
  "quoteProps": "as-needed",
  "requirePragma": false,
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "useTabs": false,
  "vueIndentScriptAndStyle": false
}
```
