Basic example: 
```
from crontab import CronTab
cron = CronTab(user=True)
job1 = cron.new(command='python3 tell_the_time.py')
job1.minute.every(2)
cron.write()
```

Note: don't use this with docker, it's a bit of a mess 