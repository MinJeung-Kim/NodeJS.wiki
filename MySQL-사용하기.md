## [MySQL](https://dev.mysql.com/doc/refman/8.0/en/) 사용하기
### [MySQL](https://dev.mysql.com/downloads/) 설치
- https://velog.io/@bi-sz/MySQL-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0

### 스키마 정의 
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/8f08896e-f728-481e-ab9c-f020da70c3ec" width="65%" height="auto">  

### Node Server 연결
```
// server
$ npm i mysql2
```
 
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/534b970c-c587-4f9b-baf7-e95f6efd6dc4" width="65%" height="auto">

- 최상위 경로에 config.js파일 생성하여 필요한 환경변수 설정 후,
- db/database.js 파일에 MySQL연결 코드 작성.
- 데이터 받아오는 경로에서 쿼리로 조회, 수정, 삭제, 등록등을 할 수 있다.

```js
// config.js

import dotenv from "dotenv";
dotenv.config();

// 환경변수 설정을 안했을 경우 초기에 알 수 있는 함수.
function required(key, defaultValue = undefined) {
  // key가 있으면 key를 쓰고 defaultValue가 undefined가 아니면 defaultValue사용.
  const value = process.env[key] || defaultValue;
  if (value == null) {
    throw new Error(`key ${key} is undefined`);
  }
  return value;
}

export const config = {
  ...,
  db:{
    host: required('DB_HOST'),
    user: required('DB_USER'),
    database: required('DB_DATABASE'),
    password: required('DB_PASSWORD'),
  }
};
```