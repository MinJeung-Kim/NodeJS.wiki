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

