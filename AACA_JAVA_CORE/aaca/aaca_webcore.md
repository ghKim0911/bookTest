# AACA\_WEBCORE

### 사용 목적

> WEB CORE 모듈

### 구조

aaca\_webcore : Web Core\
최상위 패키지 : co.kr.aaca.webcore\
하위 패키지 설명\
/context : aaca\_core/context 내부 인터페이스의 실제 구현\
/resolver : HandlerMethodArgumentResolver(@LoginUser, @LocaleParam, @TraceId 등 커스텀 파라미터 주입)\
/interceptor : LocaleInterceptor, TraceIdInterceptor, LoggingInterceptor 등 요청 진입 시 MDC 설정, 공통 헤더 체크 등에 사용\
/filter : MDC 설정, Request/Response 로깅\
/config/web : WebMvcConfigurer 설정, 인터셉터/리졸버 등록, 메시지 컨버터 추가\
/config/async : async 관련 config 설정 (threadPoolTaskExecutor, getAsyncExecutor 설정 등)\
/enums : 통신 상태 관련 enums - CONTINUE(100, "Continue")등\
/locale/controller : 사용자 언어 설정 동적으로 변경\
/locale/utils : ResponseUtils(글로벌 전역 에러처리에서 사용할 구조. aaca\_core/domain/common/dto/ResponseDTO를 사용\
/advice : 글로벌 전역 에러 처리



***

```
co.kr.aaca.webcore
├── context // core의 RequestContextAccessor 구현체
├── resolver // 커스텀 ArgumentResolver (@LoginUser 등)
├── interceptor // 인터셉터 (TraceId, Locale, Logging 등)
├── filter // 서블릿 필터 (MDC, 로깅 등)
├── config
│ ├── web // WebMvcConfigurer, 인터셉터/리졸버 등록
│ └── async // @EnableAsync, ThreadPoolTaskExecutor 설정
├── enums // HTTP 통신 상태, 공통 응답 코드 등
├── locale
│ ├── controller // 언어 변경 API (e.g. /api/locale)
│ └── utils // ResponseUtils, 메시지 변환 처리 등
└── advice // 글로벌 전역 예외 처리 (GlobalExceptionHandler 등)
```
