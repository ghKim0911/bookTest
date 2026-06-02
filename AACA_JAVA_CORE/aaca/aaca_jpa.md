# AACA\_JPA

### 사용 목적

> JPA 설정 모듈

### 구조

aaca\_jpa : JPA 설정\
최상위 패키지 : co.kr.aaca.jpa\
하위 패키지 설명\
/config/auditor : AuditorAware 설정, AuditorAwareImpl(Auditing 기능을 확장 하여 등록자, 수정지 등의 정보를 가지고 옴)\
/config/db : JpaConfig 설정\
/dao : PageDTO, ResponsePageDTO\
/listner : EntityLoggingListener\
/utils : PageUtils - aaca\_core/domain/common/entity/pageEntity 사용. 초기값 주입, getPageValue, getSizeValue, getDirectionValue, getProperties 등등\
/repository : 공통 쿼리/페이징 동작을 제공하는 추상 클래스 또는 인터페이스

***

```
co.kr.aaca.jpa
├── config
│   ├── auditor        # AuditorAware 설정 (등록자/수정자 자동 처리용)
│   └── db             # JpaConfig, @EnableJpaRepositories, @EnableJpaAuditing 등
├── dao                # PageDTO, ResponsePageDTO
├── listener           # EntityLoggingListener - @EntityListeners용
├── utils              # PageUtils – pageEntity 기반 페이징 유틸
└── repository         # BaseRepository, BaseRepositoryImpl (공통 JPA 동작 추상화)


```
