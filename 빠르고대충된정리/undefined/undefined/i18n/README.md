# i18n

### 1. 국제화(i18n)란?

> **Internationalization (i18n)**&#xC740; “소프트웨어가 여러 언어와 지역(국가)에 따라 동작할 수 있도록 설계하는 과정”을 의미

***

### 2. Spring Framework의 i18n 지원 구조

Spring은 국제화를 다음과 같은 **핵심 컴포넌트**로 구성하여 지원

| 구성요소                          | 설명                                                  |
| ----------------------------- | --------------------------------------------------- |
| `MessageSource`               | 메시지를 읽는 인터페이스. `messages.properties` 같은 파일에서 문자열 로딩 |
| `LocaleResolver`              | 현재 사용자 또는 요청의 언어(Locale)를 결정함                       |
| `LocaleContextHolder`         | 현재 쓰레드/세션의 Locale 정보를 보관                            |
| `ResourceBundleMessageSource` | Java 표준 `ResourceBundle` 기반 메시지 처리 클래스              |
| `LocaleChangeInterceptor`     | 요청에서 언어 변경을 가능하게 해주는 인터셉터 (예: `?lang=ko`)           |

***

### 3. 메시지 처리 방식

Spring의 i18n 메시지는 **다국어 메시지 파일**(예: `messages_ko.properties`, `messages_en.properties`)을 기준으로 관리

* 메시지는 **Key-Value** 형태로 정의
*   예:

    ```properties
    greeting=Hello!
    ```

다음 흐름으로 처리:

```
1. 클라이언트가 요청 → 
2. LocaleResolver가 사용자의 Locale 결정 → 
3. MessageSource가 해당 언어의 메시지 파일을 로딩 → 
4. 메시지 반환
```

***

### 4. Locale (언어 설정)

Locale은 언어 및 국가 정보를 가진 객체로, Java에서 `java.util.Locale`로 제공됨.ㅇ

* 예:
  * `ko_KR` → 한국어 (대한민국)
  * `en_US` → 영어 (미국)
  * `ja_JP` → 일본어 (일본)

Spring은 이 `Locale` 객체를 기준으로 메시지 파일을 선택함.

***

### 5. 국제화와 지역화의 차이

| 용어                          | 의미                               |
| --------------------------- | -------------------------------- |
| Internationalization (i18n) | 다국어를 지원하도록 **설계**하는 일            |
| Localization (l10n)         | 특정 지역/언어에 맞게 **실제로 번역하고 적용**하는 일 |

> 즉, i18n은 기반을 만드는 것이고, l10n은 그 위에 실제 언어를 입히는 일임.

***

### 6. 스프링 i18n의 사용 목적

| 목적            | 설명                                   |
| ------------- | ------------------------------------ |
| UI 메시지 다국어 처리 | 버튼/에러/라벨 등 모든 텍스트가 다국어로 출력됨          |
| 에러 메시지 통일 관리  | Validation/System 오류 등 일관된 메시지 사용 가능 |
| 글로벌 서비스 기반 구축 | 사용자 환경에 따라 자연스러운 서비스 제공 가능           |

***



사담) i18n이 뭔 의마가 있는게 아니라 약어인데 i랑 n사이에 18글자 있다고 i18n이라고 한댄다 난리부르스네
