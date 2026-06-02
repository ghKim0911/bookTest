# 정적 리소스 매핑

### 1. 정적 리소스 매핑(Static Resource Mapping)이란?

> 정적 리소스 매핑은 **HTML, CSS, JS, 이미지, 폰트 등 변하지 않는 파일(정적 파일)**&#xC744;\
> **Spring 애플리케이션 내부 또는 외부 경로에서 URL로 접근할 수 있도록 연결하는 기능**

***

### 2. 기본 매핑 경로 (Spring Boot의 자동 설정)

Spring Boot는 `classpath:/static/`, `classpath:/public/`, `classpath:/resources/`, `META-INF/resources/` 를 자동 매핑해줌.

| 디렉토리       | 실제 위치 예시                                               |
| ---------- | ------------------------------------------------------ |
| `/static/` | `src/main/resources/static/logo.png` → `/logo.png`     |
| `/public/` | `src/main/resources/public/index.html` → `/index.html` |

* `WebMvcConfigurer` 없이도 기본적으로 동작함

***

### 3. 정적 리소스 매핑 예시(WebMvcConfigurer)

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addResourceHandlers(ResourceHandlerRegistry registry) {
        // /files/** → 실제 디렉토리 /var/www/upload/ 와 연결
        registry.addResourceHandler("/files/**")
                .addResourceLocations("file:/var/www/upload/")
                .setCachePeriod(3600); // 1시간 캐싱
    }
}
```

***

### 파일 URL과 컨트롤러 요청의 차이?

* 같아 보이지만? 다름 컨트롤러에서 가져오냐 마냐

| 구분     | URL 동작 방식                          |
| ------ | ---------------------------------- |
| 정적 리소스 | DispatcherServlet을 거치지 않고 직접 파일 반환 |
| 컨트롤러   | DispatcherServlet이 요청 받아 처리        |

***
