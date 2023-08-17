Postman API에서는 **`GET 이슈 목록 조회` 의 header**에만 access token을 검증하는 기능이 있으나, <br>
실제 서비스에서는 _회원가입, 로그인, oauth 로그인_ 을 제외한 나머지 요청에 필터를 걸어 access token을 검증 후에 접근 하도록 제한했습니다. <br>
<br>

[Postman으로 작성한 API 문서 내용 링크](https://luck-chimpanzee-585.notion.site/e2dc387321b4478bb924f0f40bf035fc?pvs=4)
