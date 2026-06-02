# AACA\_APIEXTERNAL

### 사용 목적

> api 외부 통신 어댑터 모듈

### 구조

aaca\_apiexternal : api 외부 통신 어댑터 모듈\
최상위 패키지 : co.kr.aaca.apiexternal\
하위 패키지 설명\
/adapter : template들의 인터페이스 (httpAdaptor)\
/template : WebClientTemplate, SSETemplate, WebSocketTemplate\
/config : WebClient 설정 등<br>

***

```
co.kr.aaca.apiexternal
├── adapter
│   └── HttpAdaptor.java          # 외부 통신 인터페이스 정의
│
├── template
│   ├── WebClientTemplate.java    # WebClient 구현체
│   ├── SSETemplate.java          # Server Sent Events 구현체
│   └── WebSocketTemplate.java    # WebSocket 구현체
│
└── config
    └── WebClientConfig.java      # Bean 등록, 타임아웃 등 설정

```
