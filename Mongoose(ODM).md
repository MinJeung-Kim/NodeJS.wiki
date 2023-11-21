## 🦖[Mongoose](https://mongoosejs.com/docs/migrating_to_6.html#no-more-deprecation-warning-options) 사용하기
### 1. Mongoose 설치
```
$ npm install mongoose --save
```

### 2. DB 연결
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/99b84da0-d6d9-4295-80fb-b159dae8ad79" width="65%" height="auto">  

### 3. 스키마 작성 및 모델 생성
- 스키마를 작성하면 타입이 보장되어 안전성을 높일 수 있다.
```js
// data/tweet.js

import Mongoose from "mongoose";
import { useVirtualId } from "../db/database.js";
import * as UserRepository from "./auth.js";

// 스키마 작성
const tweetSchema = new Mongoose.Schema(
  {
    text: { type: String, required: true },
    userId: { type: String, required: true },
    name: { type: String, required: true },
    username: { type: String, required: true },
    url: String,
  },
  { timestamps: true }
);

useVirtualId(tweetSchema);
// 모델 생성
const Tweet = Mongoose.model("Tweet", tweetSchema);

export async function getAll() {
  return Tweet.find().sort({ createdAt: -1 });
}

export async function getAllByUsername(username) {
  return Tweet.find({ username }).sort({ createdAt: -1 });
}

export async function getById(id) {
  return Tweet.findById(id);
}

export async function create(text, userId) {
  return UserRepository.findById(userId).then((user) =>
    new Tweet({
      text,
      userId,
      name: user.name,
      username: user.username,
    }).save()
  );
}

export async function update(id, text) {
  return Tweet.findByIdAndUpdate(
    id,
    { text },
    {
      new: true,
      upsert: true,
    }
  );
}

export async function remove(id) {
  return Tweet.findByIdAndDelete(id);
}
```