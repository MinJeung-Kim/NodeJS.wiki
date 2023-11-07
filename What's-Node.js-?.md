 ## ⁉️What's Node.js
- **1981년 Ryan Dahl**에 의해 node.js가 개발되었다.
- 자바스크립트 런타임(JavaScript runtiome) 환경이다.
   - `V8 engine` `open-source` `cross-platform` `back-end`
- 브라우저 밖에서도 자바스크립트로 제어할 수 있다.
   - Browser : `Web Site` `Web Application`
   - Computer : `Backend & Server` `Front-end` `Scripting & Automation`

<br />

## 🏋️노드의 장점
- 자바스크립트로 `client`와 `server`를 구현할 수 있기때문에 생산성이 높다.
- 빠르게 프로토타입을 구현할 수 있다.
- 절반이 넘는 개발자들이 Node.js를 사용하고 있다.
- 강력한 `Community` 형성
- `Production quality`
- 방대한 `Tools`
- 서버의 좋은 성능을 기대할 수 있다.

### JavaScript Runtime
- javaScript Engine으로 `v8`을 사용한다.
- **v8 Engine** : `C++`로 `EcmaScript`표준과 `webAssembly`를 구현하여 성능이 좋다.

### Single Thread
- JavaScript는 single thread 언어이므로, 동기적이다.
- **Thread란?**
   - 프로세스안에 각각 담당하고 있는 일을 처리.
   - 단점 
      - 메모리 사용량의 증가.
      - Thread가 많을수록 비용 증가.

### Non-Blocking I/O
- I/O를 할때, 기다리지 않고 콜백 호출 후 다음 일로 넘어간다.
- 내부적으로 `Libuv`라이브러리를 사용하여 비동기적으로 읽고쓰는 일을 담당한다.
- **I/O란?**
   - `Input`과 `Output`을 의미.
   - 외부적으로 읽고 쓸수 있는것을 말한다.
- **Blocking이란?**
   - 동기적(Synchronous)인것을 말한다.
   - 한가지 동작이 끝날때까지 기다렸다가 다음일을 진행한다.

### Event-Driven
- 콜백 호출 후 파일이 다 읽어지는 이벤트가 발생하면 등록된 콜백을 호출할 수 있게 한다.

<br />

## ♾️노드의 동작 방식
```
   ①📄</>        =>        ②📟        =>       ③🪣       <=>     ④🛒         <=>     ⑤♾️
Source Code 실행         Node.js APP          Call Stack         Task Queue          Event Loop
```
① NodeJS runtime 환경에 사용자가 작성한 code 실행  
② 실제로는 Node.js App에서 동작하는데 내부 메모리의 종류에는 `Memory Heap`, `Call Stack`가 있다.  
③ Call Stack는 호출 순서를 기억하며, 작업이 끝나면 호출한 곳으로 돌아간다.  
    `main()` -> `first()` -> `second()`   
④ Non-Blocking방식이므로, 비동기적으로 동작하기위해 callback를 Task Queue(대기)에 저장한다.  
⑤ `Call Stack`이 비어있다면 `Event Loop`가 `Task Queue`에서 가지고 오는 역할을 한다.

### 노드로 서버를 구현했을 경우
```
        🐥        🧑‍💻       🤷‍♂️    
      request   request   request
          ↘       ↓         ↙
                  ⏰
              Main Thread
                ↙ ↓ ↘      
               ☁️ 🗄️ ☁️


```
- 멀티쓰레드를 사용하는 기존 방식과는 다르게
- 요청이 들어오면 하나의 Thread가 데이터베이스나 네트워크에 위임하여 여러 요청을 처리한다.
- CPU가 무거운 이미지나 동영상을 처리할때는 Go등이 적합하다.
- 개별적인 `분산서버`를 만들거나 `AWS Lambda` 또는 `Google Cloud Functions`등을 사용하면 CPU가 무거운 일들을 처리할 수 있다.