# 인터셉터 vs 필터 vs AOP

### 인터셉터 vs 필터 vs AOP

| 항목         | 필터(Filter)               | 인터셉터(Interceptor)                  | AOP (@Aspect)       |
| ---------- | ------------------------ | ---------------------------------- | ------------------- |
| 위치         | 서블릿 앞단                   | 컨트롤러 앞/뒤                           | 메서드 실행 전/후          |
| 레벨         | 웹 레벨 (서블릿)               | Spring MVC 레벨                      | Bean 메서드 레벨         |
| 용도         | 인증, 인코딩                  | 인증, 로깅, 권한 검사                      | 트랜잭션, 로깅, 공통 관심사 분리 |
| HTTP 정보 접근 | 가능                       | 가능                                 | 어려움                 |
| 등록 방식      | `FilterRegistrationBean` | `WebMvcConfigurer#addInterceptors` | `@Aspect` 선언        |
