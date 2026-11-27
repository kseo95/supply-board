# supply-board

비품 신청 페이지입니다.

## 화면 구성

- 입력칸: 이름, 품목, 수량
- 신청 버튼
- 신청 목록 표

## 실행 방법

https://kseo95.github.io/supply-board/ 에 접속합니다.

신청 목록을 불러오고 새 신청을 보내는 API(`supply-api`, Cloudflare Worker + D1)는 `https://kseo95.github.io` 에서 온 브라우저 요청을 허용합니다. 그래서 `index.html` 파일을 직접 열면 목록이 보이지 않고 신청도 되지 않습니다.

## 주의

로그인 기능이 없습니다. 주소를 아는 사람은 누구나 신청 목록을 볼 수 있으므로 민감한 정보를 입력하지 마세요.
