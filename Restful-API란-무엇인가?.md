## ⁉️What's Restful API
### Rest
- **Representational State Transfer**의 약자.
- 무언가를 대표하는 상태를 전송.
- **서버 소프트웨어 아키텍처를 디자인**할 수 있는 스타일이다.
- 웹 서비스를 만들때, 지키면 좋은 가이드라인을 가지고 있다.


### API 
- **Application Programming Interface**의 약자.
- Application뿐만아니라 사용자가 쉽게 사용할 수 있는 **인터페이스** 또는 **함수**를 가르킨다.
- **서버**에서는 클라이언트에서 사용할 수 있는 **URL**을 말한다.

### RESTful System
- 서버와 클라이언트간의 잦은 통신을 효율적으로 디자인하기 위해 정의.
```
1. Client-server architecture
- 서버는 클라이언트의 기종에 상관없이 데이터를 제공할 수 있는 아키텍처를 유지해야한다.
2. Statelessness
- 스테이트가 없는것을 유지해야한다. 하나의 요청이 다른 요청과 연결❌
3. Cacheability
- 캐시가 가능하다면 캐시할 수 있는 것으로 디자인한다.
4. Layered System
- 클라이언트가 서버의 상태를 상관하지 않고 공통된 하나의 API를 사용할 수 있도록 레이어드 시스템을 만들어야 한다.
5. Code on demand
- (옵션) 클라이언트가 원한다면, 클라이언트에서 수행해야 되는 코드를 서버에서 보내줄 수 있다.
6. Uniform interface
- (중요) RESTful System인지 아닌지 확인할 수 있다.
 ```
<br />

## 🎨Web APIs 디자인
- 서버에 있는 특정한 데이터를 클라이언트에게 CRUD를 지원해준다.
- **통상적**으로 사용하는 API 디자인 예
    - [YouTube Data API Docs](https://developers.google.com/youtube/v3/docs/videos)
- 클라이언트가 요청한 도메인에 관련된 모든 정보들의 링크들을 `response`에 포함해서 보내주는 **API디자인이 잘된 예**
   - [GitHub Docs](https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28)

 