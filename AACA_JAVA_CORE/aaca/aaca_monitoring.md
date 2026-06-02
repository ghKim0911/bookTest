# AACA\_MONITORING

### 사용 목적

> 모니터링 모듈

### 구조

aaca\_monitoring : 모니터링 모듈, Actuator 적용\
최상위 패키지 : co.kr.aaca.monitoring\
하위 패키지 설명\
/dto : 메트릭, 타이머 결과, AOP 수집 값 등 모니터링 전용 응답 포맷\
/config : 커스텀 등록자 설정\
/utils : Timer, Counter 도우미\
/aspect : 어노테이션 기반 AOP\
/annotation 커스텀 모니터링 어노테이션

***

```
co.kr.aaca.monitoring
├── config    // 커스텀 등록자 설정
├── dto    // 메트릭, 타이머 결과, AOP 수집 값 등 모니터링 전용 응답 포맷
├── utils    // Timer, Counter 도우미
├── aspect    // 어노테이션 기반 AOP
└── annotation // 커스텀 모니터링 어노테이션
```
