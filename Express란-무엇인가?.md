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
