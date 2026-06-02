# XSSFilter

### 1. XSS (Cross Site Scripting)란?

> 공격자가 웹사이트에 **악성 스크립트(JavaScript 등)**&#xB97C; 삽입해, 해당 웹사이트를 방문한 다른 사용자의 브라우저에서 실행되도록 유도하는 공격 방식
>
> 쿠키 탈취, 세션 하이재킹, 사용자 입력 위조, 악성 링크 삽입 등을 하기 위해 공격함

***

### 2. XSSFilter란?

> XSS 공격을 필터 하는거

***

### 3. 필터 예시

| 기능             | 설명                                                  |
| -------------- | --------------------------------------------------- |
| `스크립트 태그 제거`   | `<script>`, `<img onerror=...>`, `javascript:` 등 제거 |
| `특수문자 이스케이프`   | `<`, `>`, `&`, `"` 등을 HTML 엔티티로 변환                  |
| `입력 필터링`       | 의심스러운 키워드, 패턴 정규식으로 필터링                             |
| `화이트리스트 기반 허용` | 허용된 태그만 출력 허용 (예: `<b>`, `<i>` 등만)                  |

***

### 4. 예시 코드 (Java Servlet Filter)

```java
public class XSSFilter implements Filter {
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        XSSRequestWrapper wrappedRequest = new XSSRequestWrapper((HttpServletRequest) request);
        chain.doFilter(wrappedRequest, response);
    }
}
```

#### `XSSRequestWrapper`

```java
public class XSSRequestWrapper extends HttpServletRequestWrapper {
    public XSSRequestWrapper(HttpServletRequest request) {
        super(request);
    }

    @Override
    public String getParameter(String name) {
        String value = super.getParameter(name);
        return sanitize(value);
    }

    private String sanitize(String value) {
        if (value != null) {
            value = value.replaceAll("<", "&lt;")
                         .replaceAll(">", "&gt;")
                         .replaceAll("\"", "&quot;")
                         .replaceAll("'", "&#x27;"); 
        }
        return value;
    }
}
```

