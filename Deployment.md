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


### 2. 