# 트러블 슈팅
## Mybatis 사용 시 발생한 이슈
    - [[camelCase 적용](https://heejjeoyi.tistory.com/174)](https://heejjeoyi.tistory.com/174)
    - [[Long datatime 변환 오류](https://velog.io/@qotndus43/MyBatis-Unsupported-conversion-from-LONG-to-java.sql.Timestamp-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0-Builder-%EC%96%B4%EB%85%B8%ED%85%8C%EC%9D%B4%EC%85%98-%EA%B3%A0%EC%B0%B0)](https://velog.io/@qotndus43/MyBatis-Unsupported-conversion-from-LONG-to-java.sql.Timestamp-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0-Builder-%EC%96%B4%EB%85%B8%ED%85%8C%EC%9D%B4%EC%85%98-%EA%B3%A0%EC%B0%B0)

## 예외 처리 진행 시 발생한 이슈
- `GlobalExceptionHandler` 의 `@Valid` 검증 시 발생한 에러
    - `MethodArgumentNotValidException`를 `[@Override` 해서 해결](https://velog.io/@u-nij/%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-221029)

## OAuth 로그인 시 발생한 이슈
- CORS 에러
    - Github OAuth 로그인 시, 로컬에서 처리 및 테스트를 하기 위해서 `Authorization callback URL` 를 localhost:8080로 설정하여 사용했습니다.
