# 공통 CustomException



### 왜! 공통 `CustomException`이 필요한가?!

| 장점                | 설명                                    |
| ----------------- | ------------------------------------- |
| **역할 구분 명확화**     | 어떤 예외가 비즈니스 예외인지, 시스템 예외인지 바로 구분 가능   |
| **예외별 전용 처리기 가능** | `@ExceptionHandler`로 예외 타입별 응답 차별화 가능 |
| **코드 가독성 향상**     | 의도가 명확해져서 유지보수에 좋음                    |
| **보안 구분 처리**      | 예: 시스템 예외는 로그만 남기고 메시지는 감추기           |

***

### 예시

```
CustomException (공통 상위)
├── BizException           // 비즈니스 도메인 실패
└── SystemException        // 서버 내부 오류 (DB, I/O, API)
```

***

### 1. 공통 상위 예외: `CustomException`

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

***

### 2. 하위 예외들

`BizException`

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

`SystemException`

```java
public class SystemException extends CustomException {
    public SystemException(ErrorCode errorCode) {
        super(errorCode);
    }

    public SystemException(ErrorCode errorCode, Throwable cause) {
        super(errorCode, cause);
    }
}
```

| 분류                | 용도                           |
| ----------------- | ---------------------------- |
| `BizException`    | 도메인/비즈니스 로직 에러 (예: 주문 취소 불가) |
| `SystemException` | DB, 외부 API, 네트워크 등 시스템 실패    |

```java
throw new BizException(ErrorCode.USER_NOT_FOUND); // 강제로 에러 발생
```

***
