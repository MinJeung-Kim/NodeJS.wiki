## ⁉️[What's Express.js](https://expressjs.com/en/4x/api.html)
- 사용방법이 쉽다.
- 가볍고 심플하고, 유연하고 강력하다.
- middleware의 연속이다.

```js
// app.js

import express from "express";
const app = express();

app.get('/', (req, res, next)=>{
    console.log('get');
})

app.listen(8080);
```
