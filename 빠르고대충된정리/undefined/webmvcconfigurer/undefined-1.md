# 메시지 컨버터

### 1. 메시지 컨버터(Message Converter)란?

> Spring MVC에서 HTTP 요청과 응답 본문을\
> **자바 객체 ↔ JSON, XML, 문자열 등**으로 **자동 변환**해주는 컴포넌트
>
> 메시지 컨버터는 이 형식 차이를 자동으로 매핑해주는 **중간 번역기 역할**

***

### 2. 사용이유?

#### HTTP 요청과 자바 객체 간의 형식이 다르기 때문

| HTTP 본문(body)                        | 자바 코드                   |
| ------------------------------------ | ----------------------- |
| JSON: `{"name":"홍길동"}`               | Java: `new User("홍길동")` |
| Plain Text: `"hello"`                | Java: `String`          |
| XML: `<user><name>홍길동</name></user>` | Java: `User` 객체         |

***

### 3. 동작 시점?

#### Controller에서 아래 애너테이션을 사용할 때 동작

| 애너테이션             | 의미                         |
| ----------------- | -------------------------- |
| `@RequestBody`    | 요청 본문을 자바 객체로 변환 (역직렬화)    |
| `@ResponseBody`   | 자바 객체를 HTTP 본문에 작성 (직렬화)   |
| `@RestController` | 모든 응답에 `@ResponseBody` 포함됨 |

> → 메시지 컨버터가 **요청과 응답**을 자동으로 처리해줌

***

### 4. 기본 제공 컨버터 종류 (Spring Boot 기준)

| 클래스                                    | 처리 타입        | 설명                                  |
| -------------------------------------- | ------------ | ----------------------------------- |
| `MappingJackson2HttpMessageConverter`  | JSON ↔ Java  | Jackson 기반 (가장 일반적)                 |
| `StringHttpMessageConverter`           | 문자열 ↔ Java   | 일반 텍스트 처리                           |
| `ByteArrayHttpMessageConverter`        | 바이트 배열 처리    | 파일 다운로드 등                           |
| `FormHttpMessageConverter`             | 폼 데이터 ↔ Java | `application/x-www-form-urlencoded` |
| `Jaxb2RootElementHttpMessageConverter` | XML ↔ Java   | JAXB 기반 XML 처리 (옵션)                 |

***

### 5. 등록/설정 방식

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void configureMessageConverters(List<HttpMessageConverter<?>> converters) {
        ObjectMapper mapper = new ObjectMapper();
        // 커스텀 설정: 날짜 포맷, null 제거 등
        mapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);

        MappingJackson2HttpMessageConverter jsonConverter =
            new MappingJackson2HttpMessageConverter(mapper);

        converters.add(jsonConverter);
    }
}
```

또는

```java
@Configuration
public class JacksonConfig {

    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper objectMapper = new ObjectMapper();
    
        // 날짜 포맷 설정
        objectMapper.setDateFormat(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss"));
    
        // null 값은 출력하지 않음
        objectMapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
    
        // snake_case로 출력되도록 설정
        objectMapper.setPropertyNamingStrategy(PropertyNamingStrategies.SNAKE_CASE);
    
        // 타임존 설정
        objectMapper.setTimeZone(TimeZone.getTimeZone("Asia/Seoul"));
    
        return objectMapper;
    }
```

}
