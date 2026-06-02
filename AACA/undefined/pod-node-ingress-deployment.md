# Pod, Node, Ingress, Deployment

### Pod?

> 쿠버네티스에서컨테이너 실행의 최소 단위

### Node?

> 쿠버네티스에서  실제 컨테이너(Pod)가 배치되는 워커 서버

### Service?

> Pod는 생성·삭제될 때마다 IP가 바뀌므로, 안정적인 접근 엔드포인트를 제공하는 오브젝트

### Ingress?

> HTTP/HTTPS 요청을 클러스터 내부 서비스로 라우팅
>
> L7 (애플리케이션 계층) 로드밸런싱 담당 - 이부분 공부하기

### Deployment?

> Pod의 선언적 배포·관리 오브젝트
>
> 원하는 Pod 개수(Replica) 유지, 롤링 업데이트, 롤백 지원

