# AACA\_CORE

### 사용 목적

> WEB, WEBFLUX등에 구애받지 않고 사용할 수 있는 모듈

### 구조

aaca\_core : 공통 컴포넌트, 공통 핵심 모듈\
최상위 패키지 : co.kr.aaca.core\
하위 패키지 설명\
/adaptor : JSON 변환(Gson)에서 Java 8의 날짜/시간 타입을 직렬화/역직렬화(serialize/deserialize)하기 위한 어댑터 클래스들이 위치\
/config : 일반 config 설정 (Gson 빈 등록, ObjectMapper 등록- com.fasterxml.jackson.databind.), ExpressionParser, StandardEvaluationContext(spel 관련 설정 등록)\
/exception : exception 등록 (commException, BizException, SysException)\
/mapper : DTO와 Entity 간의 변환(매핑)을 담당하는 인터페이스 또는 클래스들을 포함\
/message/vo : MessageVO\
/message/config : 다국어 처리, MessageSource 설정\
/message/utils : 메세지 프로퍼티 값 메모리에 올리기\
/utils : 프로젝트 전반에서 자주 사용하는 공통 유틸리티 클래스들을 모아둔 곳 (DateUtils, StringUtils, ReflectionUtils처럼 세분화)\
/domain/common/entity : Entity에서 재사용 가능한 공통 필드/베이스 클래스\
/context : 사용자 ID, traceId, locale 등 공통 정보 보관 용도 인터페이스\
/converter : Enum <-> String 양방향 변환 제어 (Web + DB)\
/annotation : 커스텀 어노테이션\
/constants : 상수 모음 (문자열 상수, 코드 값, 타입 등)\
/enums/comm : 시스템 공통적으로 사용하는 열거형 타입 enum 들\
/enums/error : 오류시 사용하는 enums



***

```
co.kr.aaca.core
├── adaptor                     # Gson 기반 JSON 변환용 어댑터 (Java 8 시간 타입 등)
├── annotation                  # 커스텀 어노테이션 (@LoginUser 등)
├── config                      # 공통 Config 클래스 (ObjectMapper, SpEL 등)
├── constants                   # 공통 상수 정의 (문자열, 코드값, 타입 등)
├── context                     # 요청 범위 사용자 정보(userId, traceId, locale) 접근용 인터페이스
├── converter                   # Enum ↔ String 변환기 (Web 컨버터, JPA AttributeConverter)
├── domain
│   └── common
│       ├── dto                # 공통 응답 객체 DTO (ResponseDTO 등)
│       └── entity             # 공통 엔티티 필드 정의 (BaseEntity, Auditable 등)
├── enums
│   ├── comm                   # 공통 열거형 (YN, Gender, Role 등 시스템 enum)
│   └── error                  # 오류 처리용 열거형 (ErrorCode, ErrorType 등)
├── exception                   # 공통 예외 구조 (CommException, BizException, SysException 등)
├── mapper                      # DTO ↔ Entity 변환 매퍼 인터페이스/클래스
├── message
│   ├── config                 # 다국어 메시지 처리 설정 (MessageSource 빈 등)
│   ├── utils                  # 메시지 조회 유틸 클래스 (MessageUtils 등)
│   └── vo                     # 메시지 관련 VO 객체
└── utils                       # 범용 유틸 클래스 모음 (DateUtils, StringUtils, ReflectionUtils 등)

```
