## ⁉️What's JWT
- 세션과 쿠키를 대체해서 사용 가능.
- **JSON Web Token**의 약자.
- json을 이용해서 웹 토큰을 주고 받는 방식.
```json
Header : { 사용하는 알고리즘, 타입 }

Payload : { 전송 시, 주고받는 인코딩된 데이터 } 

signature : { 인코딩한 Header, Payload, 인코딩시 사용되는 secret }
```

### 장점
- 서버에 state가 없어서 성능에 문제되지않는다.
- Payload의 정보를 악의적으로 수정하더라도 signature에 있는 정보를 통해 수정되었는지 확인 가능. 

### 단점
- 서버와 클라이언트 간의 jwt를 서로 주고받는데 영원히 만료되지 않는다면 해킹의 위험이 있다.

### [JWT](https://jwt.io/#debugger-io) 사용방법
```
$ npm i jsonwebtoken
```
```js
const jwt = require('jsonwebtoken');

// 임의 토큰 만들기 => generate a secure password (길이32 권장)
const secret = 'sCVPiC8jesszMFyGNknudoEQyIY432hs';
const token = jwt.sign(
  {
    // 필수적인 데이터만 담기.
    id: 'roxie',
    isAdmin: false,
  },
  secret,
  { expiresIn: 2 } // 몇초안에 만료할 것인지
);

setTimeout(() => {
  jwt.verify(token, secret, (error, decoded) => {
    console.log(error, decoded);
  });
}, 3000);

console.log(token);

```