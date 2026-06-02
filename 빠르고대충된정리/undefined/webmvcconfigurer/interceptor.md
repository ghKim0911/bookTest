# 인터셉터(Interceptor)

### 1. 인터셉터(Interceptor)란?

> Spring MVC에서 **HTTP 요청과 응답을 가로채서 전/후 처리할 수 있는 컴포넌트**\
> **컨트롤러 진입 전/후**, 또는 **예외 발생 후**에 **공통 로직을 삽입할 수 있는 구조적 확장 지점**

***

### 2. 어떤 역할을 하나?

| 위치                        | 역할                         |
| ------------------------- | -------------------------- |
| **요청 전(preHandle)**       | 인증 검사, 로깅, 접근 제한, 타이머 시작 등 |
| **요청 후(postHandle)**      | 모델 가공, 로그 출력, 응답 데이터 보강 등  |
| **완료 후(afterCompletion)** | 리소스 해제, 예외 로그 수집, 타이머 종료 등 |

***

### 3. 인터셉터 동작 구조

```
[클라이언트 요청]
   ↓
preHandle()          ← 인터셉터 진입 (컨트롤러 이전)
   ↓
[Controller]         ← 실제 비즈니스 로직 처리
   ↓
postHandle()         ← 뷰 렌더링 전에 응답값 가공
   ↓
[뷰 또는 JSON 응답]
   ↓
afterCompletion()    ← 응답 이후 리소스 정리, 로깅 등
```

***

### 4. 주요 메서드 (HandlerInterceptor)

| 메서드명              | 호출 시점              | 반환값                         | 역할              |
| ----------------- | ------------------ | --------------------------- | --------------- |
| `preHandle`       | 컨트롤러 진입 전          | `true`(계속 진행) / `false`(중단) | 인증, 접근 제한 등     |
| `postHandle`      | 컨트롤러 처리 후, 뷰 렌더링 전 | -                           | 응답 조작, 뷰 보강 등   |
| `afterCompletion` | 뷰 렌더링 후            | -                           | 리소스 해제, 예외 로그 등 |

***

### ✅ 등록 방식 (이론 구조)

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new LogInterceptor())
                .addPathPatterns("/api/**")
                .excludePathPatterns("/login", "/error");
    }
}
```

***
