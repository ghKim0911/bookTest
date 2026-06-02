# Spring에서 i18n 사용할 때 (REST API)

### **REST API 기반 백엔드 (Spring Boot + JSON 응답)**

> 프론트엔드가 분리된 구조 (React/Vue 등), 백엔드는 메시지를 JSON으로 반환

#### 아키텍처 구성

```
[React/Vue 프론트엔드]
     |
     v
[REST API (Spring Controller)]
     |
     v
[MessageSource → messages_xx.properties]
```

#### 흐름 설명

1. 클라이언트가 `Accept-Language: en` 헤더와 함께 API 호출
2. Spring의 `LocaleResolver`가 `en`으로 해석
3. 컨트롤러 내부 또는 ExceptionHandler에서 MessageSource로 다국어 메시지 생성
4. JSON 응답에 다국어 메시지를 포함하여 반환

#### 예시 응답

```json
{
  "code": "VALIDATION_ERROR",
  "message": "Name is required"
}
```

#### 코드 예시

```java
@GetMapping("/hello")
public ResponseEntity<?> hello(Locale locale) {
    String message = messageSource.getMessage("greeting", null, locale);
    return ResponseEntity.ok(Map.of("message", message));
}
```
