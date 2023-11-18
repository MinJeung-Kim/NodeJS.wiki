## ⁉️[What's Express.js](https://expressjs.com/en/4x/api.html)
- 사용방법이 쉽다.
- 가볍고 심플하고, 유연하고 강력하다.
- middleware의 연속이다.

### 사용하기
```
$ npm install express
```

```js
// app.js

import express from "express";
const app = express();

app.get('/', (req, res, next)=>{
    console.log('get');
})

app.listen(8080);
```

### Request
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/fed96fc7-9587-4441-b475-dd7ea1e3772b" width="70%" height="auto"> 

### Response
```js
// app.js

import express from "express";
const app = express();

app.get("/sky/:id", (req, res, next) => {
  //   console.log(req.path);
  //   console.log(req.headers);
  console.log(req.params);
  console.log(req.params.id);
  console.log(req.params.keyword);
  console.log(req.query);

  res.setHeader("key", "value");
  //   res.send("hi!");
  res.json({ name: "Roxie" });
  res.sendStatus(400); // Bad Request
  res.status(201).setDefaultEncoding("created"); // created
});

app.listen(8080);
```

## 🚪Middleware의 특징
```js
// app.js
import express from "express";
const app = express();

// all : /api 에서만 호출 가능.
app.all("/api", (req, res, next) => {
  console.log("all");
  next();
});

// use: /sky를 포함한 어떤 경로에서도 호출 가능
app.use("/sky", (req, res, next) => {
  console.log("use");
  next();
});

app.get(
  "/",
  (req, res, next) => {
    console.log("first");
    // next('route'); // 다음 미들웨어로 이동
    // next(new Error("error"));
    if(true){
        // 조건문에서는 return을 꼭 적어줘야 한다.
        return res.send('Hello');
    }
    res.send("Hello");
  },
  (req, res, next) => {
    console.log("first2");
  }
);

// 존재하지 않는 url 호출 했을 경우
app.use((req, res, next) => {
  res.status(404).send("Not available!@_@");
});
// 🌟error handler를 꼭 정의해야함.
app.use((error, req, res, next) => {
  console.error(error);
  res.status(500).send("Sorry, try later!");
});
app.get("/", (req, res, next) => {
  console.log("second");
});

app.listen(8080);
```

### POST
```js
// app.js
import express from "express";
const app = express();

// 요청에 들어오는 body부분을 자동으로 parse해서 보여줌
app.use(express.json());
app.post("/", (req, res, next) => {
  // postmen에서 확인
  console.log(req.body);// { roxie: 'roxie' }
});

app.listen(8080);
```

### 에러 처리(동기, 비동기)
```js
// app.js

import express from "express";
import fs from "fs";
import fsAsync from "fs/promises";

const app = express();

app.use(express.json());

app.get("/file", (req, res) => {
  FileSystem.readFile("/file1.txt", (err, data) => {
    if (err) {
      res.sendStatus(404);
    }
  });
});

app.get("/file1", (req, res) => {
  try {
    const data = fs.readFileSync("/file1.txt");
    res.ressend(data);
  } catch (error) {
    res.sendStatus(404);
  }
});

app.get("/file2", (req, res) => {
  fsAsync
    .readFile("/file2.txt") //
    .then((data) => res.send(data))
    .catch((error) => res.sendStatus(404));
});

app.get("/file3", async (req, res) => {
  try {
    const data = await fsAsync.readFile("/file3.txt");
    res.send(data);
  } catch (error) {
    res.sendStatus(404);
  }
});

app.use((error, req, res, next) => {
  console.error(error);
  res.status(500).send("Sorry, try later!");
});

app.listen(8080);
```

### Route
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/900728fd-9755-45ae-b7f6-609197b1b8c3" width="70%" height="auto">  

### 유용한 내부 미들웨어
```js
import express from "express";
import postRouter from "./router/post.js";
import userRouter from "./router/user.js";

const app = express();

app.use(express.json()); // REST API -> Body
app.use(express.urlencoded({ extended: false })); // HTML Form -> Body

const options = {
  dotfiles: "ignore", // 숨겨진 파일 보이지않기,
  etag: false, 
  index: false,
  maxAge: "id",
  redirect: false,
  setHeaders: function (res, path, stat) {
    res.set("x-timestamp", Date.now());
  },
};
app.use(express.static("public", options)); //public 폴더안의 모든 파일을 읽을 수 있음.

app.use("/posts", postRouter);
app.use("/users", userRouter);

app.use((error, req, res, next) => {
  console.error(error);
  res.status(500).send("Sorry, try later!");
});

app.listen(8080);

```
### CORS 처리
```js
import express from "express";
import cors from "cors";
import cookieParser from "cookie-parser";

const app = express();

// cors 미들웨어를 사용하면 일일히 setHeader를 해주지 않아도 된다.
app.use(
  cors({
    origin: ["http://127.0.0.1:5500"], // 특정한(배포한)클라이언트에서만 사용가능.
    optionsSuccessStatus: 200, // 자동 응답
    credentials: true, // 사용자 정보 추가 허용 => Access-Control-Allow-Credentials: true
  })
);

// 클라이언트와 서버가 다른 도메인일 경우 cors error.
// app.use((req, res, next) => {
//   // 'Access-Control-Allow-Origin'을 header에 같이 넣어 줘야함.
//   res.setHeader("Access-Control-Allow-Origin", "http://127.0.0.1:5500");
//   res.setHeader(
//     "Access-Control-Allow-Methods",
//     "OPTIONS, GET, POST, PUT, DELETE"
//   );
//   next();
// });

app.get("/", (req, res) => { 
  res.send("Welcome!");
});

app.listen(8080);
```

### 유용한 외부 미들웨어
```js
import cookieParser from 'cookie-parser';
import express from 'express';
import morgan from 'morgan'; // 서버에 어떤 요청이 왔는지 모니터링 기능
import cors from 'cors';
import helmet from 'helmet';  // 공통적으로 보안에 필요한 headers추가 기능.

// http://expressjs.com/en/resources/middleware/morgan.html
const app = express();

// cookie-parser
// morgan
// cors
// helmet

// cookie-parser
// key: Cookie
// value: yummy_cookie=choco; tasty_cookie=strawberry

const corsOptions = {
  origin: ['http://localhost:3000'],
  optionsSuccessStatus: 200, // for options request
  credentials: true, // Access-Control-Allow-Credentials: true
};

app.use(cookieParser()); // http://expressjs.com/en/resources/middleware/cookie-parser.html
app.use(morgan('common')); // http://expressjs.com/en/resources/middleware/morgan.html
app.use(cors(corsOptions));
app.use(helmet()); // https://github.com/helmetjs/helmet

app.get('/', (req, res) => {
  console.log(req.cookies); // it will be undefined without cookie-parser
  console.log(req.cookies.yummy_cookie);
  res.send('Welsome!');
});

app.listen(8080);
```