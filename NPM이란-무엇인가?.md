## ⁉️[What's NPM](https://docs.npmjs.com/cli/v7/commands)
- `Node Package Manager`의 약자.
- 라이브러리를 관리한다.
- 자바스크립트를 사용해서 개발할때, 안전하게 사용할 수 있다.
- 잘짜여진 라이브러리도 있지만 💩같은 라이브러리도 존재한다.

### package.json
- `npm init` 명령어를 사용하면 package.json 파일이 생성된다.
- 라이브러리와 버전정보를 가지고 있다.
- `npm install` 명령어로 라이브러리를 다운받을 수 있다.

### NPX
- 따로 라이브러리를 pc에 저장하지 않고 바로 실행 가능하게 해준다.

### yarn
- npm의 문제를 개선하기위해 만듦.
- npm과 서로 호환이 가능하다.
<br />

## ✅NPM 시작하기
- `npm init` 명령어로 package.json 생성 
   - `package name: (npm)` 패키지 이름
   - `version: (1.0.0)`   버전                                                                                   
   - `description:` 프로젝트 설명                                                                            
   - `entry point:` (index.js) 어떤 파일이 시작점인지 설정                                                                       
   - `test command:`   test 명령어                                                                                      
   - `git repository:` git 주소                                                                                     
   - `keywords:` 나중에 npm으로 제공한다면 사람들이 검색할 키워드  
   - `author:` 제작사
   - `license: (ISC)` 
- `npm init --yes`를 사용하면 자동으로 옵션이 설정되어 만들어진다.
   <img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/2c5785ac-ae37-4375-a366-ed2aeb68b660" width="60%" height="auto" /> 
- `scripts{}`에 `"roxie": "node app"` 임의로 명령어를 지정했다면 `$npm run roxie`로 `run`을 붙여서 사용한다.
<br />

## 📃License(ISC)
- license의 종류 확인 : https://spdx.org/licenses/  
- ISC 정보(한국어) 확인 : https://www.olis.or.kr/license/Detailselect.do?lType=spdx&lId=1074
<br />

## 📑라이브러리 버전 관리
```
  1️⃣.   0️⃣.   0️⃣
Major  Minor  Patch
```
### Major 
- 보통은 major버전 1.0.0부터 시작.
- 기존 제품에서 정말 다른 기능들이 대거 수정되거나 추가 또는 1.0.0에서 동작하는 기능에 변경사항이 생겼을 경우.
- 2.0.0

### Minor  
- 작은 기능이 추가되어 배포할 경우.
- 1.1.0

### Patch
- 출시한 버전에 버그 또는 사소한 오류를 수정 후 재 배포할 경우.
- 1.0.1

### 버전 관리 Docs
https://docs.npmjs.com/about-semantic-versioning  
https://semver.npmjs.com/