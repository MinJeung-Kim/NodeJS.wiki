## ⁉️What's Web Socket
- 실시간으로 서버와 클라이언트의 통신.

```
// server
$ npm i socket.io

// client
$ npm i socket.io-client
```
### Server
```js
// app.js

...
import { config } from "./config.js";
import { Server } from "socket.io";

...

const server = app.listen(config.host.port);
const socketIO = new Server(server, {
  cors: {
    origin: "*",
  },
});

socketIO.on("connection", (socket) => {
  console.log("Client is here!");
});

setInterval(() => {
  socketIO.emit("dwitter", "Hello 👋");
}, 1000);
```

### Client
```js
// index.js

...
import socket from "socket.io-client";

const baseURL = process.env.REACT_APP_BASE_URL;
...

const socketIO = socket(baseURL);
socketIO.on("connect_error", (error) => {
  console.log("socket error", error);
});

socketIO.on("dwitter", (msg) => console.log(msg));

root.render(
  ...
);
```
