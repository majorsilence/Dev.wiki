Scripts in cron folders must not have a file extension or they will not run.

## Execute cron.daily
Execute (as root/sudo) 
```bash
run-parts /etc/cron.daily
```

## Execute cron.hourly
Execute (as root/sudo) 
```bash
run-parts /etc/cron.hourly
```