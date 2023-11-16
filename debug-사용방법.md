## ⁉️What's Debugging
- 개발 중 또는 배포된 프로젝트에 문제가 생겼을 경우.
- 특정한 이슈나 버그에 직면했을 경우 문제를 정의(어떤 버그인지)하는것이 중요하다.
- 원하는 `ux/ui`, `logic/flow`, `performance`, `costs`등의 것과 현재의 상황과 `gap`을 줄여 나가는 것을 debugging이라고 한다.
<br />

## 🐞Interactive Debugging
### Debug Tool 사용방법
-  **Debug 실행** 
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/7a0bfb06-4c64-4316-95b5-4f0f4e069bc4" width="65%" height="auto" /> 

   1. `Breakpoint` 잡기
   2. VS Code의 Debug버튼 클릭 -> `Run and Debug` 클릭
   3. `Node.js` 클릭
<br />

- **Debug options**
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/7e056f46-6a09-4f5b-a826-2fc6ce12dbbd" width="65%" height="auto" />  

`Continue :` 다음 Breakpoint로 이동.  
`Step Over :` 코드 한줄 한줄 진행하되, 함수를 호출하는 경우 함수 안으로 들어가진 않는다.  
`Step Into :` 코드를 한줄 씩 읽다가 Step Into를 클릭하면 함수 안으로 들어간다.  
`Step Out :` 함수를 호출한 시점 밖으로 나간다. 
<br />
<br />

- **Watch 활용**
   - 관심있는, 지켜보고싶은 변수나 로직을 작성해서 계속 확인할 수 있다.
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/26949374-811c-42ba-85d0-28a0b24b91be" width="65%" height="auto" />  
<br />
<br />

- **Edit Breakpoint**
   - 반복문에서 활용할 수 있는 옵션.
   - 원하는 조건일 때만 `Breakpoint`활성화
   - `Breakpoint` -> 오른쪽 마우스 클릭 -> `Edit Breakpoint`
      - `Expression :` 문장 표현식 
      - `Hit Count :` 호출이 몇번 되었을 때 멈출 건지
      - `Log Message :` 사용할 log message 
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/1dac122e-56e7-47e9-afe7-2633a775714f" width="65%" height="auto" />  
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/130fc4f7-ae24-4ec7-bf8e-8a58730cb306" width="65%" height="auto" />   
<br />
<br />

## 👉Debug 자동 재 실행
- 코드를 수정할 경우, 디버그를 멈추고 다시 시작해야되는 불편함 개선.
- `create a launch.json file` -> `Node.js`
- launch.json파일이 생성되면 configurations에 아래 코드 추가.
   ```json
   // launch.json
    "configurations": [
           {
               ...
               "runtimeExecutable": "nodemon",
               "restart": true
           }
       ] 
   ```
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/3715e7f3-fdc8-4fc3-a9a5-26783cac9966" width="65%" height="auto" />  
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/cb177f1a-818e-4ddc-b7f1-75ba04497f36" width="65%" height="auto" />   
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/c4a4dcbe-8363-4471-bf59-b93dcd0af6d8" width="65%" height="auto" />     

