## 문제 상황

yarn berry를 사용하면 node_modules 폴더가 생기지 않는다고 하는데 우리는 왜 생기는걸까?

### 1. yarn berry 설치

프로젝트 환경설정할 때 아래와 같은 명령어를  입력했어야 했는데 누락이 되었다.

```bash
$ yarn set version berry
```

해당 명령어를 입력하면 yarn version이 3.3.0 으로 변경 된 것을 확인할 수 있다.

### 2. npm 기반 의존성 관리 삭제

<img width="191" alt="스크린샷 2022-12-10 오후 4 01 22" src="https://user-images.githubusercontent.com/101461874/210690169-2a0ada57-54be-4851-91ac-56bc3c88c149.png">


```bash
$ rm -rf node_modules
$ rm -rf package-lock.json
```

```bash
$ yarn install
```

이렇게 해도 node_modules 폴더가 생성되는데 앞서 설정을 잘못하고 사용하였기 때문에 기존에 의존하고 있던 파일들이 있었고 .yarnrc.yml 파일을 보면 nodeLinker(노드 패키지를 설치하는데 어떤 링커를 사용할지 명시하는 속성)가 node_modules로 자동으로 추가되어있다.

```yaml
// 기존 .yarnrc.yml 파일

nodeLinker: node_modules
yarnPath: .yarn/releases/yarn-3.3.0.cjs
```

### 3. nodeLinker 변경

yarn berry의 핵심은 Plug n Play(PnP) 전략이기 때문에 pnp모드로 디펜던시 모듈을 설치하여 기존처럼 node_modules로 디펜던시 모듈들이 설치되지 않고, 필요한 라이브러리 모듈들이 .yarn/.cache 디렉토리에 zip 아카이브 파일로 관리하게 되며 zip으로 된 각 모듈의 의존성 트리 정보들은 .pnp.cjs 파일로 관리하게 된다.

```yaml
// .yarnrc.yml 파일 수정

nodeLinker: 'pnp'
```

```bash
$ yarn cache clean
```

**만난 에러 : `styled-components` module not found error**

![Untitled](https://user-images.githubusercontent.com/101461874/210690404-f99371f0-19bb-4a76-b4f0-63a2d7802291.png)


ProjectName(현재 프로젝트)에서 사용 중인 styled-components가 하위 의존성 모듈로 react-is를 필요로 하는데, 실제로 styled-components 라이브러리 내에서 하위 디펜던시로 react-is를 명시하지 않은 상태이기 때문에 발생하는 문제이다.

해결 방법 :

```bash
$ yarn add react-is
```

### 결과

zero-install을 통해 기존 5~6초 걸리던 작업이 2초로 단축  

![Untitled (1)](https://user-images.githubusercontent.com/101461874/210690421-6ca1a787-5a07-4cae-acf0-852233b3ef19.png)
