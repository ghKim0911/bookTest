# 에러 핸들링 통합 정리

| 클래스                         | 설명                            |
| --------------------------- | ----------------------------- |
| `ErrorCode`                 | 에러 코드, 메시지 키, HTTP 상태 통합 Enum |
| `MessageUtil`               | 메시지 키 → 다국어 메시지로 변환           |
| `BizException`              | 비즈니스 전용 공통 예외 클래스             |
| `CustomException`           | 모든 사용자 정의 예외의 상위 클래스          |
| `ResponseDTO` / `ResultDTO` | 응답 통일 포맷 구조                   |
| `GlobalExceptionHandler`    | 전역 예외 처리기 (핵심)                |

***

### 1. `ErrorCode`

```java
public enum ErrorCode {
    SUCCESS("COMMON-200", "common.success", HttpStatus.OK),
    USER_NOT_FOUND("USER-404", "user.notfound", HttpStatus.NOT_FOUND),
    VALIDATION_ERROR("VALID-400", "validation.error", HttpStatus.BAD_REQUEST),
    INTERNAL_ERROR("SYS-500", "system.internal", HttpStatus.INTERNAL_SERVER_ERROR);

    private final String code;
    private final String messageKey;
    private final HttpStatus httpStatus;

    ErrorCode(String code, String messageKey, HttpStatus httpStatus) {
        this.code = code;
        this.messageKey = messageKey;
        this.httpStatus = httpStatus;
    }

    public String getCode() { return code; }
    public String getMessageKey() { return messageKey; }
    public HttpStatus getHttpStatus() { return httpStatus; }
}
```

***

### 2. `MessageUtil`

```java
@Component
public class MessageUtil {

    private static MessageSourceAccessor accessor;

    public MessageUtil(MessageSource messageSource) {
        MessageUtil.accessor = new MessageSourceAccessor(messageSource);
    }

    public static String getMessage(String key, Object... args) {
        return accessor.getMessage(key, args, LocaleContextHolder.getLocale());
    }
}
```

***

### 3. 예외 계층 구조

&#x20;`CustomException` (상위)

```java
public abstract class CustomException extends RuntimeException {

    private final ErrorCode errorCode;

    protected CustomException(ErrorCode errorCode) {
        super(errorCode.getMessageKey());
        this.errorCode = errorCode;
    }

    protected CustomException(ErrorCode errorCode, Throwable cause) {
        super(errorCode.getMessageKey(), cause);
        this.errorCode = errorCode;
    }

    public ErrorCode getErrorCode() {
        return errorCode;
    }
}
```

#### `BizException`

```java
public class BizException extends CustomException {

    public BizException(ErrorCode errorCode) {
        super(errorCode);
    }

    public BizException(ErrorCode errorCode, Throwable cause) {
        super(errorCode, cause);
    }
}
```

***

### 4. 응답 DTO

#### `ResultDTO`

```java
@Data
@Builder
public class ResultDTO {
    private final String code;
    private final String message;
    private final String status;
    private final String error;
    private final String path;
    private final String timestamp;
}
```

#### `ResponseDTO<T>`

```java
@Data
@Builder
public class ResponseDTO<T> {
    private final ResultDTO errorResult;
    private final T data;
}
```

***

### 5. 전역 예외 처리기

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BizException.class)
    public ResponseEntity<ResponseDTO<Void>> handleBizException(BizException ex, HttpServletRequest request) {
        return buildErrorResponse(ex.getErrorCode(), request);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<ResponseDTO<Void>> handleValidation(MethodArgumentNotValidException ex, HttpServletRequest request) {
        String errorMessage = ex.getBindingResult().getFieldErrors().stream()
            .map(FieldError::getDefaultMessage)
            .findFirst().orElse("유효하지 않은 입력입니다.");

        ErrorCode code = ErrorCode.VALIDATION_ERROR;

        ResultDTO result = ResultDTO.builder()
            .code(code.getCode())
            .message(errorMessage)
            .status(String.valueOf(code.getHttpStatus().value()))
            .error(code.getHttpStatus().getReasonPhrase())
            .path(request.getRequestURI())
            .timestamp(LocalDateTime.now().toString())
            .build();

        return ResponseEntity.badRequest()
            .body(ResponseDTO.<Void>builder().errorResult(result).data(null).build());
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ResponseDTO<Void>> handleGeneral(Exception ex, HttpServletRequest request) {
        ErrorCode code = ErrorCode.INTERNAL_ERROR;

        ResultDTO result = ResultDTO.builder()
            .code(code.getCode())
            .message(MessageUtil.getMessage(code.getMessageKey()))
            .status(String.valueOf(code.getHttpStatus().value()))
            .error(code.getHttpStatus().getReasonPhrase())
            .path(request.getRequestURI())
            .timestamp(LocalDateTime.now().toString())
            .build();

        return ResponseEntity.status(code.getHttpStatus())
            .body(ResponseDTO.<Void>builder().errorResult(result).data(null).build());
    }

    // 공통 응답 빌더
    private ResponseEntity<ResponseDTO<Void>> buildErrorResponse(ErrorCode code, HttpServletRequest request) {
        ResultDTO result = ResultDTO.builder()
            .code(code.getCode())
            .message(MessageUtil.getMessage(code.getMessageKey()))
            .status(String.valueOf(code.getHttpStatus().value()))
            .error(code.getHttpStatus().getReasonPhrase())
            .path(request.getRequestURI())
            .timestamp(LocalDateTime.now().toString())
            .build();

        return ResponseEntity.status(code.getHttpStatus())
            .body(ResponseDTO.<Void>builder().errorResult(result).data(null).build());
    }
}
```

***

### messages\_ko.properties (일부)

```properties
common.success=요청이 정상적으로 처리되었습니다.
validation.error=입력값이 유효하지 않습니다.
user.notfound=사용자를 찾을 수 없습니다.
system.internal=시스템 오류가 발생했습니다.
```

***

## 오류 발생 예시

```java
throws new BizException(ErrorCode.USER_NOT_FOUND));
```

#### 클라이언트 응답 예

```json
{
  "errorResult": {
    "code": "USER-404",
    "message": "사용자를 찾을 수 없습니다.",
    "status": "404",
    "error": "Not Found",
    "path": "/api/users/100",
    "timestamp": "2025-06-18T13:00:00"
  },
  "data": null
}
```

***

