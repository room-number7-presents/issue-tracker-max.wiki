# 트러블 슈팅
## Mybatis 사용 시 발생한 이슈
- [camelCase 적용](https://heejjeoyi.tistory.com/174)
- [Long datatime 변환 오류](https://velog.io/@qotndus43/MyBatis-Unsupported-conversion-from-LONG-to-java.sql.Timestamp-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0-Builder-%EC%96%B4%EB%85%B8%ED%85%8C%EC%9D%B4%EC%85%98-%EA%B3%A0%EC%B0%B0)

## 예외 처리 진행 시 발생한 이슈
- `GlobalExceptionHandler` 의 `@Valid` 검증 시 발생한 에러
    - `MethodArgumentNotValidException`를 [@Override 해서 해결](https://velog.io/@u-nij/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-221029)

## OAuth 로그인 시 발생한 이슈
- CORS 에러
    - Github OAuth 로그인 시, 로컬에서 처리 및 테스트를 하기 위해서 `Authorization callback URL` 를 localhost:8080로 설정하여 사용했습니다.

## JWT Token 적용 시, CORS 발생 이슈
- doFilter()를 진행했는데, HttpMethod가 Options일 때는 doFilter()를 하지 않고 바로 return 하게 만들어야 했다. <br>
- 배포 서버에 접근 전, preflight로 Options method로 요청을 보내게 되는데, 이 때 Request Header에 Authorization 값으로 JWT Token이 들어있지 않았기 때문에 CORS 오류 발생하게 된 것이다.<br>
- HttpMethod가 Options일 경우, Filter에서 바로 return 하게 만들어 해당 접근을 허용해주게 만들었다. <br>
[이해 참고 블로그](https://velog.io/@gillog/Spring-CORS-preFlightOPTIONS-Method-Interceptor-%EA%B2%80%EC%A6%9D-%EB%A1%9C%EC%A7%81-%EC%A0%9C%EC%99%B8%ED%95%B4%EC%A3%BC%EA%B8%B0Access-to-XMLHttpRequest-at-https-from-origin-https-has-been-blocked-by-CORS-policy-Response-to-preflight-request-doesnt-pass-access-control-check-It-does-not-have-HTTP-ok-status) <br>
[도움 받은 Github Wiki](https://github.com/codesuqad-team3-to-do-list/todo-max/wiki/Spring)

