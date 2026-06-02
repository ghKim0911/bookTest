# AACA\_SCHEDULRE

### 사용 목적

> 스케쥴러 모듈

### 구조

aaca\_scheduler : 스케쥴러 모듈\
최상위 패키지 : co.kr.aaca.scheduler\
하위 패키지 설명\
/config : Scheduler 설정 (ThreadPool, Quartz 등)\
/cron : @Scheduled 기반 주기 작업\
/daemon : 데몬성 while loop 워커\
/quartz : QuartzJob, Trigger/JobDetail 정의\
/dto : Scheduler 요청/응답 DTO\
/utils : CronParser , 시간 계산 유틸 등

***

<pre><code><strong>aaca_scheduler
</strong>└── co.kr.aaca.scheduler
    ├── config             # Scheduler 설정 (ThreadPool, Quartz 등)
    ├── cron               # @Scheduled 기반 주기 작업
    ├── daemon             # 데몬성 while loop 워커
    ├── quartz             # QuartzJob, Trigger 정의
    ├── dto                # 요청/응답
    └── utils              # CronParser 등 유틸
</code></pre>
