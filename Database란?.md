## ⁉️What's a Database
- 컴퓨터 파일 시스템에서 관련있는 데이터들 끼리 모아 놓은 곳.
- 하나의 파일에 데이터를 저장해놓고 쓴다면 읽고,쓰는 기능까지 하나씩 읽어서 찾아야하기 때문에 성능에 문제가 있다.
- 이러한 문제를 해결하기 위해 나온것이 **DBMS**이다.
- `DBMS` : **Database Management System**
   - 데이터베이스를 편리하게 관리해주는 시스템.
   - 복잡한 데이터를 다룬다.
   - 보안성에 뛰어나다.
   - 엔진 자체가 데이터를 읽고, 쓰는데 최적화되어 있다.
   - `ORACLE`, `MySQL`, `DynamoDB`, `PostgreSQL`, `mongoDB`

### DBMS 종류

| Category        | Desc                         | EX                |
| --------------  | ---------------------------- | ------------------- |
| `1974` **SQL**<br /> (Structured Query Language)  | • `RDBMS`(**Relational**DBMS)<br /> • 관계형 데이터베이스<br /> • 질의 응답을 하는 언어   |<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/b99a122b-f4c3-4ee6-8731-2f13faf9de7f" width="200" height="auto"> | 
| `1998` **NoSQL** | • `Key-Value` 데이터베이스<br /> • `Document` 데이터베이스<br /> • `Wide-Column` 데이터베이스<br /> • `graph` 데이터베이스 | 상황에 따라 적절한 데이터베이스를 선택하여 사용. | 

### SQL
- `table`과 `rows`, `columns`로 이루어져 있다.
- **각 행마다 특정한 데이터 타입**(number, text, date...)을 지정해 주어야 한다. => Schema 작성
- Data의 온전함을 보장할 수 있다.  

| Category        | Desc                             | 
| --------------  | -------------------------------- | 
| Primary key     | 테이블에서 고유한 식별자를 가진다.  | 
| Foreign key     | 2가지의 다른 테이블의 관계를 가진다.  | 

### NoSQL
- 1990년대 object 자체를 데이터베이스에 저장하기 위해 만들어졌다.
- 2000년대 빅데이터가 주목받기 시작하면서 사용하기 시작했다.
- Schema가 없기때문에 정보의 일관성을 개발자들이 코드상에서 관리해주어야 한다.
- 관계형이 아니므로 저장하고자 하는 데이터를 여러개를 분산해서 다른 서버에서 관리하기 용의하다. 
- **Wide Column** : `cassandra`, `Cloud Bigtable`
- **Graph** : `neo4j`
- **Document** : `mongoDB`
- **Key-Value** : `Redis`, `DynamoDB`
<br />

## 📑ORM / ODM
### ORM
- **Object Relational Mapping**의 약자
- 코드상에서 작성한 오브젝트를 자동으로 DB에 스키마를 만들고 저장하고 읽어와서 코드로 변환해준다.
- `TypeORM`, `Sequelize`, `Prisma`
- 장점
   - 중복 qurey를 줄여주며, 스키마 마이그레이션을 지원한다.
   - 데이터베이스를 추상화하여 각각 다른 운영체제, 플렛폼등에 영향을 받지 않는다.
- 단점
   - ORM api만으로는 상세 쿼리 작성이 불가능하다.
   - 모든 데이터를 읽어와서 처리해주기때문에 최적화나 성능에 문제가 발생할 수 있다.

### ODM
- **Object Document Mapper**의 약자
- 오브젝트를 Document로 매핑해준다.
- `mongoose`
<br />

## 🤷SQL과 NoSQL
### 차이점
| Category  | Getting Started   | Data structure       | Aggregate Queries    | Scaling for High Input | Running cost
| --------  | ----------------- | -------------------- | -------------------- | ---------------------- | -------------- |
| **SQL**   | Medium            | Schema ⭕ / Fixed    | Easy (관계형)        | Difficult              | Costly         |
| **NoSQL** | Easy              | Schema ❌ / Flexible | Difficult (성능저하) | Easy                   | Cheap          |

### Hybrid approach
- 필요에 따라 부분적으로 각각 다른 데이터베이스를 사용할 수 있다.
