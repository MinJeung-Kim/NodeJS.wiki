## ⁉️What's HTTP
### HTTP
- **Hypertext Transfer Protocol**의 약자.
- HTTP를 이용해서 `json`, `MP3`, `동영상`, `링크가 들어있는 텍스트`등을 전송할 수 있기 때문에 요즘에는 `Hypermedia`로 생각하는것이 적절하다.
- `request(요청)` ↔ `response(반응)`으로 이루어진 프로토콜.  
   ```
     🖥️     ⇄    🗄️
   client        server  
   ``` 

### HTTPs
- **Hypertext Transfer Protocol Secure**의 약자.
- HTTP에 보안이 추가된 프로토콜.
- 데이터를 `TLS/SSL`방식으로 **암호화**하기때문에 제 3자로 부터 데이터를 보호한다.
   ```
     🖥️     ⇄      🗄️
   client   🛡️    server  
   ``` 

### HTTP 버전별 특징
| Version | Category | Feature |
|---|---|---|
|**HTTP v1**|HTTP, HTTPs| • text-based <br /> • uncompressed headers <br /> • one file at a time <br /> • inefficient|
|**HTTP v2**|HTTP, **HTTPs**|• binary based protocol efficient / secure <br/> • header compression <br /> • multiplexing <br /> • Stream prioritization|
|**HTTP v3**|**HTTPs**|• TCP → UDP |
<br />

## 🎰[Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- HTTP 표준에서 정의된 브라우저, 모바일, 서버등 간의 공통적으로 약속된 언어.  

| Code | Desc | Responses |
|---|---|---|
|1XX|Informational| • **100** : `Continue` 임시적인 응답. 클라이언트가 계속해서 요청을 하거나 이미 요청을 완료한 경우에는 무시해도 되는 것. <br /> • **102** : `Processing` 서버가 요청을 수신하였으며 이를 처리하고 있지만, 아직 제대로 된 응답을 알려줄 수 없음.  | 
|2XX|Successful| • **200** : `OK` 요청 성공. <br /> • **201** : `Created` 성공적 결과로 새로운 리소스가 생성.<br /> • **204** : `No Content` 요청을 수신하였지만 그에 응하여 행동할 수 없음. |
|3XX|Redirection| • **301** : `Moved Permanently` 요청한 리소스의 URI가 변경되었음을 의미.<br /> • **302** : `Found` 요청한 리소스의 URI가 일시적으로 변경되었음을 의미.  <br /> • **303** : `See Other` 요청한 리소스를 다른 URI에서 GET 요청을 통해 얻어야 할 때, 서버가 클라이언트로 직접 보내는 응답. <br /> • **307** : `Temporary Redirect` 임시적인 리다이랙트로, 만약 첫 요청에 POST가 사용되었다면, 두번째 요청도 반드시 POST를 사용. <br /> • **308** : `Permanent Redirect` 영구적인 리다이랙트로, 307과 동일. |
|4XX|Client error| • **400** : `Bad Request` 잘못된 문법으로 인하여 서버가 요청을 이해할 수 없음을 의미.<br /> • **401** : `Unauthorized` 클라이언트는 요청한 응답을 받기 위해서는 반드시 스스로를 인증해야함을 의미. <br /> • **403** : `Forbidden` 인증했지만, 권한이 없을 경우.  <br /> • **404** : `Not Found` 원하는 URL이 없을 경우. <br /> • **405** : `Method Not Allowed` 해당 URL에 한해서 쓰고, 삭제하는 기능이 허용되지 않을 경우.  <br /> • **409** : `Conflict` 요청이 현재 서버의 상태와 충돌될 때.    |
|5XX|Server error| • **500** : `Internal Server Error` 서버 내부에서 문제가 발생해서 처리하지 못할 경우. <br /> • **502** : `Bad Gateway` 중간 서버가 응답을 처리하지 못할 경우.  <br /> • **503** : `Service Unavailable` URL요청을 처리할 준비가 되지 않았을 경우.   |
<br />

## 👉[Request Method](https://developer.mozilla.org/ko/docs/Web/HTTP/Methods)
### Request URL
- URL : **Uniform Resource Locator**의 약자.
- 서버에 요청할 때, 어떤 리소스를 원하는지 특정한 리소스의 경로를 나타냄.
- 클라이언트가 서버의 특정 위치에 있는 리소스에 접근하기 위해서 서버의 무엇을 원하는지를 나타낼 수 있다.
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/37b5cb47-5f8d-4ea9-becd-6220945a0fa4" width="65%" height="auto">  

### Request Methods
- 리소스(URL)를 이용해서 어떤 액션을 원하는지 명시.

| Methods  | Desc               | Responses | Permissions | 
|----------|--------------------|-----------| ------------|
| `GET`    | get                | **200** `OK` <br /> <br /> **401** `Unauthorized` <br />  **403** `Forbidden` <br />  **404** `Not Found` <br /> **405**  `Method Not Allowed` | Read Only |
| `POST`   | create             | **201** `Created` <br /> <br /> **401** `Unauthorized` <br />  **403** `Forbidden` <br />  **404** `Not Found` <br /> **409**  `Conflict` | Read & Write |
| `PUT`    | replace            | **200** `OK` <br /> **204** `No Content` <br /> <br />  **403** `Forbidden` <br />  **404** `Not Found` <br />  **405**  `Method Not Allowed` | Read & Write |
| `DELETE` | delete             | **200** `OK` <br /> **204** `No Content` <br /> <br />  **403** `Forbidden` <br />  **404** `Not Found` <br />  **405**  `Method Not Allowed` | Read & Write |
| `PATCH`  | replace partially  | **200** `OK` <br /> **204** `No Content` <br /> <br />  **403** `Forbidden` <br />  **404** `Not Found` <br />  **405**  `Method Not Allowed` | Read & Write |
| `HEAD`   | get without body   | **200** `OK` <br /> <br /> **401** `Unauthorized` <br /> **403** `Forbidden` <br />  **404** `Not Found` <br />  **405**  `Method Not Allowed` | Read Only |
| `OPTIONS`| all supported methods for URL  | **200** `OK` <br /> <br /> **401** `Unauthorized` <br /> **403** `Forbidden` <br />  **404** `Not Found` <br />  **405**  `Method Not Allowed` | Read Only |
| `TRACE`  | echoes the received request  | **200** `OK` <br /> <br /> **401** `Unauthorized` <br /> **403** `Forbidden` <br />  **404** `Not Found` <br />  **405**  `Method Not Allowed` | Read Only |
<br />

## 🧠[HTTP headers](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers)
- 표준화된 keyword를 사용하는 것이 좋다.
