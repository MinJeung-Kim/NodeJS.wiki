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

### [Sequelize v6](https://sequelize.org/api/v6/class/src/associations/base.js~association) 사용하기
```
$ npm install --save sequelize
```