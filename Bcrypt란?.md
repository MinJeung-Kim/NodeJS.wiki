## ⁉️What's Bcrypt
- **password-hashing function**
- 패스워드를 안전하게 보관할 수 있도록 해싱하는 알고리즘.
- 알고리즘으로 암호화된 패스워드를 db에 저장.
- 암호화된 결과물을 다시 패스워드로 변경되지 않는다.(단방향)
![2023-11-18 21 59 23](https://github.com/MinJeung-Kim/NodeJS/assets/79193369/f1f8387c-ed33-451c-8fa6-87912b511977)
   - `Alg` : 알고리즘 정보
   - `Cost` : 암호화 시, 복잡도
   - `Salt` : 원하는 길이만큼 랜덤한 것
        - 10 ~ 12정도를 추천 ([길이별 성능 측정](https://auth0.com/blog/hashing-in-action-understanding-bcrypt/))
   - `Hash` : 최종적으로 암호회된 정보   

### [bcrypt](https://github.com/kelektiv/node.bcrypt.js#readme) 사용방법 
```
npm install bcrypt
```
```js
const bcrypt = require('bcrypt');

const password = 'abcd1234';
const hashed = bcrypt.hashSync(password, 10);
console.log(`password: ${password}, hashed: ${hashed}`);

const result = bcrypt.compareSync('abcd123', hashed);
console.log(result); // true
```
