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
| version | category | feature |
|---|---|---|
|**HTTP v1**|HTTP, HTTPs| • text-based <br /> • uncompressed headers <br /> • one file at a time <br /> • inefficient|
|**HTTP v2**|HTTP, **HTTPs**|• binary based protocol efficient / secure <br/> • header compression <br /> • multiplexing <br /> • Stream prioritization|
|**HTTP v3**|**HTTPs**|• TCP → UDP |
<br />

## [Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
- HTTP 표준에서 정의된 브라우저, 모바일, 서버등 간의 공통적으로 약속된 언어.  

| Code | Desc | responses | 
|---|---|---|
|1XX|Informational| • **100** : 임시적인 응답. 클라이언트가 계속해서 요청을 하거나 이미 요청을 완료한 경우에는 무시해도 되는 것. <br /> • **102** : 서버가 요청을 수신하였으며 이를 처리하고 있지만, 아직 제대로 된 응답을 알려줄 수 없음.  | 
|2XX|Successful| • **200** : 요청 성공. <br /> • **201** : 성공적 결과로 새로운 리소스가 생성.<br /> • **204** : 요청을 수신하였지만 그에 응하여 행동할 수 없음. |
|3XX|Redirection| • 301 : 요청한 리소스의 URI가 변경되었음을 의미.<br /> • 302 : 요청한 리소스의 URI가 일시적으로 변경되었음을 의미.  <br /> • 303 : 요청한 리소스를 다른 URI에서 GET 요청을 통해 얻어야 할 때, 서버가 클라이언트로 직접 보내는 응답. <br /> • 307 :  <br /> • 308 :    |
|4XX|Client error| • 100 : <br /> • 102 :    |
|5XX|Server error| • 100 : <br /> • 102 :    |
