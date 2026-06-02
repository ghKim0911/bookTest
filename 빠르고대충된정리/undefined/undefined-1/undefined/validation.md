# Validation 처리 통합

### 1. 유저 요청 DTO (검증 어노테이션 + 메시지 키 사용)

```java
@Getter
@Setter
public class UserCreateRequest {

    @NotBlank(message = "{user.name.required}")
    private String name;

    @Email(message = "{user.email.invalid}")
    private String email;

    @Size(min = 8, message = "{user.password.size}")
    private String password;
}
```

### 2. 컨트롤러 사용 예시

```java
@PostMapping
public ResponseEntity<?> createUser(@Valid @RequestBody UserCreateRequest request) {
    // 이 안에서는 validation 실패 시 예외로 처리
    return ResponseEntity.ok(...);
}
```
