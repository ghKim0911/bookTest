# 포맷터(Formatter)

### 1.포맷터(Formatter)란?

> **문자열 ↔ 객체** 를 “사람이 보기 좋은 형식”과 “프로그램이 다루기 좋은 값”으로 상호 변환하는 컴포넌트

***

### 2. 사용 이유?

| 문제                                                 | Formatter가 해결하는 점                                                           |
| -------------------------------------------------- | --------------------------------------------------------------------------- |
| **요청 파라미터**는 항상 문자열로 전달됨 → 컨트롤러가 도메인 객체를 직접 받기 어렵다 | “`yyyy-MM-dd`” 문자열을 `LocalDate` 로 변환, `"ACTIVE"` 를 `StatusEnum.ACTIVE` 로 변환 |
| **응답** 때 객체를 그대로 출력하면 사람이 읽기 불편하다                  | `BigDecimal` → “1,234,567.89” 같은 가독성 좋은 문자열로 직렬화                            |

***

### 3. 작동 구조

1. **등록** — `WebMvcConfigurer#addFormatters(FormatterRegistry)`\
   개발자가 커스텀 Formatter(또는 Converter) 를 레지스트리에 올림
2.  **요청**\
    브라우저 → 서버\\

    ````http
    GET /api?birth=1996-09-11
    ```\
    DispatcherServlet → HandlerMethod 바인딩 시 Formatter 가 문자열 `"1996-09-11"` 을 `LocalDate` 로 변환
    ````
3. **응답**\
   컨트롤러가 `LocalDate` 반환 → HTTP 메시지 컨버터 직전에 Formatter 가 “1996년 9월 11일” 같이 지정한 문자열 형태로 다시 변환

***

### 4. 표준 Formatter 예시

| 타입                | 기본 포맷                            |
| ----------------- | -------------------------------- |
| `@DateTimeFormat` | 날짜/시간 — `yyyy-MM-dd`, ISO-8601 등 |
| `@NumberFormat`   | 숫자/통화 — 천 단위 구분, 소수점 자리          |

***

### 5.커스텀 Formatter 예시

```java
public class LocalDateFormatter implements Formatter<LocalDate> {

    private final DateTimeFormatter dtf = DateTimeFormatter.ofPattern("yyyy-MM-dd");

    @Override           // String -> LocalDate
    public LocalDate parse(String text, Locale locale) {
        return LocalDate.parse(text, dtf);
    }

    @Override           // LocalDate -> String
    public String print(LocalDate object, Locale locale) {
        return dtf.format(object);
    }
}
```

* **Locale** 를 받아 언어·국가별 포맷 분기 가능
* `WebMvcConfigurer` 의 `addFormatters` 에서 `registry.addFormatter(new LocalDateFormatter())` 로 등록

***
