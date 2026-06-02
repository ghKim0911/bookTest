# ErrorCode Enum

### 1. `ErrorCode` Enum 설계 목적

* 에러 코드와 메시지를 **타입 안정성 있게 관리**
* 메시지 키와 실제 메시지 분리 → 다국어 지원(i18n)과 연동 용이
* 중복/오타 없는 에러 코드 통일
* 예외를 생성할 때 `ErrorCode`만 넘기면 응답 처리 자동화 가능

***

### 2. 예시

```java
public enum ErrorCode {

    // 공통 성공
    SUCCESS("COMMON-200", "common.success", HttpStatus.OK),

    // 일반 오류
    INTERNAL_ERROR("COMMON-500", "common.internal", HttpStatus.INTERNAL_SERVER_ERROR),
    INVALID_REQUEST("COMMON-400", "common.invalid_request", HttpStatus.BAD_REQUEST),
    ACCESS_DENIED("COMMON-403", "common.access_denied", HttpStatus.FORBIDDEN),

    // 유효성 검사 오류
    VALIDATION_ERROR("VALID-400", "validation.error", HttpStatus.BAD_REQUEST),

    // 사용자 관련
    USER_NOT_FOUND("USER-404", "user.notfound", HttpStatus.NOT_FOUND),
    USER_DUPLICATE("USER-409", "user.duplicate", HttpStatus.CONFLICT),

    // 주문 관련
    ORDER_NOT_FOUND("ORDER-404", "order.notfound", HttpStatus.NOT_FOUND),
    ORDER_ALREADY_COMPLETE("ORDER-409", "order.already_complete", HttpStatus.CONFLICT),

    // 인증 관련
    AUTH_UNAUTHORIZED("AUTH-401", "auth.unauthorized", HttpStatus.UNAUTHORIZED),
    AUTH_FORBIDDEN("AUTH-403", "auth.forbidden", HttpStatus.FORBIDDEN),
    AUTH_TOKEN_EXPIRED("AUTH-401-EX", "auth.token_expired", HttpStatus.UNAUTHORIZED);

    private final String code;
    private final String messageKey;  // i18n 메시지 키
    private final HttpStatus httpStatus;

    ErrorCode(String code, String messageKey, HttpStatus httpStatus) {
        this.code = code;
        this.messageKey = messageKey;
        this.httpStatus = httpStatus;
    }

    public String getCode() {
        return code;
    }

    public String getMessageKey() {
        return messageKey;
    }

    public HttpStatus getHttpStatus() {
        return httpStatus;
    }
}
```
