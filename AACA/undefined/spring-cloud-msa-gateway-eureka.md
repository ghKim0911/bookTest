# spring cloud, MSA, gateway, eureka

### spring cloud?

> 마이크로서비스 아키텍처(MSA) 를 쉽게 구현할 수 있도록 다양한 분산 시스템 패턴(components) 을 제공하는 Spring 기반 프레임워크 모음집
>
> MSA 운영에 필요한 인프라 기능들을 Spring 진영에서 제공

왜 인프라 기능을 spring에서 제공해? MSA는 서비스 코드와 인프라가 긴밀히 맞물리기 때문. MSA에서는 서비스 간 통신/발견/장애제어 같은 인프라적 문제가 애플리케이션 코드 수준에서 직접 영향을 미침

### MSA?

> 하나의 큰 프로그램을 역할  별로 여러 개의 작은 서비스로 쪼갠 것

### Gateway?

> 네트워크/시스템의 경계에서 트래픽을 제어·변환·보안·라우팅하는 출입구 역할

### Spring Cloud Gateway?

> MSA에서 모든 외부 요청의 진입점 역할을 하며, 요청을 적절한 서비스로 라우팅, 필터링, 인증/인가, 모니터

### 라우팅?

> 목적지까지 데이터를 전달하기 위해 경로(Route)를 선택하는 행위

### Spring Cloud Eureka?

> Service Discovery(서비스 디스커버리) 서버
>
> 서비스 등록/검색(Discovery) 기능을 제공해, 클라이언트가 서비스 위치를 몰라도 이름으로 호출할 수 있게 해 줌

## Q. 그럼 Spring cloud Gateway+Eureka 구조와  쿠버네티스의  Ingress+Service 구조가 같지 않나?

## 안 된다. OS 4계층과 7계층의 차이가 있다.

ㄴㅖ...? 기본이 부족해서 다시 찾아봐야 합니다. 컴공들은 너무 부러운 것

### OS 7계층

> 7계층 - 어플리케이션 계층, HTTP/HTTPS
>
> 4계층 - 전송 계층, TCP/UDP

## Spring cloud Gateway+Eureka는 둘 다 7계층

## K8s Service는 4계층 + K8s Ingress는 7계층

K8s Service는 단순 L4 로드밸런싱이라 L4 라우팅 만으로는 세밀한 트래픽 제어 부족

K8s Ingress는 L7이긴 한데 MSA 간 내부 서비스-서비스 간 라우팅/정책까지 커버하지는 않음

### Ingress + Service 만 쓰면 MSA의 본질적인 문제(동적 서비스 발견, 장애 전파 차단, 인증/인가, 세밀한 트래픽 제어) 를 다루지 못함
