### 📌 스케줄러 

#### APScheduler

패키지 설치 
```bash
pip install apscheduler
```

패키지 import
```py
from apscheduler.schedulers.background import BackgroundScheduler, BlockingScheduler
from apscheduler.triggers.cron import CronTrigger
```

스케줄러 선언
```py
scheduler = BackgroundScheduler(daemon=True) 

scheduler = BlockingScheduler(daemon=True) 
```

스케줄러의 동작시기를 결정할 crontab 표현식 정의
```py
cron = "00 03 * * mon" # 매주 월요일 03:00 동작

cron = "00 02 * * *" # 매일 02:00 동작
```

스케줄러에 Job(메서드) 추가 및 동작시기(crontab) 설정 후 start
```py
scheduler.add_job(init_ranking_collection, CronTrigger.from_crontab(cron))

scheduler.start()
```

#### 조회수 순위 초기화를 위한 스케줄러
- 매주 월요일 오잔 03:00 스케줄러 동작
- 조회수 순위를 저장하는 rank DB를 초기화

#### 카테고리별 검색을 위한 데이터 수집용 스케줄러
- 매일 오전 02:00 스케줄러 동작
- 발의법안 API를 통해 받아온 데이터를 법안의 제목을 기준으로 카테고리를 나눠서 DB에 저장

#### 어제 의정활동에 대한 알림 메일을 위한 스케줄러
- 매일 오전 09:00 스케줄러 동작
- 날짜별 의정활동 API를 사용해서 받아온 어제자 의정활동을 이메일 발송
- 스케줄러에서 메일발송 메서드가 바로 동작하지 않는 문제가 발생해서 스케줄러가 메일발생 API를 호출하는 방식을 수행