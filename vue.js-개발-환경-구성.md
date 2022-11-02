
## npm & yarn 설치

### Node.js 설치
[프론트엔드 개발환경의 이해: NPM](https://jeonghwan-kim.github.io/series/2019/12/09/frontend-dev-env-npm.html) (여유가 된다면 연재 전체를 읽어볼 것)

&nbsp;

#### yarn 설치
`npm`이 잘 설치되었다는 가정하에 `cmd`혹은 `bash`에서 아래 명령어로 `yarn`을 설치할 수 있다.
```bash
npm i -g yarn
```
> i : install, `npm i` == `npm install`  
> -g : global 설치, 없을 시 local로 설치  
> global 설치 시 사용자가 node를 설치한 node_modules에 설치되어 어디에서나 사용할 수 있고 local 설치 시 현재 폴더의 node_modules에 설치되어 해당 경로에서만 사용할 수 있다.

&nbsp;

##### 설치 완료
```bash
$ npm i -g yarn

> yarn@1.22.10 preinstall C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn
> :; (node ./preinstall.js > /dev/null 2>&1 || true)

C:\Users\clemado1\AppData\Roaming\npm\yarnpkg -> C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn\bin\yarn.js
C:\Users\clemado1\AppData\Roaming\npm\yarn -> C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn\bin\yarn.js
+ yarn@1.22.10
added 1 package in 0.619s
```
&nbsp;

##### 환경 변수 설정
설치 완료 후 `yarn`을 찾을 수 없다면 환경 변수 설정이 필요하다.
```bash
$ yarn --version
bash: yarn: command not found
```
고급 시스템 설정 -> 환경 변수 `C:\Users\clemado1\AppData\Roaming\npm\node_modules\yarn\bin` (예시) 등록
