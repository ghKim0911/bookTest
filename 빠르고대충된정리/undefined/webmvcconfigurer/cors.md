# CORS

### 1. CORS란?

> **CORS(Cross-Origin Resource Sharing)**&#xC758; 약자로 **브라우저**가 **다른 출처(origin)의 리소스에 접근**할 수 있도록 허용하는 **보안 정책**
>
> CORS는 **브라우저에서만** 작동하는 **보안 정책**이다

* 기본적으로 **브라우저는 같은 출처(same-origin)**&#xC758; 리소스에만 접근을 허용
* 다른 출처의 리소스를 요청하려면, **서버가 명시적으로 허용(CORS 설정)**&#xD574;야 함

***

### 2. 출처(origin)란?

> **출처(origin)** = `프로토콜 + 호스트 + 포트`

| 구성 요소 | 예시           |
| ----- | ------------ |
| 프로토콜  | http / https |
| 호스트   | example.com  |
| 포트    | :8080        |

***

### 3. 주요 CORS 헤더

| 헤더                                 | 설명                                      |
| ---------------------------------- | --------------------------------------- |
| `Access-Control-Allow-Origin`      | 허용된 origin 설정 (`*` 또는 `https://...`)    |
| `Access-Control-Allow-Methods`     | 허용된 HTTP 메서드 (GET, POST 등)              |
| `Access-Control-Allow-Headers`     | 허용된 요청 헤더 (Authorization 등)             |
| `Access-Control-Allow-Credentials` | 쿠키 등 포함 여부 (`true` 설정 시 꼭 origin 명시 필요) |

***

