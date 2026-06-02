# AACA\_SECURITY

### 사용 목적

> spring security 설정 모듈

### 구조

aaca\_security : spring security 설정\
최상위 패키지 : co.kr.aaca.security\
하위 패키지 설명\
/config : spring security 설정, SecurityFilterChain, CORS, CSRF, 세션, 인증/인가 설정 전반\
/dto : 로그인 요청/응답, 인증 토큰 등\
/handler : spring security 핸들러, 인증/인가 실패 핸들러 (401, 403 처리)\
/filter : JWT 필터, IP 차단 필터,\
/auth : 토큰 발급, 파싱, 검증을 위한 유틸리티 또는 서비스\
/provider : 커스텀 AuthenticationProvider

***

```
co.kr.aaca.security
├── config            # Security 설정
├── dto               # 로그인 요청/응답, 인증 토큰 등
├── handler           # 인증/인가 핸들러
├── filter            # 커스텀 필터
├── auth              # 토큰 발급/파싱 유틸
└── provider          # 커스텀 AuthenticationProvider
```
