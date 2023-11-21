## 🛢️MongoDB v6.3
- 오브젝트 형태로 저장.
- 관련있는 데이터는 collections로 저장된다.
- 하나의 데이터를 독립적으로 만드는 것이 중요하다.
- 🌟쿼리의 성능을 위해서 관계를 형성하는 것보다 정보를 중복으로 갖는 것을 선호 한다. 
<br />

## 🦖[MongoDB](https://www.mongodb.com/docs/drivers/node/current/quick-start/) 사용하기
### 1. MongoDB free 가입 후 database 생성.
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/99d39fe1-d847-4a18-9a6c-65c299efe87e" width="60%" height="auto">  

- 비밀번호 확인 방법
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/3cb34058-112c-4bc4-a69a-1e6f95ea0cf4" width="60%" height="auto"> 

### 2. MongoDB 연결 - [Node Driver](https://www.mongodb.com/docs/drivers/node/current/) 
```
$ npm install mongodb@6.3
```
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/340003a1-a79a-40ae-81bf-51c121df5bc7" width="60%" height="auto">   


```js
// db/database.js

import MongoDb from "mongodb";
import { config } from "../config.js";

export async function connectDB() {
  return MongoDb.MongoClient.connect(config.db.host) //
    .then((client) => client.db);
}

// app.js

connectDB()
  .then((db) => {
    console.log("init!", db);
    const server = app.listen(config.host.port);
    initSocket(server);
  })
  .catch(console.error);
```
  
