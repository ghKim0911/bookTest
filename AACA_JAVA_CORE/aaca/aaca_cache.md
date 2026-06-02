# AACA\_CACHE

### 사용 목적

> 캐시 추상화 모듈

### 구조

aaca\_cachee : 캐시 추상화 모듈\
최상위 패키지 : co.kr.aaca.cache\
하위 패키지 설명\
/enum : enum: USER, PRODUCT, TOKEN 등\
/dto : 캐시 키 요청 구조, 캐시 결과 응답 등\
/keyResolver : 인터페이스,캐시 키 생성 전략\
/service : 인터페이스, 공통 캐시 조회, 생성, 수정, 삭제\
/metaInfo : 캐시 만료 시간, 이름 등 메타 정보

***

```
co.kr.aaca.cache
├── enum             # CacheType (USER, PRODUCT, TOKEN 등)
├── dto              # 캐시 키 요청 구조, 캐시 결과 응답 등
├── keyResolver      # CacheKeyResolver 인터페이스
├── service          # CacheableService, CacheEvictService 등 인터페이스
└── metaInfo         # TTL, 캐시 이름 등 메타 정보 객체 or Enum
```
