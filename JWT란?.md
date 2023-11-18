## ⁉️What's JWT
- 세션과 쿠키를 대체해서 사용 가능.
- **JSON Web Token**의 약자.
- json을 이용해서 웹 토큰을 주고 받는 방식.
```json
Header : { 사용하는 알고리즘, 타입 }

Payload : { 전송 시, 주고받는 인코딩된 데이터 } 

signature : { 인코딩한 Header, Payload, 인코딩시 사용되는 secret }
```