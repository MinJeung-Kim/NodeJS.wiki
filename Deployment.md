## 🎉배포 준비하기
### 1. 호스팅 선택전 체크 사항
- 서버 종류에 따라 `Web Server` 또는 `Static Hosting`을 선택할 수 있다.
- 사용하고 있는 `Database`를 지원해주는지 확인.
- `CDN`사용 여부
- 서버의 `File system에 접근`해서 파일을 읽어오는지 여부
- SSL과 같은 `TLS` 필요 여부
- 어느 `위치`의 어떤 서버 필요 여부.
- 서버 운영 방식
   - **DIY** : `AWS`, `GCP`, `AZURE` 등 클라우드 시스템 이용 => 직접 관리
   - **Fully managed** : `Heroku`, `netlify`, `platform.sh`, `Glitch` 등 => 자동관리


### 2. 호스팅 선택
- frontend : http v2가 지원되고 클라이언트 사이드 렌더링이고 라우트를 사용하므로 netlify를 이용.
- backend : 통상적으로 Heroku에 많이 배포되지만, 현재까지 http v2를 지원하지 않기 때문에 node.js와 mysql를 지원해주는 platform.sh에 배포.
<br />

## [Platorm.sh 배포하기](https://auth.api.platform.sh/register?trial_type=general)
### 1. 사이트 로그인  -> 'Create from scratch'
### 2. What to expect 순서에 따라 배포
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/dc6011ab-8cde-487f-8418-5913396164cd" width="60%" height="auto"> 


### 3.  PowerShell을 관리자 권한으로 실행한 후 Scoop 설치

<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/348fe66f-9b31-4108-8d18-0f214067675d" width="60%" height="auto"> 


```bash
PS C:\Project\Roxie-Sns\server> Set-ExecutionPolicy RemoteSigned -scope CurrentUser
PS C:\Project\Roxie-Sns\server> irm get.scoop.sh | iex
Initializing...
Downloading ...
Creating shim...
Adding ~\scoop\shims to your path.
Scoop was installed successfully!
Type 'scoop help' for instructions.
```

### 4. Download the CLI
<img src="https://github.com/MinJeung-Kim/NodeJS/assets/79193369/b1e01e71-f93e-4f12-b1f6-6f674c0583f8" width="60%" height="auto">
   
```powerShell
PS C:\Project\Roxie-Sns\server> scoop bucket add platformsh https://github.com/platformsh/homebrew-tap.git
Checking repo... OK
The platformsh bucket was added successfully.
```