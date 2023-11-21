## ⁉️What's [Sequelize](https://sequelize.org/docs/v6/)
- promise를 베이스로한 Node.js [ORM](https://github.com/MinJeung-Kim/NodeJS/wiki/Database%EB%9E%80%3F#orm--odm)이다.
- [Postgres](https://en.wikipedia.org/wiki/PostgreSQL), [MySQL](https://en.wikipedia.org/wiki/MySQL), [MariaDB](https://en.wikipedia.org/wiki/MariaDB), [SQLite](https://en.wikipedia.org/wiki/SQLite), [Microsoft SQL Server](https://en.wikipedia.org/wiki/Microsoft_SQL_Server), [Oracle Database](https://en.wikipedia.org/wiki/Oracle_Database), [Amazon Redshift](https://docs.aws.amazon.com/redshift/index.html), [Snowflake’s Data Cloud](https://docs.snowflake.com/en/user-guide/intro-key-concepts.html)에서 사용이 가능하다.
- 모든 과정을 생략하고 코드상에서 모델을 정의한 다음 ORM이 자동으로 데이터베이스에 필요한 테이블을 생성해 준다.
   ```js
   const { Sequelize, Model, DataTypes } = require('sequelize');
   const sequelize = new Sequelize('sqlite::memory:');

   class User extends Model {}
   User.init({
     username: DataTypes.STRING,
     birthday: DataTypes.DATE
   }, { sequelize, modelName: 'user' });

   (async () => {
     await sequelize.sync();
     const jane = await User.create({
       username: 'janedoe',
       birthday: new Date(1980, 6, 20)
     });
     console.log(jane.toJSON());
   })();
   ```
<br />


## 🦖[Sequelize v6](https://sequelize.org/api/v6/class/src/associations/base.js~association) 사용하기
### 1. sequelize 설치
```
$ npm install --save sequelize
```

### 2. DB연결
```js
// db/database.js

import mysql from "mysql2";
import { config } from "../config.js";
import SQ from "sequelize";

const { host, user, database, password } = config.db;
export const sequelize = new SQ.Sequelize(database, user, password, {
  host,
  dialect: "mysql", // 사용가능한 데이터베이스 명시. default = mysql
});

const pool = mysql.createPool({
  host,
  user,
  database,
  password,
});
export const db = pool.promise();
```

```js
// app.js

...
import express from "express";
import { db, sequelize } from "./db/database.js";

const app = express();
...

db.getConnection().then((connection) => console.log(connection));

// sync 모델에서 정의한 스키마가 존재하지 않는다면 테이블을 새로 생성.
sequelize.sync().then((client) => {
  // console.log(client);
  const server = app.listen(config.host.port);
  initSocket(server);
});
```

### 3. Model 정의
```js
// data/auth.js

import SQ from "sequelize";
import { sequelize } from "../db/database.js";

const DataTypes = SQ.DataTypes;

// define : "user"라는 이름에 자동으로 's'가 붙어서 테이블이 생성됨.
export const User = sequelize.define(
  "user",
  {
    id: {
      type: DataTypes.INTEGER,
      autoIncrement: true,
      allowNull: false, // Null 허용 안함
      primaryKey: true,
    },
    username: {
      type: DataTypes.STRING(45),
      allowNull: false,
    },
    password: {
      type: DataTypes.STRING(128),
      allowNull: false,
    },
    name: {
      type: DataTypes.STRING(128),
      allowNull: false,
    },
    email: {
      type: DataTypes.STRING(128),
      allowNull: false,
    },
    url: DataTypes.TEXT,
  },
  { timestamps: false } // timestamps : createdAt과 updatedAt을 자동으로 설정 ❌
);

export async function findByUsername(username) {
  return User.findOne({ where: { username } });
}

export async function findById(id) {
  return User.findByPk(id);
}

export async function createUser(user) {
  return User.create(user).then((data) => data.dataValues.id);
}
```

### 4. Table 관계 설정
```js
// data/tweet.js

import SQ from "sequelize";
import { db, sequelize } from "../db/database.js";
import { User } from "./auth.js";

const DataTypes = SQ.DataTypes;
const Sequelize = SQ.Sequelize;

// model 정의
const Tweet = sequelize.define("tweet", {
  id: {
    type: DataTypes.INTEGER,
    autoIncrement: true,
    allowNull: false,
    primaryKey: true,
  },
  text: {
    type: DataTypes.TEXT,
    allowNull: false,
  },
});
// belongsTo: Tweet테이블은 User 테이블에 종속된다. => 자동으로 Foreign key생성
Tweet.belongsTo(User);
 
export async function getAll() {
  return Tweet.findAll({
    attributes: [
      "id",
      "text",
      "createdAt",
      "userId",
      [Sequelize.col("user.name"), "name"],
      [Sequelize.col("user.username"), "username"],
      [Sequelize.col("user.url"), "url"],
    ],
    include: {
      model: User,
      attributes: [],
    },
  }).then((data) => {
    console.log(data);
    return data;
  });
}
 

export async function create(text, userId) {
  return Tweet.create({ text, userId }).then((data) => {
    console.log(data);
    return data;
  });
} 
```

- Users 테이블에서 필요한 정보를 중첩하여 가져오지 않기 위해 옵션을 설정해 준다. 
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/6e7ca5ea-f1d1-4495-be8e-46495c38088a" width="65%" height="auto"> 
<br />
<br />
<br />

```js
[Sequelize.col("user.name"), "name"],
[Sequelize.col("user.username"), "username"],
[Sequelize.col("user.url"), "url"],
```
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/0547e3e5-e761-481d-88e0-a416b4ba7d3b" width="65%" height="auto">  
