
## npm & yarn 설치

### Node.js 설치
[node.js](https://nodejs.org/ko/) 사이트를 통해 설치

### yarn 설치
`npm`이 잘 설치되었다는 가정하에 `cmd`혹은 `bash`에서 아래 명령어로 `yarn`을 설치할 수 있다.
```bash
npm i -g yarn
```
> i : install, `npm i` == `npm install`  
> -g : global 설치, 없을 시 local로 설치  
> global 설치 시 사용자가 node를 설치한 node_modules에 설치되어 어디에서나 사용할 수 있고 local 설치 시 현재 폴더의 node_modules에 설치되어 해당 경로에서만 사용할 수 있다.

#### 설치 완료
```bash
$ npm i -g yarn

> yarn@1.22.10 preinstall C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn
> :; (node ./preinstall.js > /dev/null 2>&1 || true)

C:\Users\clemado1\AppData\Roaming\npm\yarnpkg -> C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn\bin\yarn.js
C:\Users\clemado1\AppData\Roaming\npm\yarn -> C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn\bin\yarn.js
+ yarn@1.22.10
added 1 package in 0.619s
```

#### 환경 변수 설정
설치 완료 후 `yarn`을 찾을 수 없다면 환경 변수 설정이 필요하다.
```bash
$ yarn --version
bash: yarn: command not found
```
고급 시스템 설정 -> 환경 변수 `C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn\bin` (예시) 등록

## vue-cli 설치
Vue.js 개발을 위한 표준 도구

```bash
$ npm i -g @vue/cli
```

## Vue.js 프로젝트 생성 및 연동

<details>
<summary>생성 완료</summary>


</details>

## build

Vue 프로젝트의 build path를 Spring Boot의 폴더로 지정했기 때문에 `resources\static` 아래 파일이 생성된다.

```bash
$ cd neims/front
$ yarn build
 DONE  Build complete. The ..\src\main\resources\static directory is ready to be deployed.
```
