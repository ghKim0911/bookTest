# 스프링기반프레임워크만드는순서

### 아래 내용들은 작성한 시간들이 다 다름+여러블로그(아래링크있음) 대통합 버전이라 좀 어수선할 수 있음

### 모르는거 꼭 물어봐라!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!



1. 메세지 정의 (하면서 추가 될 것)

* i18n 메시지: `messages.properties` 등으로 다국어 (messages\_ko.properties, messages\_en.properties), MessageSoure 커스텀(MessageSourceAccessor), 기본 local 설정

2. 메세지 규격 만들기 (ResposeEntity의 규격 기반)

* 표준 응답 스펙 설계 (`code`, `message`, `data` 등), `ApiResponse<T>` 형태로 통일

3. \#Validation 처리 통합하기

* `@Valid`, `@Validated` + `BindingResult` 활용 및 예외 응답 통일

4. 공통 `CustomException` 만들기

* BizException, SystemException 만들기

5. 에러 코드 Enum 으로 만들기

* `ErrorCode` +위의 `CustomException` 구조

6. 에러처리를 만들기 (ExceptionHandler)

* `@RestControllerAdvice`를 통한 글로벌 예외 처리



7. insertUserId,  updateUserId, insertDate, updateDate등을 자동으로 관리

* JPA에서는 `@MappedSuperclass` + `AuditingEntityListener` + `@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy`
* 마이바티스에서는 AOP를 이용한 userId 주입 혹은 Context 기반으로 자동 주입 (`SecurityContextHolder` 활용 가능)

8. WebMvcConfigurer 정의

* CORS, 포맷터, 인터셉터 설정 등

9. Filter 설정 (여기서는 XSS필터)

* 이미 구현된 네이버의 루시 필터 사용

10. Spring Security로 인증 필터 구성

* JWT, OAuth2, 세션 전략 등 명확히 구성
* `UsernamePasswordAuthenticationFilter` 커스터마이징, successHandler랑 failHandler등도 설정

11. 기타 상수 관리

* 공통 Enum, 상수 클래스 등

12. 로그 관리 구성 (Slf4j + MDC)

* 요청 단위 트래킹 ID를 로깅에 포함(`TraceId`, `userId` 포함한 로그 트래킹), 로그 파일 적제 설정

13. OpenAPI 문서 자동화

* `springdoc-openapi`로 Swagger UI 자동 생성

14. 헬스체크 및 모니터링 설정

* actuator `/actuator/health`, `/actuator/info` 사용
* 그라파나나 주피터 설정하고 싶은데 내가 그걸 정확히를 모른다...!!!

15. Test 기반 구조 마련

* 통합 테스트와 단위 테스트 틀 (`@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`)

16. 캐시 정책 ㅗ려

* Redis 고려, `@Cacheable` 정책 설계
* 레디스 쓸거면 내가 서버 알려줄 수 있음

17. 소냐큐브같은거 적용 이걸 뭐라하지

* SonarQube적용



{% embed url="https://velog.io/@kimgyhye001/%ED%94%84%EB%A0%88%EC%9E%84%EC%9B%8C%ED%81%AC%EB%A7%8C%EB%93%A4%EA%B8%B0-%ED%94%84%EB%A0%88%EC%9E%84%EC%9B%8C%ED%81%AC-%EB%A0%88%EC%9D%B4%EC%95%84%EC%9B%83-%EC%A0%95%EB%A6%AC" %}

{% embed url="https://velog.io/@kimgyhye/REST-API%EB%9E%80" %}

{% embed url="https://velog.io/@ghkim0911/%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4%ED%92%88%EC%A7%88-PART-01-%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4%EC%97%90-%EB%8C%80%ED%95%9C-%EC%9D%B8%EC%8B%9D" %}

