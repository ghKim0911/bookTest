# 메세지 포맷(규격) 설정

### 메시지 포맷이란?

**서버와 클라이언트가 주고받는 데이터의 통일된 구조 형식**을 의미\
특히 REST API에서는 **성공/실패 여부와 무관하게 일관된 응답 포맷을 유지하는 것**이 중요

***

### 메시지 포맷을 정하는 이유유?

* 프론트엔드와 백엔드 간 **명확한 계약(Contract) 유지**
* 오류 처리 일관성 확보 (코드 기반 핸들링 가능)
* 공통 응답 구조로 인해 **응답 파싱과 예외 처리 로직 단순화**
* Swagger 문서 등 API 명세화에 유리

***

### Spring 기본 에러 응답 예시 (미정의 시)

```json
{
  "timestamp": "2024-04-24T01:50:22.101+00:00",
  "status": 500,
  "error": "Internal Server Error",
  "trace": "java.lang.NumberFormatException...",
  "message": "No message available",
  "path": "/rest"
}
```

* `trace` 등 불필요한 내부 정보 포함 → 보안 및 사용자 경험에 부정적
* 예외 처리 시 프론트에서 일관된 처리 어려움

***

### 커스텀 응답 포맷 설계

#### 공통 응답 객체: `ResponseDTO<T>`

```java
@Data
public class ResponseDTO<T> {
    private ResultDTO errorResult;  // 에러 또는 상태 정보
    private T data;                 // 실제 응답 데이터

    @Builder
    public ResponseDTO(ResultDTO errorResult, T data) {
        this.errorResult = errorResult;
        this.data = data;
    }
}
```

#### 에러/상태 정보 객체: `ResultDTO`

```java
@Data
@ToString
public class ResultDTO {
    private String code;        // 비즈니스 에러 코드
    private String message;     // 사용자 친화적인 메시지
    private String status;      // HTTP 상태 코드
    private String path;        // 요청 URL
    private String error;       // Spring 기본 에러명
    private String timestamp;   // 응답 시간

    @Builder
    public ResultDTO(String code, String message, String status, String error, String path) {
        this.code = code;
        this.message = message;
        this.status = status;
        this.error = error;
        this.path = path;
        this.timestamp = new Timestamp(System.currentTimeMillis()).toString();
    }
}
```

***

### 응답 예시

#### 성공 응답

```json
{
  "errorResult": {
    "code": "SUCCESS",
    "message": "요청이 정상 처리되었습니다.",
    "status": "200",
    "error": "",
    "path": "/api/users",
    "timestamp": "2025-06-18T12:34:56.000"
  },
  "data": {
    "id": 1,
    "name": "홍길동"
  }
}
```

#### 실패 응답

```json
{
  "errorResult": {
    "code": "VALIDATION_ERROR",
    "message": "이름은 필수 항목입니다.",
    "status": "400",
    "error": "Bad Request",
    "path": "/api/users",
    "timestamp": "2025-06-18T12:34:56.000"
  },
  "data": null
}
```
