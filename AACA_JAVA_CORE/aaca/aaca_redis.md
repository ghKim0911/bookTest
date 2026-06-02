# AACA\_REDIS

### 사용 목적

> Redis 기반 캐시 구현 모듈

### 구조

aaca\_redis : Redis 기반 캐시 구현\
최상위 패키지 : co.kr.aaca.redis\
/config : Redis 캐쉬 설정 (RedisTemplate, TTL 등)\
/controller : 캐쉬 조회, 생성, 수정, 삭제 컨트롤러\
/service : 캐쉬 조회, 생성, 수정, 삭제 서비스

***

```
co.kr.aaca.redis
├── config           # RedisTemplate, TTL, 직렬화 설정
├── controller       # Redis 캐시 제어용 REST API
└── service          # CacheableService 구현 (Redis 전용)
```
