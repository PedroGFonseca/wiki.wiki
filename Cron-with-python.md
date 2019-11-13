Basic example: 
```
from crontab import CronTab
cron = CronTab(user=True)
job1 = cron.new(command='python3 tell_the_time.py')
job1.minute.every(2)
cron.write()
```

To edit cronjobs, do this: 
`crontab -e`

It would seem that for Cron to produce decent outputs, you need to install the following:
> `sudo apt-get install postfix`

Note: don't use this with docker, it's a bit of a mess 

Check mail: 
`cat /var/mail/<username>`