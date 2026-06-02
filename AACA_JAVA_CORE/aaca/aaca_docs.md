# AACA\_DOCS

### 사용 목적

> 문서화 설정 모듈

### 구조

aaca\_docs : 문서화 모듈\
최상위 패키지 : co.kr.aaca.docs\
하위 패키지 설명\
/config :SwaggerConfig\
/annotation : 커스텀 어노테이션\
/dto : 공통 문서 Response 스펙\
/utils : Swagger 문서 생성 도우미

***

```
aaca_docs : 문서화 모듈
└── co.kr.aaca.docs
    ├── config         # SwaggerConfig 설정 (Docket, API Info, Security 설정 등)
    ├── annotation     # 문서용 커스텀 어노테이션 (@DocsHidden, @DocsGroup 등)
    ├── dto            # 공통 문서 Response 스펙 정의 (예: SwaggerResponse<T>)
    └── utils          # Swagger 문서 생성 도우미 (TagBuilder, ResponseGenerator 등)
```
