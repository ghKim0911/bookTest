# AACA\_BATCH

### 사용 목적

> 배치 core 모듈

### 구조

aaca\_batch : 배치 core 모듈 (job, step없음, 로그 설정 포함)\
최상위 패키지 : co.kr.aaca.batch\
하위 패키지 설명\
/ : CommandLineRunner위치\
/controller : job 실행 컨트롤러 (async 포함, REST 트리거 엔드포인트)\
/service : job 실행 서비스\
/dto : 배치 실행결과, paramDTO\
/utils : 배치 util\
/executor : 실제 Job 실행 위임 클래스, Job 이름 기반 실행기\
/config : Batch 관련 설정 모듈, BatchConfigurer, JobLauncher, ThreadPoolTaskExecutor , @EnableBatchProcessing 포함, JobRegistry , 비동기용 TaskExecutor, JobLauncher 설정 등

***

```
aaca_batch
├── (root)                    # CommandLineRunner 또는 ApplicationRunner 등
├── controller/               # REST 트리거 + async 실행 요청
├── service/                  # Job 실행 Service (JobLauncher 사용)
├── dto/                      # 실행 결과, 파라미터 DTO 등
├── utils/                    # 날짜 변환, JobParameter 변환 유틸 등
├── executor/                 # JobExecutor 인터페이스 + 구현 (이름 기반 위임 방식 등)
└── config/                   # EnableBatchProcessing, JobRegistry, Async 설정 등
```
