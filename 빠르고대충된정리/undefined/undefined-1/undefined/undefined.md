# 전역 에러 처리

## 스프링의 전역 에러 처리란?

> 전역 에러 처리는 **어플리케이션 전체에서 발생할 수 있는 예외를 한 곳에서 처리(통합 관리)**&#xD558;는 방식으로,\
> 예외가 발생해도 **일관된(표준화) 방식으로 사용자에게 응답**하고, **코드 중복 없이 예외 로직을 분리**할 수 있게 함.

***

### 동작 방식 프로세스..? 흐름...? 뭐시기

1. 컨트롤러 혹은 서비스에서 예외가 발생
2. Spring DispatcherServlet이 예외를 감지
3. 등록된 `@ControllerAdvice` 또는 `@RestControllerAdvice`가 해당 예외 타입을 핸들링
4. 사용자에게 정의된 응답 객체를 반환

***

### 핵심 구성 요소

| 구성 요소                   | 설명                                                       |
| ----------------------- | -------------------------------------------------------- |
| `@ControllerAdvice`     | 전역적으로 예외 처리 가능한 클래스 지정 (View 기반 MVC 포함)                  |
| `@RestControllerAdvice` | `@ControllerAdvice + @ResponseBody` → API(JSON) 응답 전용    |
| `@ExceptionHandler`     | 특정 예외 타입을 핸들링하는 메서드에 선언                                  |
| `ResponseEntity`        | HTTP 상태 코드와 메시지를 함께 반환할 때 사용                             |
| `Exception` 클래스         | 처리할 대상 예외 클래스 (ex: `RuntimeException`, `BizException` 등) |

***

### 기본 구조

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<?> handleIllegalArgument(IllegalArgumentException ex) {
        return ResponseEntity.badRequest().body("잘못된 인자입니다.");
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<?> handleAll(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body("예기치 못한 오류가 발생했습니다.");
    }
}
```

이거 생각보다 줄줄이 작성해야 함 좀 많이 해야함 좀 무지 많이 해야함 귀찮지만 해야함 하라는 것이다 김동욱

***

## 참고!! - 예외 처리 우선순위

1. 메서드 내부 `try-catch`
2. `@Controller` 클래스 내 `@ExceptionHandler`
3. `@ControllerAdvice` 또는 `@RestControllerAdvice`
4. Spring의 기본 예외 처리 (`BasicErrorController`)

* 여기서 시큐리티 내부 오류나 톰캣 오류는 따로!!!!!!!!!!!!!!!!!!!!!!!!!!!! 잡아줘야 함!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!이걸 몰라서 개고생함

***

