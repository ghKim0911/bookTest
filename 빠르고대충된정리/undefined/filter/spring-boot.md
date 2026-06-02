# Spring boot에서 필터 사용

### 1. 핵심 메서드 (jakarta.servlet.Filter)

| 메서드                                                      | 호출 시점        | 역할               |
| -------------------------------------------------------- | ------------ | ---------------- |
| `init()`                                                 | 컨테이너 기동 시 1회 | 리소스 초기화          |
| `doFilter(ServletRequest, ServletResponse, FilterChain)` | 매 요청         | 전·후 처리 로직, 체인 전달 |
| `destroy()`                                              | 컨테이너 종료 시 1회 | 리소스 해제           |

* `doFilter` 내부 전형

```java
public void doFilter(ServletRequest req, ServletResponse res, FilterChain chain)
        throws IOException, ServletException {

    // 1. 요청 전(Pre) 처리
    long start = System.currentTimeMillis();

    chain.doFilter(req, res);   // 2. 다음 Filter 또는 서블릿 호출

    // 3. 응답 후(Post) 처리
    long time = System.currentTimeMillis() - start;
    log.info("요청 처리 시간 = {} ms", time);
}
```

***

2. Spring Boot 등록 방법

```java
@Configuration
public class FilterConfig {

    @Bean
    public FilterRegistrationBean<LogFilter> logFilter() {
        FilterRegistrationBean<LogFilter> reg = new FilterRegistrationBean<>();
        reg.setFilter(new LogFilter());
        reg.addUrlPatterns("/*");      // 모든 URL
        reg.setOrder(1);               // 필터 실행 순서
        return reg;
    }
}
```
