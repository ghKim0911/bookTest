# WebMvcConfigurer 설정

### 1. WebMvcConfigurer란?

> `WebMvcConfigurer`는 Spring MVC의 **웹 설정을 사용자 정의로 확장할 수 있도록 해주는 인터페이스**\
> 스프링 부트는 자동 설정(@EnableAutoConfiguration)을 제공하지만,\
> 개발자가 `WebMvcConfigurer`를 구현해서 필요한 설정만 오버라이딩하면 Spring MVC 동작을 제어할 수 있게 함

***

### 2. 주요 사용목적

| 기능         | 설명                                 |
| ---------- | ---------------------------------- |
| CORS 설정    | 외부 도메인의 HTTP 요청 허용 여부 지정           |
| 포맷터 등록     | 날짜, 숫자, 객체 변환 등의 포맷 지정             |
| 인터셉터 등록    | 요청 전/후 가로채기 및 로깅, 인증, 트래킹 등        |
| 정적 리소스 매핑  | `/static/`, `/public/` 등 리소스 접근 설정 |
| 메시지 컨버터 설정 | JSON, XML 등 요청/응답 메시지 변환기 지정       |

***

### 구조

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    // 필요한 설정만 선택적으로 override 
}
```

***



WebMvcConfigurer와 @EnableWebMvc의 차이

| 항목       | WebMvcConfigurer | @EnableWebMvc       |
| -------- | ---------------- | ------------------- |
| 기본 설정 유지 | 유지됨 (자동 설정 작동)   | 대부분 무효화됨 (자동 설정 꺼짐) |
| 권장 방식    | Spring Boot에서 권장 | 잘못 사용 시 에러 많음       |
| 용도       | 커스터마이징 확장        | 완전 수동 설정 시 사용       |

##
