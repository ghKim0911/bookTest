# springdoc-openapi(Swagger)

### 1. springdoc-openapi란?

> `springdoc-openapi`는 Spring Boot 애플리케이션에서 작성된 **REST API 코드(Controller, DTO 등)를 분석하여 OpenAPI 문서를 자동 생성**해주는 라이브러리\
> 자동 생성된 OpenAPI 명세는 Swagger UI를 통해 **웹에서 인터랙티브하게 시각화**

***

### 2. **Swagger UI란?**

| 구성 요소                      | 설명                                              |
| -------------------------- | ----------------------------------------------- |
| **Spring Web MVC**         | 애플리케이션의 API 구조 (Controller, Request/Response 등) |
| **springdoc-openapi-core** | Spring 코드를 분석해 OpenAPI 스펙 생성                    |
| **Swagger UI**             | 생성된 OpenAPI 문서를 웹 UI로 렌더링                       |
| **springdoc-openapi-ui**   | Swagger UI와 연동되는 자동 구성 기능 제공                    |

***

### 3. 동작 메커니즘 요약

#### 1. **Spring 코드 분석**

* `@RestController`, `@GetMapping`, `@RequestParam`, `@RequestBody` 등의 어노테이션을 스캔
* API 경로, 메서드, 파라미터, 응답 코드, 바디 구조 등을 수집

#### 2. **OpenAPI 문서 생성**

* 수집된 메타데이터를 바탕으로 **OpenAPI 3.0 JSON** 명세를 내부에서 생성
* 이 명세는 `/v3/api-docs`에서 확인 가능

#### 3. **Swagger UI와 연결**

* `/swagger-ui.html` 또는 `/swagger-ui/index.html` 접속 시 Swagger UI가 `/v3/api-docs`의 JSON 명세를 로딩하여 자동 렌더링

***

### 4. 주요 URL

| URL                                            | 설명                      |
| ---------------------------------------------- | ----------------------- |
| `/v3/api-docs`                                 | 자동 생성된 OpenAPI JSON 문서  |
| `/swagger-ui.html` or `/swagger-ui/index.html` | Swagger UI Web 문서 화면    |
| `/v3/api-docs.yaml`                            | YAML 형태로 API 문서 제공 (옵션) |

***

### 5. 자동 문서화 대상 예시

| 요소       | 감지 방식                                                         |
| -------- | ------------------------------------------------------------- |
| HTTP 메서드 | `@GetMapping`, `@PostMapping`, etc.                           |
| 경로(Path) | `@RequestMapping("/users")`                                   |
| 요청 파라미터  | `@RequestParam`, `@PathVariable`, `@RequestBody`              |
| 응답       | 메서드 리턴 타입 (`ResponseEntity`, DTO 등)                           |
| 검증 정보    | `@Valid`, `@NotNull`, `@Size` 등                               |
| 설명       | `@Operation`, `@Parameter`, `@Schema` 등 사용 가능 (OpenAPI 어노테이션) |

***

### 6. springdoc-openapi의 장점 (이론적 관점)

| 항목                | 설명                                    |
| ----------------- | ------------------------------------- |
| **자동 문서화**        | 코드 기반으로 API 명세 자동 생성                  |
| **UI 연동 자동화**     | Swagger UI가 자동으로 문서 렌더링               |
| **표준 준수**         | OpenAPI 3.0 표준에 따라 API 명세 생성          |
| **정적 문서 생성 가능**   | JSON/YAML 스펙을 파일로 추출해 정적 API 문서 생성 가능 |
| **API 테스트 도구 겸용** | Swagger UI에서 파라미터 입력 → 실제 API 호출 가능   |

