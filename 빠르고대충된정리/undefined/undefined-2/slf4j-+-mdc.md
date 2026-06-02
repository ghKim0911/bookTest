# Slf4j + MDC

### 1. SLF4J (Simple Logging Facade for Java)린?

> 로깅을 위한 추상 인터페이스 (스프링 기본 의존)

***

### 2. MDC란?

> **MDC(Mapped Diagnostic Context)**&#xB294; 로깅 시점에 **현재 실행 중인 쓰레드에 특정 문맥(Context) 정보를 저장하고, 로그 메시지에 자동으로 포함할 수 있게 해주는 기능 (스레드 로컬(ThreadLocal)** 기반 이라 현재 요청에만 적용
>
> 주로 로그에 `traceId`, `userId`, `ip`, `sessionId` 등의 **요청 단위 정보를 자동으로 포함**할 때 사용
>
> `MDC.put(String key, String value)` 로 설정한 값은 로그 포맷에 포함시킬 수 있음
>
> 비동기 로직에서 MDC 컨텍스트는 전파되지 않으므로 별도 전파 필요

***

### 3. ㄴㅓㅎ고 싶은 키

| MDC 키      | 설명                                  |
| ---------- | ----------------------------------- |
| `traceId`  | 요청 단위 고유 ID (UUID 등)                |
| `userId`   | 로그인한 사용자 ID (또는 비로그인 시 "anonymous") |
| `clientIp` | 클라이언트 IP 주소 등 부가 정보                 |

***

### 4. 필터에서 MDC 설정 예시 (Spring 기반)

```java
@Component
public class LoggingMdcFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)
            throws ServletException, IOException {

        try {
            String traceId = UUID.randomUUID().toString();
            String userId = request.getHeader("X-User-Id"); // 또는 세션에서 추출

            MDC.put("traceId", traceId);
            MDC.put("userId", userId != null ? userId : "anonymous");

            filterChain.doFilter(request, response);
        } finally {
            MDC.clear(); // 스레드 풀로 인한 오염 방지
        }
    }
}
```

***

### logback-spring.xml

```xml
<configuration>

  <!-- 콘솔 출력 -->
  <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
      <pattern>%d{HH:mm:ss.SSS} %-5level [%X{traceId}] [%X{userId}] %logger - %msg%n</pattern>
    </encoder>
  </appender>

  <!-- 파일 출력 + 롤링 -->
  <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
    <file>logs/app.log</file>

    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
      <!-- 날짜별 로그 파일 저장 -->
      <fileNamePattern>logs/app.%d{yyyy-MM-dd}.log</fileNamePattern>
      <maxHistory>30</maxHistory> <!-- 30일 보관 -->
    </rollingPolicy>

    <encoder>
      <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level [%X{traceId}] [%X{userId}] %logger - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="INFO">
    <appender-ref ref="CONSOLE" />
    <appender-ref ref="FILE" />
  </root>
</configuration>
```

***
