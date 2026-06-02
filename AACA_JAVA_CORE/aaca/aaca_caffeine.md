# AACA\_CAFFEINE

### 사용 목적

> Caffeine 기반 캐시 구현 모듈

### 구조

aaca\_caffeine : Caffeine 기반 캐시 구현\
최상위 패키지 : co.kr.aaca.caffeine\
하위 패키지 설명\
/config : 카페인 캐쉬 설정\
/controller : 캐쉬 조회, 생성, 수정, 삭제 컨트롤러\
/service : 캐쉬 조회, 생성, 수정, 삭제 서비스

***

```
co.kr.aaca.caffeine
├── config           # Caffeine CacheManager, TTL 설정
├── controller       # 캐시 제어용 REST API
└── service          # CacheableService 구현 (Caffeine 전용)
```
